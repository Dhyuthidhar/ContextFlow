# Flow 1: upload a document through to indexed

STATUS: DRAFT (2026-12-10), decisions accepted 2026-12-16. On 2026-12-16 the CTO accepted the open decisions D1 to D14 at their defaults (Requirement answers CON-20261209-34), including failure 7 as option A (cancel and clean up); D13 (owner of the master key backup) is still open. The flow stays a draft until the CTO approves it as a whole. Earlier status: Not final. Seven failure scenarios were worked through with the CTO; failure 7 is still unanswered, failures 8 to 11 are new and unreviewed, and the open decisions in section 10 are not closed. `api-contract` must not start until this is approved.

Features covered: CF-DOC-01, CF-DOC-02, CF-DOC-06, CF-DOC-08 (P6 Documents), CF-STOR-01 and CF-STOR-02 (P5 Storage), CF-SEARCH-02 and CF-SEARCH-03 (P4 Search), CF-INF-03 (core). New features proposed in `docs/integration-plan.md`: CF-STOR-04 and CF-SEARCH-04.

Labels used on every decision:
- **[CTO]**: the CTO said it in the design conversation of 2026-12-10. Not yet written as a row on the Requirement answers page (only the consistency decision, CON-20261209-28, is). They are to be recorded when this flow is approved.
- **[proposed]**: my proposal. The CTO has not answered.
- **[open]**: a question that needs an answer.

User terms follow `CLAUDE.md`: Document, Version, Project, Member, Audit event. "Passage" is a proposed new term (section 10, D12).

---

## 1. What this flow covers

A Member uploads a file to a Project. The system checks it, keeps an encrypted, compressed copy, splits the text into passages, turns each passage into a vector and saves them. When that is done the Version is "Indexed" and can be found by search. The flow ends there. Approving the Version (review state) is a separate flow (flow 2).

Two statuses are kept apart on a Version, so they never get mixed up:
- **Indexing status:** Uploading, Processing, Indexed, Failed. This flow.
- **Review state:** Draft, Approved, Rejected, Superseded. Flow 2 and CF-DOC-04.

Actors: the Member (browser), the entry layer (HTTP), the Documents module, the Storage module, the Search module, the job queue (core), the worker (a second process of the Python service), the embedding provider, the private bucket and PostgreSQL.

## 2. Happy path

| # | Who | What happens | Where it is decided |
|---|---|---|---|
| 1 | Member | Chooses a file and (for a new Document) a name, then sends it. | n/a |
| 2 | Entry layer | Checks the session and that the Member belongs to the Project. A Project id in the request proves nothing. | CLAUDE.md security rules |
| 3 | Entry layer | Checks the type (PDF, Markdown, text) by extension and content, and the size (25 MB). It reads the body as a stream and stops at the limit. | CF-DOC-08 |
| 4 | Entry layer | Computes the SHA-256 of the original bytes while reading. | [CTO] upload goes through the backend |
| 5 | Documents | Inserts the Version with indexing status "Uploading". A unique rule on (Project, SHA-256) over live Versions rejects an identical file. | [CTO] failure 1 |
| 6 | Storage | Compresses the bytes, encrypts them with the Project's data key and writes one object. The key name has the Project, Version id and SHA-256. A second write to the same key is refused. | [CTO] "encrypted and compressed before entering"; CF-STOR-02 |
| 7 | Documents | In one database transaction: sets the Version to "Processing" and stores the object reference, writes the Audit event, publishes `version.uploaded`. | [proposed] |
| 8 | Core | The event bus hands `version.uploaded` to the queue fan-out, which writes a job row in the same transaction. Either the Version and its job both exist or neither does. | [CTO] queue in Postgres, option 3 |
| 9 | Entry layer | Answers 201 with the Version and status "Processing". The screen polls the Version for status. | [proposed] |
| 10 | Worker | Takes the job with a lease (`FOR UPDATE SKIP LOCKED`), sets a short lease time and keeps the transaction closed while it works. | [proposed] |
| 11 | Entry layer (indexing pipeline) | Reads the stored bytes through Storage (decrypt, decompress), passes plain bytes to Search. It is a thin sequence with no business rules. | [proposed], extends O-1 (D5) |
| 12 | Search | Extracts text, makes passages (section 3), calls the embedding provider in batches, with a 30 s timeout. | [CTO] passage rule |
| 13 | Search and Documents | In one transaction: writes all passages, sets the Version to "Indexed", records the passage-rule version and the embedding model, publishes `version.indexed`, completes the job. All or nothing. | [CTO] versioning column; [proposed] |

Reads that decide access or what is current go to the primary database, never a replica or a cache (CON-20261209-28). If the database cannot be reached the call fails with "temporarily unavailable". It never guesses.

