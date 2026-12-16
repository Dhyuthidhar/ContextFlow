# Integration plan: research findings and the technical structure

STATUS: ACCEPTED AS A FIRST VERSION on 2026-12-16 (Requirement answers CON-20261209-34, DECISIONS.md 2026-12-16), changeable in V2. The CTO accepted decisions D1 to D14 at their defaults and the +10.5 days; D13 is accepted in principle and its owner is not named. Applied to `docs/features.md` (141.5 days, 65 features). The text below keeps its original wording of 2026-12-10. Nothing is built, and nothing here authorizes provisioning, migration, deployment or live data (ADR-001 section 8). Original status: DRAFT (2026-12-10) for CTO review. Nothing here was approved, nothing is built, and nothing authorizes provisioning, migration, deployment or live data (ADR-001 section 8). Every item is marked **decided** (the CTO said it) or **proposed** (my proposal, pending). Estimates are plus or minus 30% and are not approved; changing the schedule needs a new answer row on the Requirement answers page.

Built from: `docs/architecture.md`, `docs/features.md`, `docs/flows/upload-to-indexed-flow.md`, `docs/known-debt.md`, the prototype code, and the research report of 2026-12-10 (kept locally, not in the repository). The research was partly based on search summaries because many sites were blocked, and the report says which parts. Claims marked "unverified" must be checked in a spike before they are relied on.

## 1. What the research changed

| Topic | Finding | Effect on the plan |
|---|---|---|
| Job queue in PostgreSQL | Fine at our size (about 15 developers, 10 projects, 500 documents each). The real risk is table bloat from long-open transactions. | Keep option 3. Short leases, no work inside a transaction, cleanup of old jobs. Decided: option 3. |
| Queue libraries | Procrastinate (MIT) and PgQueuer (MIT) exist. Both depend on very few maintainers. pgmq is a primitive (PostgreSQL licence). Cancel and dedupe behaviour was not verified. | D1: a spike inside CF-INF-03 compares our own thin adapter with wrapping one. Behind an interface either way. |
| Failover and loss | Patroni is asynchronous by default. Even synchronous mode is not a guarantee of zero loss. Point-in-time restore is the only cure for a mistake that was copied to replicas. | The "data loss to be confirmed" mark in CON-20261209-28 stays. Restore to any moment in 4 weeks is kept. |
| Chunking | Paragraph first, with a size cap, is supported by the evidence (one study: 8% versus 49% of passages re-embedded after small edits). Stable ids that include the chunker version. | The passage rule the CTO approved is kept. Passage ids come from content plus chunker version. |
| Encryption | Per-document AES-GCM, master key kept outside the bucket and the database and backed up off the platform. Compress first, then encrypt. Skip compressing PDFs. | New feature CF-STOR-04. The master key backup becomes a prerequisite (D13). |
| Vector search per Project | pgvector maintainers advise partitions or tables per tenant, not row-level security alone. pgvector 1.0.0 (2026-12-08) turns on iterative scans by default; set it explicitly. No measured latency for about 125,000 vectors per Project was found. | CF-SEARCH-02 gains a measurement spike (D6). |
| Licences | AGPL, GPL, BSL or custom terms: PyMuPDF, pymupdf4llm, MinerU, ParadeDB, VectorChord, Weaviate, Typesense, ClamAV, MinIO, Vault. The prototype's `pypdf` is BSD-3-Clause (read from installed package metadata), so it is not exposed. No MIT-licensed vector engine was verified. | D8: a licence policy and a CI licence check. |
| Whole-product alternatives | No product replaces ContextFlow. Candidates to look at: Onyx (MIT core, enterprise carve-out), Tessl and Glean MCP (commercial). The strongest build-less idea is docs as code in git. The "from anywhere in the world" part of the search is a gap, not a finding. | No change. Listed as a question, not scheduled. |
| Agent safety | Return cited statements, not instructions. Treat retrieved text as untrusted (a 2026 CVE in a documentation MCP server is the example). The MCP authorization spec of 2025-11-25 asks for audience-bound tokens and no token passthrough, which may conflict with long-lived personal agent tokens. The 2026 revision was not read. | P9 spike reads the current spec. P8 returns statements with citations only. |

## 2. Prototype today and the target

