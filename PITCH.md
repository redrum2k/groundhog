# Groundhog — live Railway pitch

Prepared October 25, 2026. Total demo budget: three minutes, including narration,
typing, wallet signing, transaction waits, and both cases. Aim for roughly
2–2½ minutes of spoken material, delivered alongside the actions. Rehearse the
whole flow against the three-minute limit; chain latency is variable. Show the
Oakland order live, then a separate order already in human review for the second
case. Disclose that preparation. The complete second-order walkthrough below is
for setup/rehearsal or a longer demo, not another full checkout inside three minutes.
Present the Railway-hosted primary aggregate app at `/` or `/live`, using synthetic
source data and actual Base Commerce Payments transactions on Base Sepolia with
test USDC. This script describes the intended live run; it does not attest the
current deployment configuration or a completed transaction.

Demo scope: preserve the request-to-cash prompts and actions, and explain the
self-improvement loop during the narration. The proposal/test/approval/activation
loop is implemented in the separate broker compatibility profile; this aggregate
order does not activate it. Do not enter reusable guidance, open learning controls,
or present the second order as a demonstration of improvement. The two cases show
different evidence outcomes: **Oakland → cited rejection → acceptance → capture**;
**missing identity-level evidence → uncertainty → human review → funds held**.
The speech distinguishes those outcomes from the separately implemented improvement
loop. The source data stays intact; no missing-ZIP fault is needed.

Three-minute rehearsal budget: 0:00–1:45 Oakland journey; 1:45–2:20 prepared
second case; 2:20–2:45 improvement closing; 2:45–3:00 timing margin. These are
targets, not guaranteed wallet/model/chain latency. If case one runs long, shorten
the explanation and show the second case's held state; keep optional return for Q&A.

## Main demo — Oakland complaint

1. **Create the request — put money behind the promise**

   Type: `SF adults 25–34 interested in fitness, counts by ZIP.`

   Say: “A customer says your data is wrong. Do you fix it, defend it, or stop payment? Groundhog connects that decision to the evidence. This is our live Railway deployment. We're playing Summit Fitness, ordering a dataset from Bayline Data.”

2. **Clarify fitness**

   When asked what fitness means, type: `Gym membership or fitness-app use.`

   Say: “Fitness is ambiguous. Groundhog asks before it commits. Our answer becomes a requirement the delivered data must satisfy.”

   To skip this clarification during a shorter demo, start with:
   `SF adults 25–34, gym membership or fitness app use, counts by ZIP.`

3. **Review and accept the agreement**

   Action: prepare the quote if prompted, inspect its terms, and use the agreement acceptance control.

   Say: “Acceptance freezes the scope, price, and source versions and hashes. Now we have a concrete promise to verify, even if the source registry changes later.”

4. **Fund the order**

   Action: connect the buyer wallet on Base Sepolia. Use the agreement/payment
   control, review the exact amount, and sign the displayed funding authorization
   in MetaMask. Acceptance and funding may share a checkout control. Show
   **Held in escrow** after confirmation; production must wait for confirmed funds.

   Say: “The data is synthetic. The payment uses an actual transaction on Base Sepolia with test USDC. My wallet signs an authorization for the exact amount; Commerce Payments holds it in escrow. Work starts after funding is confirmed.”

5. **Show production and verification**

   Action: show the delivery checks and CSV preview.

   Say: “A separate verifier reopens the actual CSV and source bytes. It checks coverage, provenance, and suppression against the frozen agreement. A confident model response can't replace those checks.”

   **Open the complaint promptly once delivery appears; its review window is 60 seconds.**

6. **Submit the Oakland complaint**

   Action: click **Object**, enter this, then **Send complaint**:
   `Oakland should be in there.`

   Say: “Let's challenge it: Oakland should be in there. Payment stays held while Groundhog investigates whether that was actually promised.”

   Keep this wording scope-only. Adding a count concern creates another question to resolve.

7. **Show the finding and citations**

   Action: inspect the accepted geography and supporting evidence.

   Say, once the finding supports it: “Here's the citation: San Francisco. The frozen evidence supports that scope, so Oakland wasn't owed. Groundhog can defend the provider's work with an inspectable reason.”

   No additional prompt is needed for this stage.

