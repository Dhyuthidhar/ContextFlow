STATUS: DRAFT (2026-12-10). PM review is required before this document is used for testing.

# User journey: ContextFlow V1

Built from `docs/features.md` (61 features), `docs/product/prd.md`, `docs/product/requirement-review.md`, the CTO's answers CON-20261209-1 to -27 and the approved shared terms in `CLAUDE.md`.

What this document is: a step-by-step description of what a real person sees and does, written so that a person can follow it by hand and a test script can follow it by machine.

How to read it:
- **Labels in quotes** ("Continue", "Upload document") are proposed screen words. There is no screen design yet. The upload suggestion list and the inbox still need a sketch before they are built (PRD, "needs to be seen"). The PM should correct any label.
- **Words on screen (Invisible AI, CON-20261209-29).** Nothing looks like AI. Allowed: Suggested, Related, Similar, Indexed, Processing, Failed, Try again, More may appear. Not allowed: AI, assistant, bot, smart, generated, thinking, magic, and any chat box, bot icon, sparkle or typing animation. A suggestion always says "Suggested" and needs a person to confirm. Every statement shows its Document, Version and page. Waiting shows the normal Processing state, never a "thinking" state.
- Words like Project, Member, Document, Version, Decision, Conflict, Acknowledgment, Deletion request, Client sign-off, Evidence, Context package, Agent token and Audit event are the approved shared terms.
- **People:** the **CTO** (the Owner), an **Admin**, a **Member** (every developer), a **Reviewer** (a Member with the Reviewer permission), a **new person** (signed in but not yet approved), and a **coding agent** (it acts through its own Agent token).
- **Six states** are written for every screen: loading, happy path, empty, error, partial, disabled.
- Every use case in section 1 has at least one numbered step in sections 2 to 4. Section 5 lists where. Where a step needs a decision that is still open, it says so.

## 1. Use cases by module

One diagram per module of `docs/features.md`. Gate 0 is not a module and has no use case of its own (it is repository clean-up). The audit trail belongs to the shared audit service, so it is drawn under P7 where it is built.

### P0 Architecture

```mermaid
flowchart LR
    cto([CTO])
    dev([Developer])
    subgraph P0 Architecture
        u50("Read the approved design")
        u44("Add a new module without touching the core")
    end
    cto --> u50
    dev --> u50
    dev --> u44
```

### P1 Identity

```mermaid
flowchart LR
    person([Any company person])
    newp([New person])
    subgraph P1 Identity
        u01("Sign in with a company Google account")
        u02("Wait for approval as a new person")
        u03("Sign out")
    end
    person --> u01
    person --> u03
    newp --> u02
```

### P2 Access

```mermaid
flowchart LR
    cto([CTO])
    admin([Admin])
    member([Member])
    subgraph P2 Access
        u04("Approve or reject a new person")
        u05("Ask for an Admin role change")
        u06("Decide an Admin role change")
        u07("Create a Project")
        u08("Add or remove a Member")
        u09("Give or remove the Reviewer permission")
        u10("Create an Agent token")
        u11("Revoke an Agent token")
        u12("See my daily limits")
        u13("Raise someone's daily limit")
        u14("Be refused another Project's data")
    end
    cto --> u04
    admin --> u04
    admin --> u05
    cto --> u06
    cto --> u07
    cto --> u08
    cto --> u09
    member --> u10
    member --> u11
    member --> u12
    cto --> u13
    member --> u14
```

### P3 Persistence

```mermaid
flowchart LR
    dev([Developer])
    cto([CTO])
    subgraph P3 Persistence
        u45("Everything works the same after the move off Supabase")
    end
    dev --> u45
    cto --> u45
```

### P4 Search

```mermaid
flowchart LR
    member([Member])
    agent([Coding agent])
    subgraph P4 Search
        u34("Look up context for a task")
        u32("See suggested Conflicts")
    end
    member --> u34
    agent --> u34
    member --> u32
```

### P5 Storage

```mermaid
flowchart LR
    member([Member])
    subgraph P5 Storage
        u16("Download a source document")
        u49("See that an older Version is never changed")
    end
    member --> u16
    member --> u49
```

### P6 Documents

```mermaid
flowchart LR
    member([Member])
    cto([CTO])
    subgraph P6 Documents
        u15("Browse Documents in a Project")
        u17("Upload a document")
        u18("Be told an upload is not accepted")
        u19("Be told the document is already there")
        u20("Choose a matching Document or a new Document")
        u21("See Versions, differences and indexing status")
        u22("Submit a new Version as the owner")
        u23("Submit a revision as a non-owner and wait")
        u24("Accept or reject a revision")
        u25("Reassign a Document owner")
        u26("Request deletion with a reason")
        u27("Decide a Deletion request")
        u51("Travel through Versions and compare any two")
        u52("Name a Version")
        u53("Restore a Version as a new Version")
        u54("Say whether a Document is important for the Project")
        u55("Name a steward for a Document")
    end
    member --> u15
    member --> u17
    member --> u18
    member --> u19
    member --> u20
    member --> u21
    member --> u22
    member --> u23
    cto --> u24
    cto --> u25
    member --> u26
    cto --> u26
    cto --> u27
    member --> u51
    member --> u52
    cto --> u52
    member --> u53
    cto --> u53
    member --> u54
    cto --> u54
    cto --> u55
```

### P7 Decisions

