# HostCircle — Weekly Status

> **When:** end of every week · **Owner:** Delivery Lead (everyone contributes) · **Done when:** this week's entry is added at the top and synced before the weekly deadline.
>
> **Filled-in Example:** `docs/examples/weekly-status-example.md`

This is the one file your instructor checks each week. Keep each entry short: someone should be able to read it in a minute.
---

## Week 8 — December 9, 2026

- **Done:** I checked all 12 tasks (T0–T11) in the local HostCircle build, and all 12 passed. Game Night stayed in Game Club after a refresh and did not appear in Sunday Supper. Jo stayed assigned as host. On Sunday Potluck, a saved contribution showed the item and the person bringing it. Leaving either field blank showed a message beside that field and did not add another entry. — Matthew McCreary, Delivery Lead
- **Next:** I’ll have a teammate check T2–T11. We’ll then test all three scenarios on GitHub Pages: create a gathering, assign a host, and record a contribution. I’ll add the live link, reviewer’s name, and results to `docs/tasks.md`.
- **Blockers:** Nothing blocked the local build. The published-site check and final team sign-off are still pending.
- **Open questions:** No new feature questions came up. The gathering detail page now reads the correct individual record. Kenneth and I still need to confirm that the simulated API returns the success code listed in the Data & API Design.
- **AI use:** Copilot helped test a case I couldn’t try through the host picker: assigning Sam to Game Club. The app rejected the change and kept Jo as host.
- **Change request:** None.
- **Instructor response:** *(For the instructor.)*
---

## Week 7 — December 2, 2026