8. **Accept the delivery**

   Action: click **Accept verified delivery** when available.

   Say: “I accept the delivery. The model has no payment authority. The backend rechecks current verification, resolved disputes, and exact funding before the operator can capture.”

   Finish the dispute interaction within its **60-second window**, including model processing time.

9. **Show settlement**

   Action: wait for confirmed **Paid to provider** with a non-simulated payment.
   Open **Payment activity** and show the capture transaction hash; use that exact
   hash to open its Base Sepolia explorer record. Keep the funding and capture
   transactions distinct.

   Say only once that state appears: “The capture is confirmed. Here's the on-chain transaction paying the provider.”

   If it still says **Release pending**, say:
   “Release is pending; settlement hasn't completed yet.”

## Second case — missing identity-level evidence

**On-stage version, roughly 30–35 seconds.** Switch to the second order prepared
using the walkthrough below. Show its complaint, evidence request/customer reply,
human-review state and **Held in escrow** status. This is a different funded order
from the captured Oakland case. Use separate browser profiles to keep them open:
the app saves its selected run in local storage, so two ordinary tabs share the
saved selection when reloaded. Both profiles need the hosted login, and any profile
used for funding needs its buyer wallet connected.

Say: “Here's a second order we prepared before this presentation. The customer
asks: could people be counted in both ZIPs? The contract assumes disjoint groups,
but these aggregate files contain no identity-level proof. Groundhog asks for
evidence. The customer has none, so it escalates and keeps payment held. The first
case had evidence to defend the delivery; this one needs a human decision.”

Narrate this only when the actual case supports it. Prior qualification recorded
an UNKNOWN outcome for the identity-overlap concern with mock settlement; it is
not a guarantee of the current Railway model's response or testnet result.

### Full second-order flow — setup, rehearsal, or extended demo

1. **Start a separate order.** In the second browser profile, open `/`, then
   **Customer view**. If a previous run is selected, choose **New request**.
   Enter `SF adults 25–34 interested in fitness, counts by ZIP.` and click
   **Create request**. Do not add this complaint to the already captured Oakland
   order: a later complaint cannot undo its submitted capture.

2. **Answer intake.** When asked what fitness means, enter
   `Gym membership or fitness-app use.` and click **Submit answer**. If another
   question appears, answer the actual question consistently with that scope.
   For a shorter fresh run, use the original shortcut prompt:
   `SF adults 25–34, gym membership or fitness app use, counts by ZIP.`

3. **Accept and fund.** Click **Prepare quote** if shown. Inspect
   **Agreement & payment details**, then choose **Accept & pay $[displayed amount]**.
   Sign the exact funding authorization in MetaMask on Base Sepolia. If the
   agreement was already accepted, the funding button is **Pay $[displayed amount]**.
   Wait for **Held in escrow** and verified delivery. This order has its own
   authorization and payment; the first order's funds do not carry over.

4. **Object before accepting delivery.** Return to **Customer view**, click
   **Object**, enter the following exactly, then click **Send complaint**:

   `Could people be counted in both ZIPs? Show identity-level matching evidence.`

   Submit within the delivery's original **60-second review window**. Do not click
   **Accept verified delivery**, request an expansion, or wait for review expiry.
   This asks for empirical evidence, not a change to the accepted ZIP coverage.

5. **Inspect the assessment.** Follow **Run → Finding** and the investigation,
   or view the assessment in **Customer view**. The intended contrast is an
   inconclusive finding or evidence request: the declared disjointness assumption
   cannot establish identity-level matching. Read the actual explanation. If it
   goes straight to human review, skip step 6.

6. **Answer the evidence request honestly.** In **Customer view**, find the
   **Evidence request**. When it asks for evidence you do not possess, click
   **I don’t have this evidence**. That button submits
   `I cannot provide this evidence.` and routes the unresolved concern to human
   review. Alternatively, type that exact sentence in **Evidence answer** and
   click **Send reply**. There are no evidence checkboxes to select for this
   ordinary complaint question. Answer before the displayed deadline; answers
   do not restart the dispute's 60-second clock.

7. **Open human review.** Choose **Open human review** in Customer view, or
   **Escalated to a person: settle the dispute** in Run view. Show the unresolved
   concern and **Held in escrow**. The reviewer panel offers **Approve**, **Reject**,
   **Ask**, and **Escalate**, with server-provided availability and explanations.