```mermaid
flowchart LR
    member([Member])
    reviewer([Reviewer])
    cto([CTO])
    subgraph P7 Decisions
        u28("Propose a Decision")
        u29("Approve or reject a Decision")
        u30("See a Decision's history and what replaced it")
        u31("Record Client sign-off")
        u32("See suggested Conflicts")
        u33("Confirm or dismiss a Conflict")
        u38("Read the Audit trail")
    end
    member --> u28
    cto --> u29
    member --> u30
    member --> u31
    cto --> u31
    member --> u32
    reviewer --> u33
    cto --> u33
    cto --> u38
```

### P8 Context

```mermaid
flowchart LR
    member([Member])
    agent([Coding agent])
    subgraph P8 Context
        u34("Look up context for a task")
        u35("See statements by Evidence class")
    end
    member --> u34
    member --> u35
    agent --> u34
```

### P9 Agent

```mermaid
flowchart LR
    agent([Coding agent])
    member([Member])
    subgraph P9 Agent
        u39("Connect with an Agent token")
        u40("Ask for context")
        u41("Check before editing or opening a pull request")
        u42("Propose a Decision")
        u43("Acknowledge a change")
        u36("See changes in my inbox")
        u37("Acknowledge a change as a person")
    end
    agent --> u39
    agent --> u40
    agent --> u41
    agent --> u42
    agent --> u43
    member --> u36
    member --> u37
```

### P10 Operations

```mermaid
flowchart LR
    cto([CTO])
    subgraph P10 Operations
        u46("Recover from a bad day")
    end
    cto --> u46
```

### P11 Validation

```mermaid
flowchart LR
    cto([CTO])
    reviewer([Reviewer])
    subgraph P11 Validation
        u47("Run the demonstration walkthrough")
    end
    cto --> u47
    reviewer --> u47
```

## 2. People: screen by screen

Each screen has: what you see on arrival, the steps, and the six states.

### S1. Sign-in screen (use cases UC-01, UC-02, UC-03)

**On arrival:** the ContextFlow name, one button "Sign in with Google", and a short line "Use your company account."

**Steps**
1. A person opens the ContextFlow address in a browser. The sign-in screen appears.
2. The person taps "Sign in with Google". Google's own account picker opens.
3. The person picks their company account (ending in the company domain) and confirms.
4. **If the person is approved:** ContextFlow opens on the Projects screen (S4). The person sees only the Projects they belong to.
5. **If the person is new:** ContextFlow shows the waiting screen: "Your account is waiting for approval. You will see your Projects here once an Owner or Admin approves you." There is one button, "Sign out". Nothing else on the screen can be opened. (UC-02)
6. The person taps "Sign out" at any time (top right on every screen after sign-in, or on the waiting screen). The sign-in screen returns and going back in the browser does not show any data. (UC-03)
7. A person who picks a personal account (not the company domain) sees "This account is not allowed. Use your company account." and the button "Try again".

| State | What the person sees |
|---|---|
| Loading | After "Sign in with Google" a "Signing you in…" message and a disabled button until Google answers. |
| Happy path | Step 4 or 5 above. |
| Empty | Not applicable: the screen has no list. A person with no Projects (approved but not yet added) sees the Projects screen's empty state (S4). |
| Error | "We could not sign you in. Please try again." with "Try again". Google refusing or the person cancelling returns to the sign-in screen with the same line. |
| Partial | Signed in but the Projects list cannot be read: "You are signed in, but your Projects did not load." with "Reload". |
| Disabled | A person the CTO has disabled sees "Your account is switched off. Ask the CTO." and no way in, even if the browser still holds an older sign-in. The "Sign in with Google" button is disabled while Google is answering. |

### S2. Account approvals (UC-04) — Owner and Admin only

**On arrival:** a list titled "People waiting for approval" with name, email and date of first sign-in, and the buttons "Approve" and "Reject" on each row.

**Steps**
1. The CTO (or an Admin) opens "People" in the main menu and taps "Waiting for approval".
2. The CTO taps "Approve" on one row and confirms "Approve this person?" by tapping "Yes, approve". The row disappears and the person can now sign in. The person has no Projects yet.
3. The CTO taps "Reject" on another row, types a short note in the "Reason" field, and taps "Reject". The row disappears. The person sees the waiting screen as before.
4. If two people (the CTO and an Admin) approve the same person at once, the second one sees "Already approved by [name] a moment ago. Nothing was changed." and the list refreshes.
5. When someone leaves the company, the CTO opens "People", finds the name, taps "Switch off" and confirms. That person is signed out at their next action. Their Agent tokens stop working at once.

| State | What the person sees |
|---|---|
| Loading | A greyed list with "Loading…". |
| Happy path | Steps 1 to 3. |
| Empty | "Nobody is waiting for approval." |
| Error | "We could not load this list." with "Reload". A failed Approve shows "Not approved. Please try again." and the row stays. |
| Partial | The list shows rows but one row's name is missing: the row shows the email only and still works. |
| Disabled | A Member (not Owner or Admin) does not see "People" in the menu. If they type the address directly they see "You do not have access to this screen." The buttons are disabled while a decision is saving. |

### S3. Admin role requests (UC-05, UC-06)

**On arrival:** two parts: "Ask for a change" (for an Admin) and "Requests waiting" (for the CTO).

**Steps**
1. An Admin opens "People", taps a person's name, and taps "Ask to make this person an Admin". The Admin types a reason and taps "Send request". The Admin sees "Waiting for the CTO."
2. The CTO opens "People" then "Role requests". The request is listed with who asked, for whom, the reason and the date.
3. The CTO taps "Approve" or "Decline". The person's role changes (or does not) at their next action. The Admin sees the result in "My requests".
4. An Admin who taps "Approve" on their own request sees "You cannot approve your own request."