| Part | Today (read from the code) | Target | Feature |
|---|---|---|---|
| Upload | Unchecked route that starts a Python process per request (CON-185, CON-186) | Validated, streamed endpoint in the service | CF-DOC-08 |
| Storage | Supabase storage | S3-compatible bucket behind a provider interface; bytes compressed and encrypted | CF-STOR-01, -02, new -04 |
| Text extraction | `file_processing/extractor.py:clean_extracted_text` removes all blank lines, so paragraphs are lost. The page marker `---PAGE BREAK---` is embedded in the text. | Keeps paragraphs and page numbers as data, not text | new CF-SEARCH-04 |
| Chunking | `chunker.py`: 1,000 characters, 100 overlap, no token count (length divided by 4), character offsets only. It splits on blank lines that the extractor already removed, so it falls back to sentences. | The passage rule, stable ids, sentence ranges, `chunker_version` | CF-SEARCH-04 |
| Embedding | One call per chunk (`process_and_store_chunks` gathers them), although `utils/embeddings.py` has a batch function (batches of 20). Text cut at 8,000 characters. Model `text-embedding-3-small`, 1,536 dimensions (migration 005). | Batched by size, model name stored per passage | CF-SEARCH-02 |
| Failure handling | A chunk with no vector is skipped and the run still reports success. | Any missing vector fails the attempt; nothing saved until all are present | CF-DOC-06 |
| Storage of vectors | Supabase `document_chunks`, function tied to `auth.uid()` | `passages` in PostgreSQL with Project ids passed by the server | CF-SEARCH-02, CF-DATA-02 |
| Background work | None; everything runs inside the request | Job queue, worker process | CF-INF-03, CF-DOC-06 |
| Dependencies | supabase 2.3.4, openai 1.12.0, asyncpg 0.29.0, pypdf 6.21.4 | supabase removed (P3); the others reviewed when touched | CF-DATA-02 |

Per CLAUDE.md the debt is fixed by the module that replaces the code, not by patching. So the extractor bug is not patched in the prototype; the new extractor carries a test that proves it.

## 3. Target structure

```mermaid
flowchart TB
    subgraph entry["Entry layer (outside the modules, no business rules)"]
        http["HTTP API"]
        pipe["Indexing pipeline (thin sequence)"]
        mcp["mcp_server"]
    end
    subgraph core["Core"]
        reg["Module registry"]
        bus["Event bus"]
        q["Job queue port"]
        qa["Postgres adapter"]
        deps["deps.py (role and membership checks)"]
    end
    subgraph mods["Modules (own their tables, never import each other)"]
        doc["Documents"]
        sto["Storage"]
        srch["Search"]
        acc["Access"]
    end
    wk["Worker (second process, same service)"]
    pg[("PostgreSQL + pgvector")]
    bkt[("Private bucket")]
    emb["Embedding provider"]

    http --> doc
    http --> sto
    http --> srch
    http --> acc
    doc -- "version.uploaded" --> bus
    bus --> q
    q --> qa --> pg
    wk --> q
    wk --> pipe
    pipe --> doc
    pipe --> sto
    pipe --> srch
    sto --> bkt
    srch --> emb
    doc --> pg
    srch --> pg
```

### 3.1 Core: job queue (CF-INF-03) [proposed except where marked]
- A queue **port** (an interface) and a PostgreSQL **adapter**. Modules know only the port. Replacing the adapter with a broker later changes one file.
- Table `jobs` in core's own schema: kind, ids-only payload (never content or secrets), status, attempts, run-after, lease-until, Project id, priority, dedupe key. **Decided:** option 3, a PostgreSQL queue.
- The job row is written in the same transaction as the record that causes it. The Documents module publishes `version.uploaded`; core's fan-out subscriber, registered through the registry, writes the job row on the same connection. Core never names a module (Rule 3). Modules never call each other (Rule 2).
- Taking a job: one `UPDATE ... RETURNING` with `FOR UPDATE SKIP LOCKED`, a lease of a few minutes, a partial index on waiting jobs. Work is done with no transaction open, so the table does not bloat.
- Retries with random jitter; a poison job is parked after the attempt limit; a dedupe key stops two jobs for one Version.
- Respect the provider's rate-limit answers; cap embedding concurrency; priority lanes so one big import cannot starve a single upload.
- Queue numbers watched from day one: waiting count and age of the oldest job.
- Polling is fast when busy and slow when idle. Later, not now: LISTEN/NOTIFY wake-up. Rejected: a separate jobs database (loses the same-transaction guarantee). Not needed: autoscaling.
- The jobs table is owned by core. No module reads it (Rule 1).

