# HostCircle — Tasks


**Owner:** Matthew McCreary, Delivery Lead  
**Week 5 review:** November 19, 2026 · **Week 6 document cross-check:** November 25, 2026  
**Week 7 validation:** December 2, 2026. The P1 rerun reached T11; both Week 6 gaps were tested and closed in §3.  
**Team review:** Matthew confirmed on December 9, 2026 that the team reviewed the current documents. Final dated approval of this Week 8 update has not been recorded.

## 1. Task List

**November 25, 2026 — first-build scope:** All three scenarios are approved as P1 (must-have). Start with T0 for setup, then build them in this order:

1. **S1 / R1 — Create a gathering** (T1–T6). A member creates a gathering for their group and can reopen it from the list.
2. **S2 / R2 — Assign a host** (T7–T8). A member of that gathering’s group is chosen as host.
3. **S3 / R3 — Record and review contributions** (T9–T11). The group can see each item alongside the member bringing it.

S2 comes before S3 in the build. The app should let a member add an item before a host is picked: both features need a saved gathering (T6).

**Week 8:** The team review is complete. Specification §5 resolves Q6 (fixed groups), Q5 (group permissions), and Q3 (what counts as a contribution), so T1, T7 and T9 are no longer blocked on those questions. Their task dependencies still apply. The Week 7 results in §3 are for the temporary build.

Build T0 in the repository root, then work through T1–T11 in order. Mark each task In progress when it starts. Mark it Done after a person performs its check on the final build, the screen and data match the design documents, and a teammate checks it. If a new question blocks a task, record it in the Specification and reference its Q number here.

| ID | Task | Priority | Traces to | Depends on | Done when | Status |
|---|---|---|---|---|---|---|
| T0 | Set up the starter app named in the final Plan. | P1 groundwork | ADR-00 | None | The starter’s sample pages open in the browser. | Not started |
| T1 | Connect the group selector to the agreed source of groups and members. | P1 | R1 | T0 | The group selector shows the groups available to the test member using the setup agreed in Q6. | Not started |
| T2 | Show the gatherings for the selected group. | P1 | R1 | T1 | With fresh sample data, Game Club is empty and Sunday Supper shows Sunday Potluck. Its UTC time is `2026-12-06T01:00:00Z`; the screen shows the viewer’s local time (§3). Switching groups does not mix their records. | Not started |
| T3 | Add the Create Gathering form. | P1 | R1 | T2 | From the selected group, a member can open the form and enter a title and date/time. | Not started |
| T4 | Save a completed gathering to the selected group. | P1 | R1 | T3 | After saving, the title and date/time appear together in that group’s list. | Not started |
| T5 | Catch missing gathering details. | P1 | R1 | T4 | On the Create Gathering form, a complete entry appears in the group list; leaving out the title or date/time identifies the missing field and adds no entry (R1 acceptance test). | Not started |
| T6 | Open a saved gathering from its group’s list. | P1 | R1, R2, R3 | T5 | Opening a gathering calls the simulated single-gathering read in Data & API §4. Check the returned ID, fields and success status against the contract; the title and local time match the list. Back to group returns to the same group. | Not started |
| T7 | Save the member selected as host. | P1 | R2 | T6 | Using the permissions agreed in Q5, assigning a group member makes that person’s name appear as host on the gathering. | Not started |
| T8 | Reject a host who is outside the gathering’s group. | P1 | R2 | T7 | A group member can be saved and shown as host, but trying an outside member through the simulated API is rejected and leaves the displayed host unchanged (R2 acceptance test). | Not started |
| T9 | Record an item and the member bringing it. | P1 | R3 | T6 | A fresh form starts with no member selected, even when only Alex is available. After choosing Alex and entering an item, saving returns both for that gathering. | Not started |
| T10 | Show the contributions for one gathering. | P1 | R3 | T9 | The gathering’s contribution list shows each saved item beside the name of the person bringing it. | Not started |
| T11 | Catch incomplete contributions. | P1 | R3 | T10 | An item with no member, or a member with no item, shows an error beside the missing field and adds nothing. Explicitly choosing Alex and entering the item adds exactly one row (R3; steps in §3). | Not started |

## 2. Cross-Check (Week 5)