| State | What the person sees |
|---|---|
| Loading | "Loading…" on both parts. |
| Happy path | Steps 1 to 3. |
| Empty | "No requests are waiting." |
| Error | "The request was not saved. Please try again." |
| Partial | The request shows without the reason text if the reason did not load: "Reason not available" and the buttons still work. |
| Disabled | A Member sees neither part. The Admin cannot see "Approve" or "Decline" at all. |

### S4. Projects (UC-07, UC-14)

**On arrival:** a grid of Project cards showing name, number of Members and number of Documents. The CTO also sees "New Project".

**Steps**
1. The CTO taps "New Project", types the name in "Project name", optionally ticks "This Project holds client documents", and taps "Create". If the box is ticked, the CTO must also type in "Authorization note" what allows the client's documents to be stored, and may paste an email. The new card appears.
2. A Member opens a Project card. The Project opens on its Documents screen (S8).
3. A Member who types the address of a Project they do not belong to sees "You do not have access to this Project." The message gives no hint whether the Project exists. (UC-14)
4. A Member who has no Projects yet sees the empty state.

| State | What the person sees |
|---|---|
| Loading | Grey card shapes. |
| Happy path | Steps 1 to 3. |
| Empty | "You are not in any Project yet. Ask the CTO to add you." The CTO sees "No Projects yet. Create the first one." |
| Error | "We could not load your Projects." with "Reload". A failed create shows "The Project was not created." and keeps what was typed. |
| Partial | Some cards load and one shows "Details not available". It can still be opened. |
| Disabled | A Member does not see "New Project". "Create" is disabled until a name is typed and, for a client-owned Project, until the note is filled. |

### S5. Project members (UC-08, UC-09)

**On arrival:** a list of Members with role label, and for the CTO "Add Member".

**Steps**
1. The CTO opens a Project and taps "Members".
2. The CTO taps "Add Member", picks a name from "Approved people", and taps "Add". The person is listed.
3. The CTO taps the switch "Reviewer" next to a name. The Member can now confirm or dismiss Conflicts in this Project. A Reviewer cannot approve Decisions.
4. The CTO taps "Remove" next to a name and confirms. At their next action that person can no longer open the Project, and any Agent token they own can no longer read it.
5. A Member opening "Members" sees the list but no buttons.

| State | What the person sees |
|---|---|
| Loading | "Loading Members…". |
| Happy path | Steps 1 to 4. |
| Empty | "No Members yet." (CTO only, since a Project always has at least the CTO). |
| Error | "The change was not saved." and the list stays as before. |
| Partial | Names load, the Reviewer switches do not: switches show a spinner and a "Reload" link. |
| Disabled | Switches and buttons are not shown to a Member. "Add" is disabled until a name is picked. |

### S6. Agent tokens (UC-10, UC-11)

**On arrival:** "My Agent tokens", a table with name, created date, expiry date and state, and the button "New Agent token".

**Steps**
1. A Member opens their name menu and taps "Agent tokens".
2. The Member taps "New Agent token", types a name in "Name" (for example "my coding agent"), and taps "Create".
3. A box shows the token value once, with "Copy" and the line "Copy it now. It will not be shown again." The Member taps "Copy" and then "Done".
4. The new token appears in the table as "Active" with an expiry 30 days later.
5. The Member gives the value to their coding agent.
6. The Member taps "Revoke" next to a token and confirms "Revoke this token?" The state becomes "Revoked". The agent's next request is refused with a clear message.
7. After 30 days the state shows "Expired" and "Revoke" is no longer offered.

| State | What the person sees |
|---|---|
| Loading | "Loading…". |
| Happy path | Steps 2 to 4. |
| Empty | "You have no Agent tokens. Create one to let an agent read your Projects." |
| Error | "The token was not created." and nothing is shown. |
| Partial | The table shows names and dates but no "last used" time: the column says "Not available". |
| Disabled | "Create" is disabled until a name is typed. A person who has been switched off sees nothing here. "Revoke" is disabled once the token is revoked or expired. |

### S7. Daily limits (UC-12, UC-13)

**On arrival:** "My limits today": uploads used out of allowed, lookups used out of allowed, and the time they reset.

**Steps**
1. A Member opens "Daily limits" in the name menu and sees the counts for themselves and for each of their Agent tokens.
2. A Member who goes over a limit sees, on the next upload or lookup: "You have reached today's limit of [number] uploads. It resets at [time]. Ask the CTO to raise it." No upload starts.
3. The CTO opens "People", taps a name, taps "Daily limits", types a new number in "Uploads per day" or "Lookups per day", and taps "Save". The new limit applies at once.

| State | What the person sees |
|---|---|
| Loading | "Loading…". |
| Happy path | Steps 1 to 3. |
| Empty | A person who has done nothing today sees "0 of [number]". |
| Error | "Limits could not be loaded." The upload and lookup screens then do not block, but each shows the limit message again if the server refuses. |
| Partial | Uploads show, lookups do not: "Lookups: not available". |
| Disabled | "Save" is disabled until the number is valid (a whole number, above zero). A Member sees no "Save". |

### S8. Documents in a Project (UC-15, UC-16)

**On arrival:** a list titled "Documents" with name, owner, current Version number, date of last change and a status chip, plus the button "Upload document".

**Steps**
1. A Member opens a Project and sees the Documents list.
2. The Member taps a Document name. The Document page opens (S10).
3. On the Document page the Member taps "Download" next to a Version. The original document downloads, exactly as it was uploaded. (UC-16)
4. A Member can type in "Search Documents" to narrow the list by name.

