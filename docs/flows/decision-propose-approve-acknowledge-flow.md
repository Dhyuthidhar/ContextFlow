# Flow 2: propose, approve and acknowledge a Decision

STATUS: DRAFT, in progress (2026-12-10). Failure scenarios are being worked through one at a time with the CTO. Not final. `api-contract` must not start until this is approved.

Features covered: CF-DEC-01, CF-DEC-02, CF-DEC-03, CF-DEC-04, CF-DEC-05, CF-AUD-01 (P7); CF-CTX-02 (P8); CF-AGT-03, CF-AGT-04, CF-AGT-05, CF-AGT-06 (P9).

Labels: **[CTO]** the CTO decided it in the design conversation of 2026-12-10 (not yet a row on the Requirement answers page); **[proposed]** my proposal, unanswered; **[open]** needs an answer.

Rules that apply throughout: only the CTO approves (CON-20261209-15); the first action wins and the second is rejected with a clear message (CON-20261209-13); consistency over availability (CON-20261209-28); Invisible AI (CON-20261209-29): suggestions appear only as "Suggested" and a person confirms.

## 1. Happy path

| # | Who | What happens |
|---|---|---|
| 1 | Member, or an agent through `propose_decision` | Proposes a Decision: title, statement, scope, source Version(s), evidence class. An agent sends an idempotency key; a retry makes one proposal. |
| 2 | Entry layer | Checks the session and Project membership, and that the source Version exists. "Test verified" needs a link or pasted output. Anyone in the Project may propose. |
| 3 | Decisions | One transaction: the Decision is saved as Proposed, an Audit event is written, `decision.proposed`† is published and a job is queued. |
| 4 | Worker | Finds related approved Decisions and passages (the entry layer composes Search and Decisions). Matches are stored as Suggested Conflicts and block nothing. |
| 5 | CTO | Opens "Waiting for you": statement, citation, evidence badge, Suggested Conflicts, Client sign-off field. |
| 6 | CTO | Approves or rejects with a written reason. The call carries the counter the CTO saw (section 3). First wins. |
| 7 | Decisions | One transaction: state, reason, time and approver saved; a Decision it replaces becomes Superseded; the change record and Audit event are written; `decision.approved` is published. |
| 8 | Agent | The next `inspect_changes` call compares digests (primary database). A relevant change answers "pause" with the difference; an irrelevant one only informs. An agent that never fetched the Decision is still flagged. If the answer cannot be confirmed: "Cannot confirm your context is current. Pause." |
| 9 | Members | The Inbox and banner list what each Member still owes. Acknowledging saves an Acknowledgment and an Audit event. An agent's Acknowledgment never counts for its developer. |

† Event name not in the approved terms table; added only after approval.

## 2. Who owes an Acknowledgment: one change record [CTO]

- One **change record** per change, written in the same transaction as the approval. Proposed name `decision_changes` (not in the approved terms: [open], like `passages` in flow 1).
- It holds the Decision, what changed (approved, superseded, rejected), the time, the CTO's reason, and **`actor_type`** (Member, Reviewer, CTO, agent token). For an agent token it also holds the token and its owning developer (CON-20261209-22).
- The Decisions module owns it. The Agent module owns `acknowledgments`. The entry layer joins them at read time and passes plain data.
- A Member owes every change in their Projects made after they joined, minus their own Acknowledgments. [proposed] A Member who is removed loses the list on their next call; past Acknowledgments stay in the Audit trail.
- Agents are flagged by the digest check at their next `inspect_changes` call, not by rows.
- Rejected here: one row per Member written at approval (A) and a queue job writing rows after approval (C).

## 3. Failure 1: two actions on the same proposal at once [CTO]

Cases: the CTO approves twice (two tabs, a double tap), or approves in one tab and rejects in another.

Decided: a combination of three mechanisms, each in its own place.
1. **Approve or reject:** the call carries the counter the CTO saw (an `If-Match` header, so the word Version stays free for documents). One conditional statement checks both the state (still Proposed) and the counter. If it changes nothing, the action loses.
2. **Supersession:** when an approval replaces an older Decision, the older row is also locked, always in id order, inside the same transaction, so two proposals cannot both replace the same Decision. The lock lasts milliseconds and ends at commit. CON-20261209-13's "no locks" means no lock while a person decides.
3. **Cost:** one small counter column on `decisions` and one header in the API contract.

Messages: already decided, "[Name] already approved this at [time]. Reason: ..."; changed after opening, "This proposal changed after you opened it. Review it again." Both attempts go to the Audit trail.

Needs doing: journey S12 step 4 has only the first message; add the second when the flow is approved.

Reason for the combination: today a proposed Decision cannot be edited or withdrawn (S12), so the risk is small, but only the CTO's approval must always bind to what the CTO saw, and adding the counter later would change the contract for every client.

## 4. Failures still to work through

2. The source Version is replaced while the proposal waits.
3. Two proposals try to replace the same Decision.
4. The Decision is approved while an agent is mid-task (digest changes during a `get_context` build).
5. Acknowledgment twice, from the agent and the person, and a removed Member.
6. The proposer's agent retries with the same key but a different payload.
7. Suggested Conflicts job fails or is slow.
8. The CTO is unavailable (accepted risk E9: no deputy).