**December 2 update:** The November 25 cross-check used Matthew’s local Plan v1.0. The Week 7 rerun used the [current Plan §3](plan.md#3-screens--build-order), based on Kenneth’s revision, along with [Specification §4](specification.md#4-requirements--acceptance-tests) and [Data & API Design §4](data-api-design.md#4-api-endpoints). The P1 order remained S1 → S2 → S3.

| Scenario | Acceptance test | Data & API: what it reads or saves | Plan | Tasks |
|---|---|---|---|---|
| S1 / R1 — Create a gathering | A title and date/time appear in the selected group. Leave out either field: identify it and add nothing. | Group, GroupMember, Gathering. `POST` and `GET /v1/groups/{groupId}/gatherings`; `GET /v1/gatherings/{gatheringId}` for detail. | §3 rows 2–4; ADR-01, ADR-02, ADR-04, ADR-05 | T1–T6 |
| S2 / R2 — Assign a host | Show the selected group member as host. Reject someone outside the group and keep the saved host. | Gathering.host_member_id, Member, GroupMember. `PATCH` and `GET /v1/gatherings/{gatheringId}`. | §3 rows 4 and 5; ADR-01 through ADR-04, ADR-06 | T6–T8 |
| S3 / R3 — Record and review contributions | Show the item next to the person bringing it. Leave out either value: identify it and add nothing. | Contribution, Gathering, Member, GroupMember. `POST` and `GET /v1/gatherings/{gatheringId}/contributions`. | §3 rows 4 and 6; ADR-01 through ADR-04 | T6, T9–T11 |

**Result:** All three requirements trace through to a task. Going back the other way, every numbered Plan row and every task is accounted for. T0 covers shared setup (row 1, ADR-00). T6 opens the gathering that S2 and S3 both use. The cross-check now has all its references. The Week 7 working documents record the P1 rules for Q3, Q5 and Q6; formal document approvals are still pending.

## 3. Gap Log (Weeks 6–7)

**November 25, 2026 — Week 6 team validation.** Jacob (Product Owner), Kenneth Elmore (Architecture Lead), and Matthew McCreary (Delivery Lead) worked through T0–T11. For this session we used the documents from `main` plus Matthew’s local Plan v1.0. We built in `validation/`, one task at a time. Section 1 keeps the task statuses for the final build.

**What we saw**

| Tasks | Result |
|---|---|
| T0–T6 · Create a gathering (S1/R1) | The starter’s detail page opened. Alex could choose Game Club or Sunday Supper. We saved Game Night in Game Club and it stayed after a refresh. An empty title or date/time produced an error beside that field and added no gathering. For Sunday Potluck, the list and detail showed the same time, and **Back to group** returned to Sunday Supper. |
| T7–T8 · Pick a host (S2/R2) | Jo stayed listed as host after a refresh. We didn’t see Sam in Game Club’s picker. Copilot also tried saving Sam on a test copy of Game Night. The save was rejected and Jo stayed host. T7 already handled this rule, so T8 needed a check but no new code. |
| T9–T11 · Record who’s bringing what (S3/R3) | In a separate test, Copilot saved “Two bags of ice” for Jo before a host was picked. On Sunday Potluck, “Paper Plates — Alex” stayed visible after a refresh. The final missing-item and missing-member checks showed “Enter an item to bring.” and “Choose a responsible member.” The saved count stayed at one. |

**Week 6 gaps and Week 7 follow-up**

| Task | Question seen in Week 6 | Source of the gap | Week 6 observation | Week 7 document fix (Dec. 2) | Fixed in re-run? |
|---|---|---|---|---|---|
| T2 | Sunday Potluck had no specified sample time. | Plan §2 (sample time and ADR-05); Data & API §0 (T2 seed) and §4 | The first run used December 5 at 7 p.m. Indianapolis time. | Use Kenneth’s fixed sample time, `2026-12-06T01:00:00Z`, on every reset. | **Yes — Dec. 2.** The same record showed Saturday, Dec. 5 at **7 p.m. CST in Chicago** and **8 p.m. EST in Indianapolis** in the browser tests. |
| T9, T11 | If only Alex is eligible, should the picker start blank? | Specification §4 R3; Plan §3 row 6; Data & API §1 rule 6; Tasks §1 T9/T11 | Some attempts reused earlier form values. A blank-member check required a reset or a forced selection. | Start each fresh form with no member selected. Identify the missing field and save nothing until both the item and responsible member are supplied. | **Yes — Dec. 2.** The fresh picker showed `Select a responsible member`; Alex was available but not selected. Each incomplete submission kept the same two records after refresh; a separate valid submission added exactly one. |

**December 2, 2026 — Week 7 rerun results.** The starter ran in the local `validation/` folder. The results below come from the task-by-task browser reports and Matthew’s test entries. Section 1 is still the backlog for the final build.

| Task | What happened |
|---|---|
| T0–T2 | The starter detail page opened. Alex could select Game Club or Sunday Supper; Book Swap was absent. Game Club started empty. Sunday Potluck appeared only in Sunday Supper. The two time-zone results are in the gap table above. |
| T3–T5 | The form accepted a title and local date/time; Cancel closed it without adding a gathering. A valid save appeared only in Game Club and remained after refresh. Omitting either field produced a message beside that field and kept the initially empty list at zero. |
| T6 | Sunday Potluck opened from its title. Both list and detail showed Saturday, December 5 at 8 p.m. EST. **Back to group** returned to Sunday Supper. |
| T7–T8 | Jo stayed host of Game Night after refresh. Only Alex and Jo appeared in the picker. On an isolated copy, assigning Sam returned “The selected host must belong to this group.” Jo stayed host. T8 needed no code change. |
| T9–T10 | The T9 form confirmed “Napkins was recorded for Alex.” even though Sunday Potluck had no host. Matthew made the two **Napkins — Alex** entries seen at T10. Both appeared when Sunday Potluck reopened; a different test gathering showed `No contributions yet`. |
| T11: member missing | From a fresh form, entering an item without selecting Alex showed “Choose a responsible member.” beside the member field. After refresh, the same two **Napkins — Alex** records remained. |
| T11: item missing | From a fresh form, selecting Alex and leaving the item blank showed “Enter an item to bring.” beside the item field. After refresh, the same two records remained. |
| T11: both supplied | In a separate browser test with its own storage, one submission of `T11 isolated valid item 184908` for Alex added one record. It still appeared exactly once after refresh. |

**Other observations and follow-up**

- **T2–T5:** The data design (§1, Gathering) requires a stable ID but does not prescribe its sample value, so Copilot chose one. It used the browser’s local date/time input for Plan §3 row 3. Starting without a host and treating a spaces-only title as missing already follow Data & API §1. None of those choices changed the product rules.
- **T4:** The local server stopped responding during one manual check. Loading and saving worked again after it was restarted. This interrupted the test; it did not require a change to the requirements.
- **T6 — architecture follow-up:** The detail page used the group’s existing list function to find the selected record. The screen passed, but that test did not verify the separate single-gathering read in Data & API §4 (`GET /v1/gatherings/{gatheringId}`). Kenneth and Matthew should check that operation against Plan §3 row 4 before the final build.
- **T10–T11:** The two identical labels came from Matthew’s two entries, not from either invalid attempt. The separate one-submit test checked for an extra save without changing those records. This did not open a new duplicate-prevention requirement.

## 4. Build Notes (Week 8)

4. Build Notes (Week 8)

**Verified by:** Matthew McCreary, Delivery Lead  
**Date:** December 9, 2026  
**Result:** I checked all 12 tasks (T0–T11) in the local final build of HostCircle. All 12 passed.

| Task | What I checked | Result |
|---|---|---|
| T0 | I opened the starter collection and selected Coffee Corner. Its detail page opened. | Passed |
| T1 | Game Club was selected by default. Alex could choose Game Club or Sunday Supper. Book Swap was not listed. | Passed |
| T2 | Game Club started empty. Switching to Sunday Supper showed Sunday Potluck, and switching back removed it from view. | Passed |
| T3 | I opened Create Gathering, entered a title and time, and canceled. The form reopened blank and nothing was added. | Passed |
| T4 | Saving a gathering added it once to the selected group. It stayed after refresh and did not appear in the other group. | Passed |
| T5 | Leaving out the title showed “Enter a title.” Leaving out the date and time showed “Enter a date and time.” Neither attempt added a gathering. | Passed |
| T6 | I opened Sunday Potluck from Sunday Supper. The list and detail showed the same local time, and Back to group returned me to Sunday Supper. | Passed |
| T7 | I selected Jo as the host of a Game Club gathering. Jo was still shown as host after refresh. | Passed |
| T8 | The Game Club host picker offered Alex and Jo. Sam was not an option. | Passed |
| T9 | On Sunday Potluck, the member field started blank even though Alex was the only choice. A contribution could be saved before a host was assigned. | Passed |
| T10 | After reopening the gathering, the saved item still appeared beside the responsible member’s name. It did not appear in a different gathering. | Passed |
| T11 | Leaving out the member showed “Choose a responsible member.” Leaving out the item showed “Enter an item to bring.” Both messages appeared beside the missing field, and neither attempt added a contribution. | Passed |

**Additional build checks:** Copilot tested Sunday Potluck’s stored time in two time zones. It showed Saturday, December 5 at 7:00 p.m. in Chicago and 8:00 p.m. in Indianapolis. For T6, the detail page used the single-gathering read and returned the expected record. For T8, a direct attempt to assign Sam was rejected and Jo remained host. For T9–T11, one valid submission saved exactly one Napkins — Alex entry; the two incomplete submissions left that count at one.

**What is simulated:** The app uses Alex as the demo member. JSON supplies the sample data, and browser storage saves gatherings, host assignments, and contributions between visits. The prototype does not use a real login or shared database.

**Outside the first build:** Automatic host selection, RSVPs, duplicate-item handling, contribution editing or deletion, invitations, and notifications.

**Remaining sign-off:** My local walkthrough is complete. A separate teammate check for T2–T11, confirmation of the T6 response status against the API design, and the final check on GitHub Pages have not yet been recorded. Add the verified live URL and approval date after those checks.
## SVC Self-Check

- [x] **Simple:** Each task describes one step and an observable result.
- [x] **Valuable:** Every task points to a requirement or to the shared starter decision.
- [ ] **Complete:** The cross-check, Week 6–7 gap results and team review are recorded. Finish the final checks and Build Notes, verify the Pages link and enter dated approval before checking this box.