- **Done:** The P1 rerun reached T11. Sunday Potluck showed Dec. 5 at 7 p.m. in Chicago and 8 p.m. in Indianapolis. The member field started blank with Alex as the only choice. I entered Napkins for Alex twice. Both entries stayed after each missing-field test; a separate valid submission saved once. Both Week 6 gaps are closed in [Tasks §3](tasks.md#3-gap-log-weeks-67).
- **Next:** Jacob will update the Specification’s review note. Kenneth and I will check the detail lookup below. The team still needs to date its approvals and sync the documents.
- **Blockers:** The local server stopped responding during T4. Restarting it let us finish.
- **Open questions:** The detail page found its record in the group list. We still need to verify the separate lookup in Data & API §4 before Week 8.
- **AI use:** Copilot tested one task at a time; T8 showed the existing host check already worked.
- **Change request:** None.
- **Instructor response:** *jLyst: Approved*

---
## Week 6 — November 25, 2026

- **Done:** We ran T0–T11 together using the documents from `main` and Matthew’s local Plan. Game Night stayed in Game Club after a refresh. Trying to assign Sam, who wasn’t in Game Club, left Jo as host. On Sunday Potluck, we could see who was bringing paper plates. Both missing-field checks left Alex’s entry in place.
- **Next:** Jacob will review the group and member rules in the Specification. Kenneth will check the sample data and permissions against the Data & API Design. Matthew will update the test steps and coordinate a fresh run of the affected tasks.
- **Blockers:** Nothing stopped us from finishing the validation. The Plan and task list still need formal team review.
- **Open questions:** If Alex is the only member available, should the form select Alex automatically? What date and time should we use for the sample Sunday Potluck each time we start over?
- **AI use:** We gave Copilot one task at a time. On T11, its browser test reused old form values. It removed the extra test entries and repeated the checks.
- **Change request:** None.
- **Instructor response:** *jLyst: Approved*

---
## Week 5 — November 19, 2026

- **Done:**
  - Jacob (Product Owner) — Added the third host interview on `Review` and recommended creating a gathering (R1) first.
  - Kenneth (Architecture Lead) — Confirmed there’s no newer Plan and agreed to finish the existing one.
  - Matthew (Delivery Lead) — Drafted the task list and matched all three proposed requirements to their acceptance tests and API endpoints.

- **Next:** Jacob — confirm whether picking a host (R2) and tracking who brings what (R3) are must-haves for the first build. Kenneth — add the screens and build order to the Plan on `Review`. Matthew — match the tasks to those screens and bring the list back for approval.

- **Blockers:** The Plan has no screen entries yet, so the cross-check is still open.

- **Open questions:** Do we use sample groups (Q6)? What counts as a contribution (Q3)? Who can assign hosts or enter items for others (Q5)?

- **Change request:** None requested in this update.

- **Instructor response:** *jLyst: Approved*

---
## Week 4 — November 12, 2026

- **Done:**
  - Jacob (Product Owner) — Completed two interviews about hosting gatherings and used the feedback to update the Business Case and Specification. Added Kenneth's Data & API Design draft to the repository. These updates are in the `Review` branch.
  - Kenneth (Architecture Lead) — Prepared the Data & API Design draft, including entities, relationships, normalization, and proposed API endpoints.
  - Matthew (Delivery Lead) — Prepared this status update outlining completed work and remaining review items. The Style Guide draft and previous weekly updates are on `main`.

- **Next:**
  - Jacob — Gather the remaining user feedback, complete and record prototype testing, and resolve the Specification's priorities and open questions.
  - Kenneth — Complete the Plan, including ADR-00, screens, build order, and risks. Update the API design to match the team's decisions.
  - Matthew — Check the Style Guide against the updated Specification, share review findings, and maintain Weekly Status.
  - Team — Review and approve the documents when ready, then bring the reviewed updates into `main` while preserving the Style Guide and weekly history.

- **Blockers:** The Plan is still an unfilled template. The Specification and API design remain drafts, with decisions needed before final approval. The latest work is split between `Review` and `main`.

- **Open questions:**
  - Q1 — Does fair rotation require recommending the next host, or is host history enough?
  - Q3–Q4 — What contribution details are needed, and how should duplicates or cancellations be handled?
  - Q5 — Who can assign hosts or record and edit another member's contributions?
  - Q6 — Will the prototype use sample groups and members, or support creating and managing them?

- **Change request:** None at this time.

- **Instructor response:** *jLyst: Approved*

---
## Week 3 — November 5, 2026

- **Done:**
  - Matthew (Delivery Lead) — Checked in with the team about the Specification and prototype and prepared this Weekly Status update.
  - Team — Discussed remaining work and availability. Completion of the Specification and prototype has not yet been confirmed.

- **Next:**
  - Jacob (Product Owner) — Continue updating the Specification and coordinate the remaining prototype work and feedback.
  - Kenneth (Architecture Lead) — Review the Specification for feasibility and work on the required Plan and Data & API Design sections.
  - Matthew (Delivery Lead) — Maintain the Weekly Status and update the Style Guide if needed after team review.
  - Team — Confirm what is completed, identify remaining tasks, and agree on a realistic timeline for catching up.

- **Blockers:** Multiple team members have needed time for personal and family matters. This has reduced availability and delayed communication, document updates, and team review. We are staying in contact and working through the remaining tasks as availability allows.

- **Open questions:**
  - What Specification and prototype updates are ready for review?
  - What work is still needed to meet this week's requirements?
  - What timeline is realistic for completing the remaining work?
    
- **Change request:** No formal change request at this time. If we need a deadline adjustment, we will contact the instructor to discuss it.

- **Instructor response:** *jLyst: Approved*

---
## Week 2 — October 29, 2026

- **Done:**
  - Matthew (Delivery Lead) — Created an initial draft of the HostCircle Style Guide following the course template and requirements.
  - Team — Continued working on the Week 2 documentation, including the Specification and Style Guide.
  - Both documents are still in the draft/review stage, and final team approval has not yet been recorded.

- **Next:**
  - Jacob (Product Owner) — Continue refining the Specification, including requirements, scenarios, and acceptance tests.
  - Kenneth (Architecture Lead) — Review the Specification for feasibility and provide feedback on the proposed design.
  - Matthew (Delivery Lead) — Make any needed adjustments to the Style Guide based on team feedback and continue maintaining Weekly Status.
  - Team — Review both documents, discuss any suggested changes, and work toward final approval. Begin preparing for Week 3 requirements.

- **Blockers:** No specific technical blockers have been identified at this time. Both documents are still awaiting team review and approval.

- **Open questions:** No specific questions have been confirmed for this update. Any questions identified during document review can be recorded in the Specification.

- **Change request:** None at this time.

- **Instructor response:** *jLyst: Approved*

---

## Week 1 — October 22, 2026

- **Done:**
  - Jacob (Product Owner) — Created the GitHub repository, arranged team access, and set up a Review branch for suggestions.
  - Kenneth (Architecture Lead) — Helped draft the initial Business Case and Specification/Constitution for team review.
  - Matthew (Delivery Lead) — Contributed project ideas, helped the group agree on HostCircle, and confirmed team roles.
  - Team — Selected HostCircle to help friend groups organize gatherings, rotate hosting, and coordinate contributions.
- **Next:**
  - Jacob — Review and revise the Business Case and Specification with team feedback.
  - Kenneth — Review requirements for feasibility and help clarify the planned features.
  - Matthew — Maintain Weekly Status and begin the Style Guide for Week 2.
  - Team — Review the Week 1 drafts and agree on HostCircle's core features.
- **Blockers:** Initial confusion about team membership and project choice caused delays. These have since been resolved.
- **Open questions:** None recorded by ID yet.
- **Change request:** None.
- **Instructor response:** Approved, 10/29/26

---

*(Add each new week above the previous one.)*