| State | What the person sees |
|---|---|
| Loading | Grey rows. |
| Happy path | Steps 1 to 3. |
| Empty | "No Documents yet. Upload the first one." with the button "Upload document". |
| Error | "Documents could not be loaded." with "Reload". |
| Partial | The list shows, but one row has the chip "Not indexed yet" or "Failed" with a reason on hover. The row is still opened. |
| Disabled | "Upload document" is disabled for a Project marked as holding client documents until the authorization note is filled. It shows "Add the authorization note first." |

### S9. Upload (UC-17, UC-18, UC-19, UC-20)

**On arrival:** a box "Choose a document or drop it here", the line "PDF, Markdown or text, up to 25 MB", and a "Cancel" button.

**Steps**
1. In a Project, a Member taps "Upload document".
2. The Member picks a document from their computer or drops it into the box.
3. **Wrong type or too big:** at once, before anything is sent, the screen shows "This document was not accepted. Only PDF, Markdown and text are allowed, up to 25 MB." (UC-18) Nothing is stored.
4. **Same content as a document already in this Project:** the screen shows "This is already in the Project as [Document name], Version [number]." with the button "Open it". No second copy and no new Version are created. (UC-19) If the same content exists only in another Project, the Member sees nothing about it and the upload carries on as new.
5. **Otherwise:** the screen shows "Is this a new version of one of these?" with a list of likely matching Documents (similar name or similar text), each with "This is a new Version of this", and a choice "This is a new Document". (UC-20) Nothing is linked until the Member chooses. (Needs a sketch.)
6. The Member taps "This is a new Document", types the name in "Document name", and answers "Is this Document important for this Project?" with "Yes, important" or "No". There is no default. Then the Member taps "Upload". The Document appears with the status "Processing". (CTO decision of 2026-12-15)
7. The Member taps a matching Document instead. If the Member owns it, a new draft Version is created. If not, the draft waits for the CTO (S10).
8. The status moves to "Ready" when the document can be found in searches. If it cannot be read (for example a scanned PDF with no text), the status becomes "Failed" with the reason "No readable text found."
9. If two people upload different revisions of the same Document at the same moment, the second sees "[name] uploaded a Version a moment ago. Yours was not saved. Open the Document to see what changed." The attempt is recorded in the Audit trail only. It is not kept as a Version.

| State | What the person sees |
|---|---|
| Loading | A progress bar with the percentage while the document goes up, then "Checking…". |
| Happy path | Steps 5 to 8. |
| Empty | The box with no document yet: "Choose a document or drop it here". |
| Error | "The upload did not finish. Nothing was saved." with "Try again". A provider or network problem after the upload shows the document as "Processing" and retries on its own. |
| Partial | The document is stored but could not be indexed yet: status "Processing — will retry". The Member can still open and download it. |
| Disabled | "Upload" is disabled until a document is chosen and a choice is made on the suggestion list. All of S9 is disabled when the daily upload limit is used up (message from S7) or the Project is client-owned without a note. |

### S10. Document page: Versions, changes and ownership (UC-21, UC-22, UC-23, UC-24, UC-25, UC-49, UC-51, UC-52, UC-53, UC-54, UC-55)

**On arrival:** the Document name, owner, a Versions table (number, uploader, date, status, "Download"), and buttons "Upload new Version", "Compare" and "Request deletion".

**Steps**
1. A Member opens a Document and sees every Version, newest first, with the one in use marked "Current".
2. The Member taps "Compare" on a draft Version and sees the changed text side by side with the Current Version. (UC-21)
3. The Member taps "Download" on an old Version. The old document downloads exactly as it was. It has never been replaced. (UC-49)
4. **As the owner of an Important Document:** the Member taps "Upload new Version", picks a document, and sees "Draft Version [number] created. It waits for the CTO." The Current Version does not change. **As the owner of a Normal Document:** the Member sees "Version [number] created." and it becomes Current when processing finishes. (UC-22)
5. **As someone else (any Document):** the Member taps "Upload new Version" and sees "You are not the owner. Your Version will wait for the CTO." After uploading, the draft shows "Waiting for the CTO". (UC-23)
6. The CTO, or the Document's steward if one is named, opens "Waiting for you" from the main menu, opens the draft, taps "Accept" or "Reject" and types a reason. A rejected draft is kept in the list as "Rejected" with the reason. (UC-24)
7. The CTO taps "Change owner", picks a name, and taps "Save". The change is written to the Audit trail. Until then, a Document whose owner has left is treated as having no owner for revisions. (UC-25)
8. If two people accept or reject the same draft at the same moment, the second sees "Already decided by [name]. Current state: [state]." and nothing changes.
9. **Proposed, travel through Versions:** the Member taps a Version in the table, then "Open". The page shows that Version's text read-only with page numbers, and a header such as "Version 3 of 7, uploaded by [name] on [date]" with its state (Current, Draft, Rejected, Replaced). "Previous Version" and "Next Version" step through the list. A Version still processing shows "Text not ready yet". (UC-51)
10. **Proposed:** "Compare" has two choices, "From" and "To", so any two Versions can be compared, not only a draft with the Current one. Changed paragraphs show side by side. If the difference is too large: "The differences are too large to show here. Download both Versions." (UC-51)
11. **Proposed:** a date box "Show as of" gives, for a chosen date, "Current on [date]: Version [n]". If no Version was current then: "No Version was current on that date." (UC-51)
12. **Proposed:** the owner or the CTO taps "Name this Version", types a short "Label" (up to 60 characters, for example "Sent to the client") and taps "Save". The label shows beside the Version. Changing a label is written to the Audit trail. The Version itself never changes. (UC-52)
13. **Proposed:** on an older Version the owner or the CTO taps "Restore this Version". A message says "This makes a new Version [n+1] with the same content as Version [k]. Nothing is overwritten." A new draft appears, "Restored from Version [k]", and it follows the same approval rule as any other new Version. If it is the same as the Current Version: "This is already the Current Version." History is never rewound. (UC-53)
14. **Safeguard (accepted 2026-12-16):** the Document page shows "Important for this Project: Yes or No". Anyone who may upload can change it to "Yes". Only the CTO can change it to "No". If an approved Decision cites the Document, "No" is disabled with the note "An approved Decision uses this Document." Each change is written to the Audit trail. (UC-54)
15. **Safeguard (accepted 2026-12-16):** when the CTO opens a draft to accept it, the screen lists the approved Decisions and proposals that cite the Version being replaced. (UC-24)
16. **Document steward (chosen by the CTO, 2026-12-15):** the CTO taps "Document steward" on the Document page, picks a Member of the Project, and taps "Save". The page shows "Steward: [name]". New Versions then show "Waiting for [name], steward". The CTO taps "Remove" to take the role back, and waiting Versions return to "Waiting for the CTO". (UC-55)
17. **Document steward:** a steward opens "Waiting for you" and sees only the Versions of the Documents they look after. After "Accept" or "Reject" the Audit trail says "[name], steward, for the CTO". A steward who opens a Decision or a deletion request sees "Only the CTO can decide this." A steward cannot accept their own upload, and sees "Another person must accept your Version." A steward who leaves the Project or is disabled loses the role at once, and waiting Versions return to "Waiting for the CTO". The CTO can still accept any waiting Version. (accepted 2026-12-16) (UC-55)