8. **Choose the held-funds ending.** In **Reason or evidence answer**, enter:

   `Identity-level matching evidence is unavailable. Keep this concern in human review; no payment release is authorized by this decision.`

   Leave **Guidance for similar cases (optional)** blank. Leave the optional
   **Supporting evidence** selections empty for this remedy-only decision; the
   backend retains current verification citations when none are selected. Click
   **Escalate** when enabled. Expect **Escalated for review** and funds still held.
   This records a human decision to retain review; it does not resolve the facts.
   Stop here for the main pitch. This is the state to prepare before presenting.

### What each human-review option means

| UI option | Effect | Choice for this pitch |
| --- | --- | --- |
| **Escalate** | Records continued human review; no capture or return is authorized. | Main ending: show uncertainty and held funds. |
| **Approve** | Approves the proposed return of eligible uncaptured funds. It does not approve the dataset or pay the provider. | Optional return ending below. |
| **Reject** | Rejects the proposed remedy and retains human review. It does not reject the factual complaint or authorize collection. | Skip for this story. |
| **Ask** | Requests another bounded evidence answer if the question budget and original deadline permit it. | Skip when the customer has already said no evidence is available. |

### Optional extended ending — return the second order's funds

Use this instead of stopping on held funds, or after the recorded escalation if
**Approve** remains enabled. In the reviewer panel, replace the reason with:

`Approve returning this order's uncaptured funds because the identity-level concern remains unresolved. This commercial decision does not establish duplicate counting or change the accepted agreement.`

Keep reusable guidance blank and click **Approve** only when the adjacent server
explanation offers return of uncaptured funds. Expect **Return approved** followed
by **Return pending** / **Waiting for confirmation**. Wait for **Funds returned**.
Open the funding/payment panel's **Payment activity** and show this order's
confirmed **void** transaction hash on the Base Sepolia explorer.

Say after confirmation: “The human controller approved returning the held funds.
The return is confirmed on-chain. The factual uncertainty remains on the record.”

While pending, say: “The return is approved, but confirmation is still pending.”
This is a return of uncaptured escrow, not a refund of the first order's captured
payment. Do not click **Accept verified delivery** to resolve this case.

### Branches to handle during rehearsal

- **Definitive finding instead of uncertainty:** inspect it and narrate what the
  system actually found. Do not force the UNKNOWN script or describe a confirmed
  defect without evidence. Rehearse the exact prompt on the deployed build before
  selecting it as the second case.
- **Supporting evidence (required) appears:** this is a different evidence-repair
  branch. Supply a genuinely relevant allowed reference if available; do not select
  an unrelated cell to enable submission. The no-evidence shortcut above applies
  only when that button is offered.
- **Deadline expires:** the case may enter human review without the customer reply.
  Say it timed out; do not claim the model established missing evidence if it did not.
  A late complaint also does not demonstrate the timely hold flow.
- **Action disabled or run changed:** read the displayed reason, let the app refresh,
  and use only the actions available for the current case. Never narrate a return
  or capture as complete while pending, uncertain, or failed.

## Closing — after both cases

“Groundhog can defend a delivery when the evidence supports it, and hold payment
when the evidence runs out. Our separate improvement loop records uncertainties
and outcomes, proposes better intake questions, and tests them against the baseline
and a memory-only control. Human approval activates a passing change for future
orders. The process can improve while each customer's accepted promise stays fixed.”

## Live delivery cues

- Driver operates Customer view and switches to Run/Finding; narrator follows the
  visible result. Assign a driver and narrator before presenting.
- Open the complaint promptly after delivery: the review window is 60 seconds.
  Keep the driver moving during narration. Finish the dispute interaction within
  its separate 60-second window, including model latency. Save the longer learning
  explanation for after acceptance. Do not present expiry capture as buyer acceptance.
- Keep the complaint exactly scope-only. An additional allegation requires its
  own investigation. Do not accept an Oakland expansion for this main story.
- Keep the accepted geography and citation readable. If the finding differs or
  needs more evidence, narrate that actual state and follow its available action.
- Use the live-payment deployment. A **Simulate** control or **Demo: no funds move**
  label means this is the mock route; the live-payment narration does not apply.
  Show confirmation before saying funds arrived. A wallet signature, submission,
  or explorer link alone is not confirmed settlement.
- For a shorter presentation, enter `SF adults 25–34, gym membership or fitness app use,
  counts by ZIP.` and omit the clarification beat.
