# Compass — an Arca-inspired product concept

Independent product exploration for Suchi Patel's Product Manager application, December 2026. Not affiliated with Arca Wealth. This is a fictional interactive prototype, not financial advice or a working financial service.

## Quick walkthrough (2 minutes)

1. Open `index.html`. Start at **Workspace**: Sarah Mitchell's fictional 401(k) transition is waiting for advisor review.
2. Open **Approvals**. Read the sample evidence and add a rationale. Approve a client discussion (or return for more evidence).
3. Return to **Workspace**, request client confirmation, open **Client view**, and record simulated consent.
4. Return to **Workspace**, submit a simulated request, and simulate provider acknowledgement and receipt.
5. Confirm reconciliation. Open **Audit trail** to see the event history and filter by actor/event category.
6. Reset and use **Event simulator** to inject a document mismatch or overdue provider response. Confirm that advancement is blocked until a human documents verification in **Exceptions**.
7. Open **Product case study** for the problem, research, assumptions, MVP, measurement and validation plan.

## Why this concept

Arca publicly describes agents that coordinate financial work across days or weeks and involve humans when needed. Its founder has emphasized that clients interact with a human advisor, not AI directly. Compass explores workflow visibility and governance around one example, not a chatbot or an attempt to recreate Arca's internal product.

Sources (accessed December 18, 2026):
- [Arca public mission and agent architecture](https://arcawealth.ai/)
- [Founder interview: InvestmentNews, June 26, 2026](https://www.investmentnews.com/goria/technology/ai-centric-ria-arca-launches-with-anthropic-backing-and-64m-in-funding/267181)

## Deployment — GitHub Pages

1. Create a **public** repository named `arca-compass` on GitHub (suggested account: suchipatel13).
2. Upload the contents of this project folder at the repository root, including `index.html`, `README.md`, and `CASE_STUDY.md`.
3. In Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Once deployment completes, open the actual Pages URL shown in Settings. On the suggested account it would normally be `https://suchipatel13.github.io/arca-compass/`. Verify it before sending.

No install, build, API keys, network access or server required to run. All UI and app logic are self-contained in index.html. Browser localStorage preserves fictional state on reload; Reset demo restores the initial scenario. Do not enter any actual financial or personal data. In private browsing or file URLs with restricted storage, persistence can be unavailable.

## Scope and implementation notes

- Six-stage deterministic state machine with event gates and human approvals.
- A single fictional case makes the workflow comprehensible and the demo reproducible.
- Real AI, financial recommendations, real provider integrations, communication delivery, authentication, actual consent and actual transfers are intentionally absent.
- The audit log is local and editable by browser tools; it is not production-grade evidence retention.
- A single exception can be open at a time. Production requires concurrent exception handling, independent verification, access control, policy review, idempotent authenticated events and durable records.
- Decisions entered into the demo are local only and should be fictional.
- Illustrative targets in the case study are proposed measures, not validated performance.

**Prepared for Arca’s Product Manager opportunity by Suchi Patel.** [Portfolio](https://suchipatel13.github.io/product-portfolio/)

## Run the smoke test

With Node.js installed, run `node test-workflow.cjs`. This verifies state transitions, guards, rendering output and persistence writes using a lightweight simulated DOM. It is not a complete browser end-to-end or visual accessibility test.