| State | What the person sees |
|---|---|
| Loading | "Loading Versions…". |
| Happy path | Steps 1 to 6. |
| Empty | A Document always has one Version. A Document being created shows "Processing the first Version…". |
| Error | "This Document could not be loaded." with "Reload". "Compare" shows "The differences could not be shown." if the text cannot be read. |
| Partial | The Versions table loads but "Compare" is greyed with "Text not ready yet" for a Version still processing. |
| Disabled | "Accept" and "Reject" are shown only to the CTO. "Change owner" is shown only to the CTO. "Upload new Version" and "Restore this Version" are disabled when the daily upload limit is used up. "Name this Version" and "Restore this Version" are shown only to the owner and the CTO. |

### S11. Deletion (UC-26, UC-27)

**On arrival:** the form "Request deletion" (on a Document page), and for the CTO a queue "Deletion requests".

**Steps**
1. A Member who uploaded a Document taps "Request deletion" on its page.
2. The Member types a reason in "Reason for deletion" (required) and taps "Send request". The Document stays visible and agents keep using it. The page shows "Deletion requested. Waiting for the CTO." (UC-26)
3. A Member cannot request deletion of a Document the CTO uploaded. The button is not shown.
4. The CTO opens "Deletion requests", reads the reason, and taps "Approve deletion" or "Reject". A rejection changes nothing. (UC-27)
5. On approval the Document, its Versions and its stored original disappear. The Audit trail keeps who, when, what and the reason, but no content.
6. If an approved Decision cites this Document, the request is not accepted: "This Document is cited by the approved Decision [title]. Replace that Decision first." The message names each such Decision. Decisions that are only proposed or rejected do not stop the deletion. After a deletion, a replaced Decision that cited the Document still reads normally and shows "Source removed on [date]."
7. The CTO deleting their own Document must also type a reason. No second approval is asked.
8. If two people decide the same request at once, the second sees the first person's decision and nothing changes.

| State | What the person sees |
|---|---|
| Loading | "Loading…". |
| Happy path | Steps 1, 2, 4 and 5. |
| Empty | "No deletion requests are waiting." (CTO queue). |
| Error | "The request was not sent. Your reason is kept. Try again." |
| Partial | The request shows without the list of citing Decisions while it loads: "Checking Decisions…" and "Approve deletion" stays disabled until the check ends. |
| Disabled | "Send request" is disabled until a reason is typed. "Request deletion" is not shown for a CTO-uploaded Document (to Members). "Approve deletion" is shown only to the CTO. |

### S12. Decisions (UC-28, UC-29, UC-30, UC-31)

**On arrival:** a list of Decisions with title, state chip (Proposed, Approved, Rejected, Replaced), Client sign-off chip (Not required, Required, Obtained), and the button "Propose a Decision".