## 3. The passage rule (the CTO's "buckets for sentences")

[CTO] said yes to this rule. The numbers are starting values to tune on synthetic data.

1. The paragraph is the base passage.
2. A paragraph under about 40 words joins the next one. A heading always joins the next paragraph.
3. A paragraph over about 300 words is split at sentence ends. Only the split pieces get a one-sentence overlap.
4. A PDF with no usable paragraph breaks falls back to about 200 words per passage.
5. A citation is Document, Version, page and sentence range.

Each passage stores the version of this rule that made it (`chunker_version`) [CTO "add versioning column"]. A new rule version builds a second set of passages beside the old one. The Version gets `indexed_chunker_version`, switched in one transaction, so a search never sees a half-old, half-new Version. The unique key is (version, chunker_version, ordinal). Each passage also stores the embedding model name [proposed], so a model change can be re-indexed without guessing.

Finding in the prototype: `file_processing/extractor.py` removes every blank line before chunking, so the prototype never sees paragraphs. The new extractor must keep them (a regression test is listed in the integration plan).

## 4. States

```mermaid
stateDiagram-v2
    [*] --> Uploading: row inserted
    Uploading --> Processing: object stored, job queued
    Uploading --> Failed: storage write fails twice
    Uploading --> [*]: swept after timeout (no object)
    Processing --> Processing: attempt fails, retry later (max 3)
    Processing --> Indexed: passages saved
    Processing --> Failed: 3 attempts used (retryable)
    Processing --> Failed: file unreadable (permanent)
    Failed --> Processing: Member presses Try again (retryable only)
    Processing --> Removed: deletion approved
    Indexed --> Removed: deletion approved
    Failed --> Removed: deletion approved
    Removed --> [*]
```

"Failed" carries a flag: retryable (shows "Try again") or permanent (shows "Upload a new Version"). The reason is always in plain words.

## 5. Events

| Event | Status | Published by | Used by |
|---|---|---|---|
| `document.created` | approved name | Documents | audit, inbox |
| `version.uploaded` | approved name | Documents | queue fan-out (writes the indexing job) |
| `version.indexed` | new† | Documents (after the pipeline sets the status) | inbox, later Context |
| `version.indexing-failed` | new† | Documents | inbox (tells the uploader why) |
| `deletion.approved` | approved name | Documents | Search (tombstone), queue (cancel waiting job), Storage (remove object) |

† Not in the approved terms table. Added to the events module only after CTO approval (CLAUDE.md, Shared Metaphor). `version.uploaded` is reused for the manual retry, so there is one path into the queue.

## 6. Failure scenarios

Each one: what goes wrong, what the person sees, what the system does.

### 1. Two identical files at the same moment [CTO]
- Both pass the duplicate check, so the check alone cannot be trusted.
- The database rule on (Project, SHA-256) over live Versions lets the first insert win. The second gets 409: "Already in this Project as [Document], Version [n]". No second object, no second index, no paid call.
- A Version that is Failed or Removed does not count as live, so the same file can be uploaded again after a failure.
- A sweeper deletes "Uploading" rows older than a few minutes that have no object, which frees the rule if a request died halfway.

### 2. The embedding service is down [CTO]
- The worker retries three times, with waits of about 1, 5 and 25 minutes (with random jitter so many jobs do not retry together) and a 30 s timeout on each call.
- A circuit breaker stops new calls for a short time after many failures, so a queue of jobs does not hammer a dead service.
- After the third failure the Version is "Failed", retryable, with the reason "The embedding service was not available".
- The Member sees a "Try again" button. It calls `POST /api/v1/documents/{id}/versions/{version_id}/retry`. This is a conditional update Failed to Processing: the first press wins, a second press gets "Already retrying". It publishes `version.uploaded` again, and the job's dedupe key stops a second job existing for the same Version.
- A retry never creates duplicate passages or repeat paid calls for passages already saved, because passages are written only once, in the final transaction.

### 3. The file cannot be read (scanned PDF, empty, damaged) [CTO]
- No retry. It would fail the same way.
- "Failed", permanent, with a specific reason: "This PDF has no text we can read. It may be a scan." The original stays stored. The screen offers "Upload a new Version".
- OCR is out of scope for V1 (`docs/features.md` P6). Detection is part of CF-SEARCH-04.

### 4. The event is lost between the upload and the worker [CTO, now changed]
- Original answer: a sweeper resends the event after 10 minutes. With the queue in option 3 this cannot happen: the job row is written in the same transaction as the Version, so no event can be lost. A worker that dies has its lease expire and another worker takes the job.
- The sweeper stays only for stuck "Uploading" rows (scenario 1).