- The second order demonstrates escalation; the Oakland order demonstrates capture.
  Explain self-improvement in the speech without claiming this complaint updates
  the running aggregate workflow or demonstrates a measured improvement. The
  compatibility loop can change bounded intake questions and existing validator
  bindings; accepted terms and payment authority remain fixed. Do not claim live
  model inference unless the current run's provenance supports it. Controlled
  source learning is local-only; do not describe it as running on Railway.

## Technical lines for natural waits or Q&A

Use one when the screen is waiting; skip it when the next action is ready.

**While funding confirms:** “Railway hosts our Next.js frontend and FastAPI backend.
Durable jobs and order state live in SQLite on a persistent volume. The browser
displays the workflow; the backend owns its transitions.”

**While capture confirms:** “Before broadcast, we persist the signed transaction,
hash, and nonce. If the response is lost, we reconcile that same transaction.
A network timeout must never become a second charge.”

**If asked what the blockchain guarantees:** “The contract holds and transfers
funds. Our application checks delivery quality, and the dedicated platform operator
applies those payment rules. The operator is a trust boundary.”

## Thirty-second version

“A customer disputes a dataset. Should the broker fix it or get paid? Groundhog
freezes the agreement, verifies the actual files, and investigates against cited
evidence. Oakland wasn't owed; that order can settle after acceptance and payment
checks. Missing identity-level proof sends another order to human review with funds
held. We're on Railway with Base Sepolia test-USDC payments. A separate improvement
loop tests human-approved process changes for future orders.”

## Concise Q&A

**Who is the user, and what validates the need?** A data broker coordinating custom
deliveries, customer objections and collection. This is our commercial hypothesis;
we have not established customer demand or measured savings.

**What did you build?** The agreement-to-delivery workflow, independent artifact
checks, evidence-linked investigation, durable order state and payment eligibility
controls. It uses Python/FastAPI/SQLite and Next.js/React; configured model providers
supply inference, and the live payment path uses Base Commerce Payments.

**What's simulated?** The company roles and source data are synthetic. This live
payment path uses actual Base Sepolia transactions with test USDC, not production
money. Point to this order's confirmed receipts. Whether a particular finding used
a model or deterministic logic must be read from that run's provenance.

**What was the hard technical problem?** Keeping interpretation separate from
financial authority: a finding must refer to current evidence, and collection
still needs verified delivery, resolved disputes and valid payment authorization.

**Why not a chatbot plus a payment button?** The product persists the accepted
terms, verifies actual delivery files and binds financial actions to the order's
current state. Its contribution is connecting those responsibilities in one flow.

**What actually improves?** In the separate broker compatibility workflow, recorded
uncertainties and outcomes inform bounded proposals: required intake fields,
clarification wording, or bindings to existing validators. The application compares
the baseline, memory-only control and candidate in isolated simulated cases, rejects
regressions, and requires human approval plus activation. Existing accepted orders
stay fixed; an activated version can be revoked. This aggregate demo does not show
that activation or establish a measured gain from its Oakland complaint.

**What breaks first at scale?** We have not load-qualified production use. Human
exceptions and source-owner questions are plausible operating bottlenecks, and
production identity and tenant isolation remain outside this demo.

**What would another week buy?** Proposed next work: independently authored dispute
cases and a small broker pilot measuring total review time, unnecessary escalations
and collection delays. These are next steps, not completed results.

**Which track does this address?** The Hyphenate story is a bounded finance task
bundle with evidence-backed operating judgment. The repo separately integrates Base
Commerce Payments; show this live order's confirmed transactions as payment
evidence. Sponsor eligibility remains unverified. Do not claim a Microsoft
integration without showing one.

**Why not simply include Oakland?** That changes the agreed geography. Additional
work requires a separate offer and explicit acceptance/funding; a complaint is
not consent to another purchase.

**Can the system collect without this acceptance click?** Policy also permits
eligible undisputed review expiry, subject to all other gates. This live demo's chosen
Oakland path shows explicit customer acceptance before collection. The second order
has an unresolved concern and remains held unless a human authorizes an eligible return.

**Why isn't the second case a missing ZIP?** Missing required rows are caught before
publication and can trigger the free correction. The customer sees only the checked
delivery. The current UI replaces failed checks with the latest results, so a fast
correction may not be visibly inspectable. This pitch uses an evidence gap instead:
aggregate-file verification cannot establish identity-level facts absent from the data.