**Steps**
1. A Member taps "Propose a Decision", types a title in "Title" and the statement in "Statement", picks the source Version in "Based on", chooses the Evidence class (Assumption, Unknown, Code read, Test verified) in "Evidence", and taps "Send for approval". For "Test verified" the Member must paste a link or the test output in "Proof". The Decision shows as "Proposed". (UC-28)
2. A Reviewer and every Member of the Project see the Decision in the list. They cannot approve it.
3. The CTO opens the Decision, types a reason in "Reason", and taps "Approve" or "Reject". If the Version it is based on has been replaced since it was proposed, the proposal shows "Source changed", "Approve" is disabled, and nothing is approved (see step 8). (UC-29)
4. If two people try to approve or reject the same Decision at once, the second sees "[CTO name] already approved this at [time]. Reason: [reason]." and nothing changes. If the Decision was changed after the second person opened it, that person sees "This proposal changed after you opened it. Review it again." Both attempts are written to the Audit trail.
5. Approving a Decision that replaces an earlier one marks the earlier one "Replaced" and keeps it in the list. The Decision page shows a "History" panel with every earlier state, who changed it and when. (UC-30)
6. On the Decision page, "Client sign-off" has three choices: "Not required", "Required", "Obtained". A Member choosing "Obtained" must attach an email in "Email from the client". The CTO choosing "Obtained" must type a short "Note", and may attach an email. The CTO's approval works whatever the sign-off says. (UC-31)
7. ContextFlow never contacts the client.
8. **Proposed (CTO choice 2026-12-15, flow 2):** when the source Version of a waiting proposal is replaced, the proposal shows "Source changed" and "Approve" is disabled. Two buttons appear: "Use the new Version" (the proposal now points to the new Version and the CTO reviews it again) and "Reject". (UC-29)
9. **Proposed:** when two or more proposals replace the same Decision, the CTO sees them together under "Proposals for the same Decision", side by side with that Decision, each with who proposed it, when, and the reason. After the CTO approves one, each other proposal shows "The Decision it replaces has changed" with "Replace the newer Decision instead" and "Reject". Approve is disabled on them. (UC-29)
10. **Proposed:** every proposal shows "Waiting for the CTO since [date], [n] days" to its proposer and to the CTO. "Waiting for you" lists the oldest first. When a proposal is more than 3 days old, the CTO sees a banner "[n] proposals have waited more than 3 days". Nothing is approved, rejected or removed because of age. (UC-29)
11. **Proposed:** a proposal shows "Conflict check: Processing", or "Failed. Try again" with a "Try again" button after 3 automatic tries. The CTO may approve while it shows either. If a result arrives later, it appears on the Decision as "Suggested" and the Reviewers see a line in their Inbox. (UC-32)

| State | What the person sees |
|---|---|
| Loading | Grey rows. |
| Happy path | Steps 1 to 6. |
| Empty | "No Decisions yet. Propose the first one." |
| Error | "The Decision was not saved. What you typed is kept." |
| Partial | The Decision shows but its "History" panel says "History could not be loaded." with "Reload". |
| Disabled | "Approve" and "Reject" are shown only to the CTO and are disabled until a reason is typed. "Approve" is also disabled while the proposal shows "Source changed" or "The Decision it replaces has changed". "Send for approval" is disabled until Title, Statement and Based on are filled. "Obtained" is disabled until the email (Member) or note (CTO) is given. |

### S13. Conflicts (UC-32, UC-33)

**On arrival:** a panel "Possible Conflicts" listing passages that look as if they disagree with an approved Decision, each with the Decision, the passage, its source Version and the buttons "Confirm" and "Dismiss".

**Steps**
1. A Member opens a Decision and sees "Possible Conflicts" with the count. (UC-32)
2. A Reviewer or the CTO opens one entry, reads both sides side by side, and taps "Confirm" or "Dismiss". For "Dismiss" a reason must be typed. (UC-33)
3. A suggestion alone changes nothing for agents. Once confirmed, agents see the Conflict next to the Decision.
4. The person who proposed the Decision cannot resolve a Conflict on it (except the CTO).

| State | What the person sees |
|---|---|
| Loading | "Looking for Conflicts…". |
| Happy path | Steps 1 to 3. |
| Empty | "No possible Conflicts." |
| Error | "Conflicts could not be loaded." |
| Partial | Some suggestions show and the search is still running: "More may appear." |
| Disabled | "Confirm" and "Dismiss" are not shown to a Member without the Reviewer permission. For the proposer they show "You proposed this. Another person must resolve it." |

### S14. Context lookup (UC-34, UC-35)

**On arrival:** a box "What are you working on?" and a Project picker.

**Steps**
1. A Member picks a Project, types a short description of a task in "What are you working on?" (or picks one or more Decisions), and taps "Find context".
2. The screen shows a Context package: sections "Approved", "Waiting for approval", "Assumptions", "Unknown", "Code read" and "Test verified". Every line shows its source Document, Version and place in the document. (UC-35)
3. Approved Decisions appear only in "Approved". Proposed ones appear only under "Waiting for approval", marked as not current.
4. If nothing is approved for the task the screen says "No approved context found for this task." It never shows draft content as if it were current.
5. A confirmed Conflict is shown next to the Decision it affects.
6. Lookups return in under three seconds for a Project of up to 500 Documents.

| State | What the person sees |
|---|---|
| Loading | "Finding context…". |
| Happy path | Steps 2 to 5. |
| Empty | Step 4. |
| Error | "Context could not be built. Try again." |
| Partial | Some Documents are not indexed yet: "Some Documents are still being processed: [names]. This answer may be incomplete." |
| Disabled | "Find context" is disabled until a Project and a task are given, and when the daily lookup limit is used up. |

### S15. Inbox and banner (UC-36, UC-37)

**On arrival:** a bell icon with a count, a banner at the top when something needs an Acknowledgment, and an "Inbox" page. (Needs a sketch.)

**Steps**
1. When the CTO approves a Decision, every Member of that Project sees a banner "A Decision changed: [title]" and a new line in "Inbox". (There is no email and no chat message.) (UC-36)
2. The Member opens the line, reads what changed (old and new text), and taps "I have seen this". The line moves to "Acknowledged" and the banner count goes down. (UC-37)
3. A Member who is not in the Project sees nothing.
4. The Member's Agent tokens are flagged for the same change too, and the agent may acknowledge it separately. The Member's own "I have seen this" is the one that is required.
5. **Proposed (flow 2):** if the Member taps "I have seen this" twice (two tabs, a double tap), the second tap changes nothing and says "You already acknowledged this at [time]." (UC-37)
6. **Proposed:** a Member who is removed from the Project no longer sees its Inbox. Their waiting lines are closed as "Not acknowledged: removed on [date]" and stay in the Audit trail (S16). If the Member is added back, only changes made after that appear. (UC-37)