### 5. The bucket write fails [CTO]
- Timeout 20 s, one quick retry after 2 s.
- If it still fails: the Version becomes "Failed" at once, the Member sees "We could not store the file. Please try again", and the duplicate rule is freed because the Version is no longer live.
- No Processing state is entered, so no job exists.

### 6. Two revisions of the same Document at once [CTO, option A]
- Only one open draft Version per Document. A revision names the Version it is based on (`based_on_version`). The unique key (document, ordinal) stops two Versions taking the same number.
- The first is recorded. The second gets: "[name] uploaded a Version a moment ago. Yours was not saved. Open the Document to see what changed." The attempt is recorded in the Audit trail only. It is not kept as a Version. (Journey S9 step 9 says "kept as Rejected"; that wording must be corrected to match this.)

### 7. The Document is deleted while it is being indexed [proposed, unanswered]
- The race: the CTO approves a deletion while a worker is between "read the file" and "save passages". Without care, passages for a deleted Document come back.
- Proposal (option A, cancel and clean up): `deletion.approved` makes Search write a tombstone for the Version. The worker checks the tombstone before it starts and again inside the final transaction. If it is there, nothing is saved. A waiting job is cancelled. Storage removes the object. Deletion then completes.
- Alternative B: refuse deletion while a Version is Processing ("try again in a few minutes"). Simpler, but it can block the CTO behind a stuck job.
- [open] D10: A or B.

### 8. A job crashes the worker, again and again (poison job) [proposed]
- A bad file might crash the worker each time. The lease expires and the job is taken again, forever.
- Each take counts as an attempt. After the limit the Version is "Failed", with the reason "Indexing stopped unexpectedly", and an alert is raised. The job is parked, not deleted, so it can be inspected.

### 9. The database fails over while an upload is in flight [proposed]
- Railway's cluster promotes a replica within seconds (CON-20261209-28). The request that was in flight fails with "temporarily unavailable". Nothing is guessed.
- The browser sends an `Idempotency-Key` with the upload. If the first request had in fact committed, the retry returns the same Version, not a duplicate and not a 409.
- An object that was written but whose Version never committed is an orphan. The sweeper removes orphans (no row refers to the key).
- The data-loss target is still "to be confirmed" (needs synchronous replication). Until it is, this scenario can lose the last few seconds of writes. The upload is safe to repeat.

### 10. The key for the stored file is missing or wrong [proposed]
- Decryption fails (authentication tag mismatch, or an unknown key version). It will not succeed on retry.
- "Failed", permanent, reason "The stored copy cannot be opened. An administrator has been told." An alert is raised. The reason is never the key or any content.
- Prevention: the master key is backed up outside Railway before the first real upload (open decision D13, linked to O-5 backup owner).

### 11. The provider answers for only some passages [proposed]
- The prototype skips a passage with no vector and still reports success. That makes a Version look indexed when part of it is not searchable.
- New rule: if any passage has no vector, the whole attempt fails and is retried. Nothing is saved until all passages have vectors, so "Indexed" always means complete.

## 7. Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    actor M as Member (browser)
    participant API as Entry layer (HTTP)
    participant DOC as Documents
    participant STO as Storage
    participant CORE as Core (event bus, queue)
    participant DB as PostgreSQL
    participant BKT as Private bucket
    participant W as Worker
    participant SRC as Search
    participant EMB as Embedding provider

    M->>API: upload file (Idempotency-Key)
    API->>API: session, membership, type, size, SHA-256
    API->>DOC: create Version (Uploading)
    DOC->>DB: insert (unique Project + SHA-256)
    alt identical file already live
        DB-->>DOC: conflict
        DOC-->>M: 409 already here as Document, Version n
    end
    API->>STO: store bytes
    STO->>STO: compress, encrypt (Project key)
    STO->>BKT: put object (20 s timeout, one retry)
    alt bucket fails
        STO-->>DOC: failed
        DOC->>DB: Version Failed (frees the rule)
        DOC-->>M: could not store, try again
    end
    DOC->>DB: one transaction: Processing, object ref, Audit event
    DOC->>CORE: publish version.uploaded
    CORE->>DB: insert job (same transaction)
    API-->>M: 201 Processing

    loop worker polls (fast when busy, slow when idle)
        W->>DB: claim job (lease, SKIP LOCKED)
    end
    W->>API: run indexing pipeline for Version
    API->>DOC: claim Version (Processing, conditional)
    API->>STO: read, decrypt, decompress
    STO->>BKT: get object
    API->>SRC: extract, make passages
    SRC->>EMB: embed in batches (30 s timeout)
    alt provider down
        EMB-->>SRC: error
        SRC-->>W: retry later (1, 5, 25 min)
    end
    API->>SRC: save passages
    SRC->>DB: one transaction: tombstone check, passages, Indexed, version.indexed, job done
    M->>API: poll Version status
    API-->>M: Indexed