### 3.2 Worker (D2) [proposed]
A second process started from the same Python service (same code, a different start command), so Railway runs two services from one repository. `CLAUDE.md` says "one Python service", so this needs a `DECISIONS.md` entry before it is built. If the CTO prefers, the worker can run as a thread inside the web process for V1 and move later; the cost is that a deploy restarts both.

### 3.3 Entry layer: the indexing pipeline (D5) [proposed]
The pipeline needs four modules' work in order: Documents (claim the Version), Storage (read and decrypt), Search (extract, split, embed, save), Documents (mark indexed). Modules may not call each other, so the entry layer composes them and passes plain data. This extends O-1 (CON-20261209-26) from "reads" to "a background sequence". It is flagged because O-1 was answered for reads. The sequence holds no business rules. If the CTO says no, the alternative is an event chain (`version.uploaded` to `version.stored` to `version.extracted` and so on) with more jobs and more events.

### 3.4 Storage (CF-STOR-01, -02, -04)
- Provider interface with an S3 implementation and a fake (as scoped).
- Cipher and compressor behind small interfaces. Per-Project data key, wrapped by a master key. A key version is stored beside each object so keys can be rotated.
- Object: compress (zstd) then encrypt (AES-GCM, random nonce, authenticated data = Project id, Version id, key version). PDFs are not compressed (already compressed).
- Master key is a service variable that is never in a file or a log, and is backed up outside Railway. Losing it means every stored document is unreadable, which is why D13 comes before the first real upload.
- Memory: 25 MB uploads, a few copies each, so the number of uploads handled at the same time is capped (start with 4). D3: read as a stream with a hard stop at 25 MB, then encrypt in one pass (AES-GCM needs the whole message for its tag unless chunked; at 25 MB one pass is fine).
- Libraries to check with the licence check: `cryptography`, `zstandard`. Do not use MinIO or Vault (licences).