| State | What the person sees |
|---|---|
| Loading | "Loading Inbox…". |
| Happy path | Steps 1 and 2. |
| Empty | "Nothing to acknowledge." |
| Error | "Your Inbox could not be loaded." The banner stays hidden and "Reload" appears. |
| Partial | The Inbox shows titles but not the old and new text: "Details not available." The button is still offered. |
| Disabled | Once acknowledged, "I have seen this" is disabled. |

### S16. Audit trail (UC-38)

**On arrival:** a table of events: time, who (a person, or an Agent token with its owner), what, and what it was done to. Filters for person, action and date.

**Steps**
1. The CTO or an Admin opens "Audit trail" in the main menu.
2. The CTO types a name in "Person" and picks "Approved a Decision" in "Action" and taps "Filter". The matching rows show.
3. A row for a refused action appears too, marked "Refused".
4. A row for a context lookup shows who, which Project and which Decisions. It shows no document text.
5. Rows cannot be changed or removed.

| State | What the person sees |
|---|---|
| Loading | "Loading…". |
| Happy path | Steps 2 to 4. |
| Empty | "No events match." |
| Error | "The Audit trail could not be loaded." |
| Partial | Rows load without the target name: the row shows the target's id and "Name not available". |
| Disabled | A Member does not see "Audit trail" in the menu; typed in directly it shows "You do not have access to this screen." |

## 3. The coding agent (no screens)

An agent works through its Agent token. The agent never signs in with Google. Everything below is described as what the agent asks and what ContextFlow answers.

### A1. Connect (UC-39)
1. The Member gives the agent its Agent token (S6, step 5).
2. The agent connects and asks "Which Projects can I read?"
3. ContextFlow answers with the Projects the token's owner belongs to, and nothing else.
4. A request with no token is refused. A revoked or expired token is refused with "This token is no longer valid."

### A2. Ask for context (UC-40)
1. The agent names a Project and one or more Decisions, or a short task label, and asks for context.
2. ContextFlow answers with approved Decisions, their sources (Document, Version, place), the Evidence classes, any confirmed Conflicts, and a digest that stands for "this is what you were told".
3. If nothing is approved the answer says "No approved context found." and the agent must not invent behaviour.
4. A request for a Project the owner is not in is refused with no hint that it exists.
5. Over the daily limit: "Daily limit reached. Resets at [time]."

### A3. Check before editing or opening a pull request (UC-41)
1. Before it edits affected code, and again before it opens a pull request, the agent sends its digest and asks "Is my context still current?"
2. **Nothing changed:** "Context is current."
3. **A Decision or Version the agent used has changed:** "Pause. [title] changed." with the difference. The agent must stop the affected work and ask its developer.
4. **A change that does not touch what the agent used:** "Something changed that does not affect you." The agent may continue.
5. A Decision that changed in the Project but was never fetched by this agent still flags this agent at its next check.
6. ContextFlow does not push anything. The agent learns of a change only when it asks.
7a. **Proposed (flow 2):** the context the agent holds carries a stamp of the Decisions it was built from. If a Decision was approved while it was being built, the stamp differs and this check says "Pause. [title] changed."
7. **ContextFlow cannot confirm the answer** (for example the database is unreachable during a failover): "Cannot confirm your context is current. Pause." The agent must stop the affected work, never carry on from what it was told earlier. A check is never answered from stored or last-known data.

### A4. Propose a Decision (UC-42)
1. The agent sends a title, a statement, the source Version, the Evidence class and a unique request number.
2. ContextFlow records a "Proposed" Decision. The agent is told it is not current.
3. Sending the same request again (for example after a timeout) returns the same Decision, with no second copy.
4. Sending the same request number with a different statement is refused: "This request number was already used for a different proposal [id]. Send a new request number to propose something new." Nothing is created or changed. (Proposed, flow 2.)
5. An agent can never approve.

### A5. Acknowledge (UC-43)
1. The agent sends the id of the change it has seen.
2. ContextFlow records the Acknowledgment for the agent. Doing it twice changes nothing.
3. The developer's own acknowledgment in the Inbox (S15) is still needed.

| State | What the agent is told |
|---|---|
| Loading | Not applicable: the agent waits for the answer. |
| Happy path | The steps above. |
| Empty | "No approved context found." or "No Projects." |
| Error | A plain reason: "Not signed in", "Token expired", "Not found", "Try again later", or "Cannot confirm your context is current. Pause." |
| Partial | "Some Documents are not indexed yet: [names]. This answer may be incomplete." |
| Disabled | Over the daily limit, or the owner has been switched off: "This token is no longer valid." |

## 4. People who build and check ContextFlow

These are not screens. They are the checks the CTO or a developer does by hand, so a person can follow them.

### B1. Read the approved design (UC-50)
1. The CTO or a developer opens the Confluence page "Architecture: ContextFlow V1".
2. They read which module owns what, and which answers differ from the original plan.

### B2. Add a new module without touching the core (UC-44)
1. A developer adds a new module folder with its own README and TECHNICAL notes.
2. The module appears at start-up with no change to the core.
3. The developer makes one module read another module's data directly. The automatic check fails with "Module [A] must not use module [B]."
4. The developer writes an event name as plain text. The check fails with "Use the event list."

### B3. Everything works the same after the move off Supabase (UC-45)
1. A developer runs the saved examples of today's uploads and searches on the new database on their own computer.
2. Every saved example gives the same answer as before.
3. No call to Supabase remains anywhere in the app.
4. A person from Project A asks for something in Project B directly in the database. It returns nothing.

### B4. Recover from a bad day (UC-46)
1. The CTO reads the written recovery plan and the agreed recovery targets (still to be approved).
2. A developer restores a backup into an empty practice database.
3. The row counts, stored-document counts and checks of the restored data match the original.
4. The CTO approves the targets and the cost alert limits in writing.