```

## 8. Activity diagram

```mermaid
flowchart TD
    A([Member sends a file]) --> B{Signed in and a Member of the Project?}
    B -- no --> B1[403, no hint about the Project]
    B -- yes --> C{PDF, Markdown or text, 25 MB or less?}
    C -- no --> C1[Refuse with a plain message and record the attempt]
    C -- yes --> D[Compute SHA-256]
    D --> E{Identical live Version in this Project?}
    E -- yes --> E1[409 Already here as Document, Version n]
    E -- no --> F[Insert Version: Uploading]
    F --> G[Compress, encrypt, write object]
    G --> H{Written within 20 s, one retry?}
    H -- no --> H1[Version Failed, rule freed, try again]
    H -- yes --> I[One transaction: Processing, Audit event, job]
    I --> J[201 Processing]
    J --> K[Worker takes job with a lease]
    K --> L{Tombstone or Document removed?}
    L -- yes --> L1[Stop, save nothing, clean up]
    L -- no --> M[Read, decrypt, extract text]
    M --> N{Any readable text?}
    N -- no --> N1[Failed permanent: no readable text]
    N -- yes --> O[Make passages, embed in batches]
    O --> P{All passages have vectors?}
    P -- no --> Q{Attempts left, under 3?}
    Q -- yes --> Q1[Wait 1, 5 or 25 min with jitter, retry]
    Q1 --> K
    Q -- no --> Q2[Failed retryable: Try again button]
    P -- yes --> R[One transaction: check tombstone, save passages, Indexed]
    R --> S([Indexed, version.indexed published])
    Q2 -. Member presses Try again .-> K
```

## 9. Endpoints and data

Endpoints (names from the approved terms table; request and response shapes are for `api-contract`):

| Method and path | Purpose | Notes |
|---|---|---|
| `POST /api/v1/documents` | Upload a file as a new Document | multipart; `Idempotency-Key`; 201, 409, 413, 415, 403, 503 |
| `POST /api/v1/documents/{id}/versions` | Upload a revision | names `based_on_version`; 422 if not the latest; 409 for a second open draft |
| `GET /api/v1/documents/{id}/versions/{version_id}` | Version with indexing status and reason | polled by the screen |
| `POST /api/v1/documents/{id}/versions/{version_id}/retry` | Try again | retryable Failed only; "Already retrying" for the second press |

Tables (name of owner module in brackets). `passages` is a proposed name (D12); the architecture doc says `embeddings`.
- `documents`, `document_versions` [Documents]: indexing status, failure reason and retryable flag, `object_key`, `sha256`, `based_on_version`, `indexed_chunker_version`.
- `passages` [Search]: id, version id, project id, ordinal, sentence start and end, page, `chunker_version`, `embedding_model`, vector, and the text if D4 says so.
- `object_refs` and `project_keys` [Storage]: object key, key version, wrapped Project data key.
- `jobs` [core, own schema]: kind, ids-only payload, status, attempts, run-after, lease-until, Project id, priority, dedupe key.
- Every new table needs a migration with a tested rollback (CLAUDE.md).

## 10. Decisions

| ID | Decision | Status |
|---|---|---|
| F-1 | Upload through the backend, validated, hashed, compressed, encrypted before storage | [CTO]; streamed read and one-shot crypto [proposed] |
| F-2 | Identical files: first wins; unique rule on live Versions; 409 with the existing Document | [CTO] |
| F-3 | Embedding outage: 3 retries (1, 5, 25 min), then Failed with a Try again button | [CTO] |
| F-4 | Unreadable file: permanent failure, no retry, original kept | [CTO] |
| F-5 | Bucket write: 20 s, one retry after 2 s, then Failed at once | [CTO] |
| F-6 | One open draft per Document; revisions name their base Version | [CTO] option A |
| F-7 | Passage rule and `chunker_version` column | [CTO] |
| F-8 | Job queue in PostgreSQL behind an interface (option 3) | [CTO] chose option 3 over 4; the optimisation list is [proposed] |
| F-9 | Consistency over availability; recovery targets | [CTO] recorded as CON-20261209-28 |
| F-10 | Failure 7: tombstone and cancel (A) or refuse while processing (B) | [open] D10 |
| F-11 | Failures 8 to 11 | [proposed] |

Open questions for the CTO (numbers match `docs/integration-plan.md` section 10): D3 streamed read plus one-shot crypto; D4 where passage text is kept; D5 the entry layer composes the indexing pipeline; D10 failure 7; D12 the name "passages" and the new event names; D13 backup of the master key before the first real upload.

To do after approval: record the [CTO] decisions as a new row on the Requirement answers page, correct journey S9 step 9, then run `api-contract`.