### 3.5 Search (CF-SEARCH-02, -03, new -04)
- Chunker, extractor and `passages` live in `modules/search` (proposed; the module's sentence stays "finds project-scoped passages by meaning" only if the extractor is seen as part of making passages. If the CTO sees it as a second responsibility, extraction becomes its own module, D14).
- Passage rule, `chunker_version`, `embedding_model`, stable ids as in the flow document.
- Query always takes Project ids from the server, never from the client; a query with no scope returns nothing (as scoped).
- D6: one `passages` table filtered by Project, or one partition per Project. Decide by a measurement on synthetic data at about 125,000 vectors per Project (500 documents times about 250 passages). Set `hnsw.iterative_scan` explicitly. If exact search is fast enough, no index is needed at this size.
- D4, where the passage text lives (the one real choice here):

| Option | Lookup speed | Coupling and risk | Note |
|---|---|---|---|
| A. PostgreSQL, plain | One query | Anyone with database access reads text | Weakest on the CTO's "encrypted" requirement |
| B. PostgreSQL, encrypted per Project key | One query, then decrypt a few passages in memory (microseconds) | Search needs the Storage cipher; passed as plain data through the entry layer, not by import | **Proposed default.** Backups hold only encrypted text |
| C. An encrypted text object in the bucket, offsets in PostgreSQL | One query plus several bucket reads per lookup | Slower, more moving parts | My earlier lean; I changed it because bucket reads add latency to the 3-second lookup |

Note for B: the vectors themselves are not encrypted and can leak some meaning. Encrypting the text protects the readable copy, not the vectors.

### 3.5a Machine-work port (Invisible AI, CON-20261209-29)
- One provider-neutral port in core (embed, classify, extract, summarise) with adapters for the providers and a fake for tests. Modules and endpoints never name a provider.
- All machine work runs as queue jobs. Results are stored as "suggested" data and screens read stored results. The one call allowed on the lookup path is embedding the query, cached, with a keyword fallback if it fails.
- Every call passes the per-person cost limits, treats the output as untrusted, and records an Audit event with no content. Synthetic data only until CL-1.
- Candidate tasks not yet scoped (no days, not in D9): draft a proposed Decision from a new Version, a one-line "what changed" for the inbox, rewrite a lookup into a better query, classify a Document. Each needs the CTO's yes and a feature before it is built.
- Effort of the port: not sized; estimated under one day because the queue exists. Not added to section 5.

### 3.6 Database connection (inside CF-DATA-02)
Connect through the cluster's proxy, never to one node. On a dropped connection: reconnect and retry only operations that are safe to repeat (reads, and writes that carry an idempotency key). Connection caps per process; same region and private network as the app. About +1 day inside CF-DATA-02.

## 4. How the Five Module Rules are kept

| Rule | How |
|---|---|
| 1. A module owns its schema | `jobs` is core's, `passages` Search's, `project_keys` and `object_refs` Storage's, `document_versions` Documents'. The pipeline passes plain data, never table access. |
| 2. Modules never import each other | The entry layer composes. The pipeline lives in the entry layer. The existing import test in CF-INF-03 enforces it. |
| 3. Core never imports a module by name | The queue fan-out is registered by the registry. |
| 4. Event names from the events module | New names `version.indexed`, `version.indexing-failed` are added to the events module after approval. Job kinds are not events. |
| 5. A new module needs README and TECHNICAL | Unchanged. No new module is proposed unless D14 says so. |

Security BLOCK rules: parameterised SQL only (including the queue), no secrets in files, ids-only job payloads so nothing sensitive reaches logs, the project membership check at the entry layer and again by the worker (a job carries a Project id, which is never proof of access, so the worker re-reads the Version's Project from the database).

## 5. Feature changes

Estimates are mine, plus or minus 30%, not approved.

| Feature | Change | Days before | Days after | Delta |
|---|---|---|---|---|
| CF-INF-03 Core skeleton | Adds the job queue port and adapter, the worker mode, the fan-out, queue metrics and the library spike (D1) | 3 | 6.5 | +3.5 |
| CF-DATA-02 SQL repositories | Adds reconnect and failover behaviour, connection caps | 6 | 7 | +1 |
| CF-STOR-04 (new) Encryption and compression with key versions | Cipher and compressor, Project data keys, key versions, master key handling | 0 | 2.5 | +2.5 |
| CF-SEARCH-02 Vector similarity | Per-Project tenancy decision and a latency spike at about 125,000 vectors per Project; batching by size | 2.5 | 4 | +1.5 |
| CF-SEARCH-04 (new) Extractor and chunker | Paragraph-first rule, stable ids, sentence ranges, scanned-PDF detection, extractor fix | 0 | 3 | +3 |
| CF-DOC-06 Indexing status, retry, idempotency | Smaller, because the queue now provides retries, leases and orphan handling | 4 | 2.5 | -1.5 |
| CF-DOC-07 Deletion | Tombstone and job cancel (if D10 is A) | 3 | 3.5 | +0.5 |
| **Net** | | **126.5** | **137** | **+10.5** |

Feature count 61 becomes 63. The IDs CF-STOR-04 and CF-SEARCH-04 are proposed. No Jira key exists for them, and none is created until the PM approves the tasks.

## 6. Schedule effect

If D9 is accepted, the planning figure moves from 7 June 2027 to about 21 June 2027 (10.5 more working days, one person, five days a week). With plus or minus 30%, the range widens by about three working weeks either way. The milestone dates move like this: P0 about +3.5 days, P3 +1, P4 and P5 +7, P6 -1. After P6 the cumulative effect is +10.5 minus whatever the CTO cuts. This is a planning figure, not a commitment date (CON-20261209-25). It needed a new answer row. That row is CON-20261209-34 (2026-12-16), and `docs/features.md` now carries the changes.

## 7. Build order

1. CF-INF-03 core, with the queue spike. Nothing else depends on a library choice made earlier.
2. CF-DATA-04 migration runner, then CF-DATA-02 repositories (with the reconnect behaviour).
3. CF-STOR-01, -02, -04 (storage, encryption). The master key backup (D13) is done before any real file is stored.
4. CF-SEARCH-01, -04, -02, -03 (image check, chunker, search). The latency measurement (D6) happens here, on synthetic data.
5. CF-DOC-01, -02, -08, -06 (the upload flow end to end on the fake bucket and the local database), then -04, -05, -07.
6. The indexing pipeline is wired last, once the three pieces it joins exist.

## 8. Tests to add

- Chunker: same text gives the same passage ids; a small edit changes only nearby passages; headings join the next paragraph; long paragraphs split at sentences with one-sentence overlap; a PDF with no paragraphs uses the fallback.
- Extractor regression: paragraph breaks survive (the prototype's blank-line bug).
- Crypto: round trip; a flipped byte is detected; a wrong key version fails; the nonce is never reused.
- Queue: two workers never take one job; a lease expiry gives the job to another worker; retries wait about 1, 5, 25 minutes with jitter; a poison job is parked; dedupe stops a second job.
- Upload: two identical uploads at once give one Version and one 409 (a real two-connection race on the local database); a repeated request with the same `Idempotency-Key` returns the same Version; a failed bucket write frees the duplicate rule; the 26 MB refusal, wrong type, renamed executable.
- Indexing: a missing vector fails the whole attempt; nothing is saved on failure; a retry does not duplicate passages; a deletion between read and save leaves no passages (if D10 is A).
- Failover: kill the database connection mid-upload and check the result is "temporarily unavailable" and a retry is safe.
- CI: licence check (D8); the existing import test; the raw event string lint.

## 9. Spikes (small, time-boxed, inside features)

| Spike | Inside | Answers |
|---|---|---|
| Wrap Procrastinate or PgQueuer, or write the thin adapter | CF-INF-03 | D1: cancel, dedupe and lease behaviour, which were unverified |
| Exact versus index search at about 125,000 vectors, single table versus partition | CF-SEARCH-02 | D6 |
| Whether Railway can run synchronous replication | CF-OPS-04 | The data-loss target |
| Current MCP authorization spec versus 30-day personal tokens | P9 spike | Token design |

## 10. Open decisions for the CTO

Each has my default. None is recorded as decided.

| ID | Question | Default |
|---|---|---|
| D1 | Own thin queue adapter, or wrap Procrastinate or PgQueuer? | Spike first; decide inside CF-INF-03 |
| D2 | Worker as a second process (needs a DECISIONS entry), or a thread for V1? | Second process |
| D3 | Streamed read with a 25 MB stop, then one-pass encryption? | Yes |
| D4 | Where passage text lives: A, B or C (section 3.5) | B |
| D5 | The entry layer composes the indexing pipeline (extends O-1)? | Yes |
| D6 | One `passages` table or a partition per Project? | Measure, then decide |
| D7 | Scanned PDFs: fail with a clear reason (no OCR)? | Yes (already out of scope) |
| D8 | Licence policy: permissive licences allowed; AGPL, GPL, BSL or custom need CTO approval; a CI check | Yes |
| D9 | Accept +10.5 days (planning figure about 21 June 2027)? | Needs a new answer row |
| D10 | Failure 7: cancel and clean up (A), or refuse deletion while processing (B)? | A |
| D11 | Hybrid (keyword plus meaning) search stays out of V1? | Out |
| D12 | Register the term "passage" and table `passages`, and the new events `version.indexed`, `version.indexing-failed` | Yes, after approval |
| D13 | The master key is backed up outside Railway before the first real upload; who owns it (links to O-5, backup owner) | Yes; owner open |
| D14 | Extraction and chunking inside Search, or a separate module? | Inside Search |

## 11. After approval

1. A new answer row for the CTO decisions of the flow conversation (F-1 to F-9 in the flow document) and for D1 to D14 as answered.
2. `DECISIONS.md` entries: second worker process (D2); entry layer composes the indexing pipeline (D5); licence policy (D8); job queue in PostgreSQL behind an interface; passage rule and encryption approach.
3. Update `docs/features.md` (the table in section 5, the schedule in section 6) and the Confluence pages that mirror it.
4. Correct journey S9 step 9 ("kept as Rejected" becomes "recorded in the Audit trail only").
5. Then `api-contract`, `test-strategy` and `test-plan`. Tasks and issues only after the PM approves.

## 12. Risks

- **Estimates are mine.** The new features have no history. The spikes cut that risk early.
- **Research gaps.** Several sites were blocked, so some claims rest on search summaries. The spikes above close the ones that matter.
- **Master key loss** makes every stored document unreadable. D13 is a hard prerequisite.
- **Synchronous replication is not confirmed.** Until it is, the data-loss target stays "to be confirmed".
- **One person.** The cost of two processes and a queue is in the days above; the operating cost (watching the queue) is not, and is small.