### B5. The demonstration walkthrough (UC-47)
1. A developer loads the made-up OMNIX documents and the made-up code-reading report as two separate Documents. No real client data is used until the client confirms in writing.
2. The CTO proposes the cancellation Decision. The system shows a possible Conflict with what the report observed, labelled "Code read", not "Test verified".
3. A Reviewer confirms the Conflict. The CTO approves the Decision with a reason.
4. A coding agent asks for context, gets the approved Decision, and later checks again. It is told "Pause. Decision changed."
5. The agent acknowledges. The developer acknowledges in the Inbox.
6. A person from another Project tries the same Decision and is refused.
7. The team writes down what the run cost for storage, provider use and infrastructure.

## 5. Where each use case is covered

| Use case | Steps |
|---|---|
| UC-01 Sign in with a company Google account | S1 steps 1 to 4, 7 |
| UC-02 Wait for approval as a new person | S1 step 5 |
| UC-03 Sign out | S1 step 6 |
| UC-04 Approve or reject a new person | S2 steps 1 to 5 |
| UC-05 Ask for an Admin role change | S3 step 1 |
| UC-06 Decide an Admin role change | S3 steps 2 to 4 |
| UC-07 Create a Project | S4 step 1 |
| UC-08 Add or remove a Member | S5 steps 1, 2, 4 |
| UC-09 Give or remove the Reviewer permission | S5 step 3 |
| UC-10 Create an Agent token | S6 steps 1 to 5 |
| UC-11 Revoke an Agent token | S6 steps 6, 7 |
| UC-12 See my daily limits | S7 steps 1, 2 |
| UC-13 Raise someone's daily limit | S7 step 3 |
| UC-14 Be refused another Project's data | S4 step 3 |
| UC-15 Browse Documents in a Project | S8 steps 1, 2, 4 |
| UC-16 Download a source document | S8 step 3 |
| UC-17 Upload a document | S9 steps 1, 2, 6 to 8 |
| UC-18 Be told an upload is not accepted | S9 step 3 |
| UC-19 Be told the document is already there | S9 step 4 |
| UC-20 Choose a matching Document or a new Document | S9 steps 5 to 7 |
| UC-21 See Versions, differences and indexing status | S10 steps 1, 2 and S9 step 8 |
| UC-22 Submit a new Version as the owner | S10 step 4 |
| UC-23 Submit a revision as a non-owner and wait | S10 step 5 |
| UC-24 Accept or reject a revision | S10 steps 6, 8 |
| UC-25 Reassign a Document owner | S10 step 7 |
| UC-26 Request deletion with a reason | S11 steps 1 to 3, 7 |
| UC-27 Decide a Deletion request | S11 steps 4 to 6, 8 |
| UC-28 Propose a Decision | S12 step 1 |
| UC-29 Approve or reject a Decision | S12 steps 3, 4 |
| UC-30 See a Decision's history and what replaced it | S12 step 5 |
| UC-31 Record Client sign-off | S12 steps 6, 7 |
| UC-32 See suggested Conflicts | S13 step 1 |
| UC-33 Confirm or dismiss a Conflict | S13 steps 2 to 4 |
| UC-34 Look up context for a task | S14 steps 1, 6 |
| UC-35 See statements by Evidence class | S14 steps 2 to 5 |
| UC-36 See changes in my inbox | S15 step 1 |
| UC-37 Acknowledge a change as a person | S15 steps 2 to 4 |
| UC-38 Read the Audit trail | S16 steps 1 to 5 |
| UC-39 Connect with an Agent token | A1 |
| UC-40 Ask for context | A2 |
| UC-41 Check before editing or opening a pull request | A3 |
| UC-42 Propose a Decision (agent) | A4 |
| UC-43 Acknowledge a change (agent) | A5 |
| UC-44 Add a new module without touching the core | B2 |
| UC-45 Everything works the same after the move off Supabase | B3 |
| UC-46 Recover from a bad day | B4 |
| UC-47 Run the demonstration walkthrough | B5 |
| UC-49 See that an older Version is never changed | S10 step 3 |
| UC-50 Read the approved design | B1 |
| UC-51 Travel through Versions and compare any two (proposed) | S10 steps 9 to 11 |
| UC-52 Name a Version (proposed) | S10 step 12 |
| UC-53 Restore a Version as a new Version (proposed) | S10 step 13 |
| UC-54 Say whether a Document is important for the Project | S9 step 6; S10 step 14 (change, proposed) |
| UC-55 Name a steward for a Document (proposed) | S10 steps 16 and 17 |

UC-48 was dropped during drafting; the number is left unused so the diagrams and this table stay in step.

## 6. Open points for the PM

1. **Screen words** are proposals. The PM should correct labels, tone and the product's own terms.
2. **Upload suggestion list (S9 step 5) and Inbox (S15)** need a sketch before building.
3. **How an agent names its work** (A2 step 1): project plus Decision ids or a task label, not yet confirmed (open item O-4).
4. **Exact project roles** beyond Reviewer (open item O-3). No other project role is described here.
5. **How long an Inbox line stays** and whether old Acknowledgments can be hidden: not decided. This draft keeps them.
6. **What "disabled" looks like** (greyed button, hidden button, or a message) is not decided. The draft uses a message or a hidden control as written in each table.
7. **Retention of the Audit trail** (open item O-6): none is described.

---

docs/user-journey.md draft is complete. PM review required before this document is used for testing. PM should read as a first-time user and correct tone, terminology, missing steps, and edge cases. After approval update STATUS to APPROVED.
