# HostCircle — Plan

> **When:** Week 3 (Sections 1–2), Week 4 (Sections 3–4) · **Owner:** Kenneth Elmore, Architecture Lead / Plan owner
>
> **Version:** 1.1 (Revision 2) · November 27, 2026
>
> **Approved on:** Pending team review

**Plan owner:** Kenneth Elmore, Architecture Lead  
**Reviewers:** Jacob, Product Owner; Matthew McCreary, Delivery Lead  
**Team approval:** Pending. No approval date has been recorded.

The Specification says *what* to build. This Plan says *how*, in what order, how the parts connect, and what might go wrong. This revision incorporates the approved P1 decisions for Q1, Q2, Q3, Q5, and Q6; Data & API Design Revision 2; the Collection Template conventions; and the Week 6 validation results recorded in Tasks.

---

## 1. Approach

HostCircle gives a group one place to see when it is getting together, who agreed to host, and who is bringing each item. All three scenarios are P1 must-haves. The build order is **S1 / R1 — create a gathering**, **S2 / R2 — assign its host**, then **S3 / R3 — record what people are bringing**. The class version uses fixed fictional groups and saves changes in one browser so the team can test the complete flow without accounts or a live database.

For P1, fair hosting rotation is supported by recording the assigned host on each gathering and showing that host when the gathering is reopened. The group remains responsible for agreeing on future hosts. HostCircle does not automatically choose, rank, score, or recommend the next host in P1.

---

## 2. Key Decisions (ADRs)

An Architecture Decision Record documents a technical choice, the alternatives considered, and the reason for the choice. If a decision changes later, do not delete the original ADR. Add a new ADR and mark the previous one as replaced.

| ADR | Decision | Req IDs | Alternative considered | Why this one |
|---|---|---|---|---|
| ADR-00 | Use the course @@`collection-template`@@ with Vue 3, Vue Router 4, and Bootstrap 5. For the class build, use JSON files, @@`data.js`@@, and @@`localStorage`@@ instead of a live backend. HostCircle will use its own @@`APP_ID`@@ so its saved data stays separate from other apps. The design will use PostgreSQL through Supabase for a future real backend, and the class version will run on GitHub Pages. | R1, R2, R3 | Connect the class version directly to Supabase now. | This follows the course starter and gives us what we need to build and test R1–R3 without setting up a live database. It also keeps the data design ready for Supabase later. The tradeoff is that changes are only saved in the browser and are not shared between users or devices. |
| ADR-01 | Use Alex as the fictional current member for the class build. Alex belongs to Game Club and Sunday Supper, Jo belongs to Game Club, and Sam belongs only to Book Swap. The app will use the fixed @@`GroupMember`@@ data instead of adding login, group creation, or membership management for P1. | R1, R2, R3 | Add the course simulated login and let users create or manage groups and memberships. | R1–R3 start with someone who is already a member of a group, so we do not need login or group setup to test them. The fixed members also let us test that someone outside the group, like Sam in Game Club, cannot be assigned as host or responsible for a contribution. The tradeoff is that the class build does not let users switch accounts or change group membership. |
| ADR-02 | Use one JSON file for each HostCircle entity and keep all reads and changes in @@`data.js`@@. Changes will be saved in @@`localStorage`@@ so they remain after a refresh. The starter's sample Item functions will be replaced with the HostCircle functions defined in the Data & API Design. | R1, R2, R3 | Let each page manage its own data or connect the class build directly to Supabase. | Keeping the data in one place helps make sure the gathering, host, and contribution information stays consistent between screens. It also lets us test R1–R3 without setting up the real database yet. The tradeoff is that saved changes only stay in that browser. |
| ADR-03 | Show the host and contributions on the same gathering detail page. | R2, R3 | Use separate pages for the host and contributions. | Keeping them on the same page lets the group see who is hosting and what everyone is bringing without having to open different pages. Both features belong to the same gathering, so keeping them together also makes the P1 flow easier to follow. |
| ADR-04 | Check group membership in @@`data.js`@@ before someone can view or change a gathering. Also make sure the selected host or person responsible for a contribution belongs to that gathering's group. | R1, R2, R3 | Only show valid members in the screen choices and rely on the user to select from those options. | Checking membership in @@`data.js`@@ makes sure the same rules are followed even if someone tries to send a different member directly to the save function. This is why Sam can be rejected as a Game Club host even if his name never appears in the picker. The tradeoff is that the same membership checks have to be used for several data functions. |
| ADR-05 | Let the member enter the gathering date and time in their local time. Convert it to an ISO-8601 UTC value for storage and responses, then convert it to the viewer's local time when it is displayed. HostCircle does not use one fixed application time zone in P1. | R1 | Store and display one fixed application time zone, or display UTC everywhere. | Members can enter and view gathering times in their own local time while the stored value stays consistent. The tradeoff is that P1 uses the browser's local time zone and does not include a separate event-time-zone selector. |
| ADR-06 | Allow the group to assign or replace a host with another eligible group member. Removing a host after one has been assigned is not included in P1. | R2 | Allow the host to be removed and changed back to “No host assigned.” | R2 requires assigning a host but does not require removing one. Keeping host removal out of P1 avoids adding behavior that was not part of the requirement or validation tests. The tradeoff is that once a host is assigned, P1 can replace that person but cannot return the gathering to having no host. |
| ADR-07 | Keep the first build focused on creating gatherings, assigning hosts, and recording contributions. Do not add RSVP/headcount tracking, automatic host recommendations, duplicate-item handling, contribution editing or deletion, invitations, notifications, or other communication features unless they are added to the Specification first. | R1, R2, R3 | Add some of these features during the build when they seem useful. | R1–R3 already define what the P1 build needs to do. Adding other features during the build could create differences between the Specification, Plan, Data & API Design, and Tasks. The tradeoff is that some useful features will have to wait for a later version. |
### Approved P1 product rules

| Decision | Rule for P1 |
|---|---|
| Q1 — Fair hosting rotation | Record the host assigned to each gathering and display that host when the gathering is reopened. The group uses this information when agreeing on future hosts. P1 does not automatically select, recommend, rank, or score a next host. |
| Q2 — RSVP/headcount | RSVP and headcount tracking are not required for P1. They may be reconsidered after evaluation if users show that attendance tracking is necessary. |
| Q3 — Contribution | Save one item description and one responsible group member. Quantity may be included in the description, such as `Two bags of ice`; no separate quantity or category is required. |
| Q5 — Permissions | A member of the gathering's group may record the host agreed on by the group and may record an item another member of that group agreed to bring. The selected host and responsible member must belong to the gathering's group. Contribution editing/deletion and permanent control over another member are outside P1. |
| Q6 — Prototype membership | Use fixed fictional groups and members. Alex is the demo member and belongs to Game Club and Sunday Supper. Jo belongs to Game Club. Sam belongs only to Book Swap. Membership choices come from @@`GroupMember`@@; no group-management endpoint is required. |

### Data contract

Follow **Data & API Design Revision 2**. The five P1 entities are:

- `Group`
- `Member`
- @@`GroupMember`@@
- `Gathering`
- `Contribution`

Use one JSON seed file per entity:

```text
data/groups.json
data/members.json
data/group-members.json
data/gatherings.json
data/contributions.json
```

Each documented endpoint has one matching function in @@`data.js`@@. Stored fields use the documented snake_case names; response properties use the documented camelCase names. For example, stored `host_member_id` is returned as `hostMemberId`. A contribution's `memberDisplayName` is derived from the related Member record and is not stored on Contribution.

### Simulated API and errors

The P1 simulation uses `400`, `403`, and `404` behavior:

- `400`: missing, blank, malformed, too long, or invalid input.
- `403`: the demo member lacks group access, or the selected host/contributor is outside the gathering's group.
- `404`: the requested group or gathering does not exist; the template data layer may represent this by returning `null`.

The P1 prototype has no real authentication, so it does not produce a true `401`. A future authenticated Supabase implementation should add `401` for missing or invalid authentication and keep `403` for authenticated users who lack permission.

---

## 3. Screens & Build Order

The row numbers below are the references used by Tasks. Rows sharing a route are parts of the same page. Build one P1 scenario end to end before continuing to the next.

| # | Screen or part | Route | What the member sees or does | Req IDs | Priority | Tasks |
|---|---|---|---|---|---|---|
| 1 | Starter and shared data setup | No separate screen | Copy the Collection Template to the repository root, preserving @@`.nojekyll`@@. Update the page title to HostCircle, set @@`APP_ID`@@ to `hostcircle`, confirm the starter sample pages load, then add HostCircle entity data and @@`data.js`@@ functions as each scenario requires. Keep the application out of `docs/`. | R1, R2, R3 | P1 setup | T0 |
| 2 | Select a group and see its gatherings | `#/groups`; `#/` opens here | Start as Alex in Game Club. Show only Alex's groups. Switching groups shows that group's gathering titles and local date/times. If the selected group has none, show `No gatherings yet.` | R1 | P1 | T1–T2 |
| 3 | Create Gathering form | `#/groups`, within the selected group | Select **Create Gathering**, enter a title and local date/time, then save. Show confirmation and the new entry in that group's list. If either field is blank, identify it beside the field and save nothing. | R1 | P1 | T3–T5 |
| 4 | Gathering detail | `#/gatherings/:id` | Select a gathering title. Show the same title and local date/time as the group list. **Back to group** returns to the gathering's group. Rows 5 and 6 use the gathering opened here. | R1, R2, R3 | P1 | T6 |
| 5 | Host | Gathering detail | Show `No host assigned` until an eligible group member is selected. Save and display the host. Reopening the gathering shows the saved host. If an outside member is sent directly to @@`data.js`@@, reject the value and keep the previous host. P1 may replace a host with another eligible member but does not define host removal. | R2 | P1 | T7–T8 |
| 6 | Contributions | Gathering detail | Enter an item description, choose its responsible group member, and select **Add Contribution**. Show each item beside the member's display name. Identify a missing description or member and add nothing until both are supplied. A contribution may be added before a host is selected. | R3 | P1 | T9–T11 |

### Why this order

Saving one gathering and opening it again creates the record that the host and contribution scenarios both need. Host assignment is built before contributions, but the features do not depend on each other. Both depend only on a saved gathering.

### Collection Template implementation rules

1. Copy all scaffold files from `template-files/` into the repository root and preserve @@`.nojekyll`@@.
2. Pin and retain the template's Vue 3, Vue Router 4, and Bootstrap 5 CDN versions unless the team approves a separate ADR.
3. Set the `<title>` in `index.html` to `HostCircle`.
4. Set @@`APP_ID`@@ in @@`data.js`@@ to `hostcircle`.
5. Keep all data access in @@`data.js`@@; components must not fetch JSON files directly.
6. Use one JSON file per entity and keep the Data & API field names unchanged.
7. Place HostCircle colors and component styling in `style.css` using CSS variables and rules for navigation, buttons, cards, and form controls.
8. Rename the template's item routes/components to HostCircle group and gathering routes/components as they are implemented.
9. Use @@`resetData()`@@ during validation when a clean seed-data state is required.
10. Preview through a static server rather than opening `index.html` directly.

---

## 4. Scenario Checks

These are expected results for the task list and final build. T0 and ADR-00 apply to all three scenarios.

| Scenario | Plan and task references | Data & API operations | How to check it |
|---|---|---|---|
| S1 / R1 — Create a gathering | Rows 2–4; ADR-01, ADR-02, ADR-04, ADR-05; T1–T6 | `POST` and `GET /v1/groups/{groupId}/gatherings`; `GET /v1/gatherings/{gatheringId}` | Create `Game Night` in Game Club. Its title and local time appear in Game Club, survive a refresh, and match the detail page. Sunday Supper remains unchanged. Try once without a title and once without a date/time; each attempt identifies the missing field and adds no gathering. |
| S2 / R2 — Assign a host | Rows 4–5; ADR-01 through ADR-04 and ADR-06; T6–T8 | `PATCH /v1/gatherings/{gatheringId}`; read back with `GET` on the same path | Assign Jo to Game Night. Jo's name appears as host and remains after refresh. Try Sam through the simulated data function; the assignment is rejected and Jo stays listed. Host removal is not tested because it is outside P1. |
| S3 / R3 — Record contributions | Rows 4 and 6; ADR-01 through ADR-04; T6, T9–T11 | `POST` and `GET /v1/gatherings/{gatheringId}/contributions` | Open a gathering with no host. Save `Two bags of ice` for an eligible member; the description and name appear together and survive refresh. Try without the description, then without the member. Each attempt identifies the missing value and leaves the saved list unchanged. |

---

## 5. Risks & Assumptions

| Risk or assumption | Likelihood | Impact | What the team will do about it |
|---|---|---|---|
| Q4 and Q9 remain open product questions, and a later decision could add duplicate handling, cancellation, invitations, notifications, or external communication. | Medium | High | Do not model or build those features without an approved Specification requirement. If scope changes, update the Specification, Data & API Design, Plan, and affected Tasks before changing the app. |
| A group may later need item quantities, categories, contribution editing/deletion, or membership management. | Medium | High | Use the approved Q3, Q5, and Q6 rules for P1. Treat quantity as part of the description. Defer editing/deletion and group management until approved requirements exist. |
| A UTC date/time can fall on a different local date depending on the viewer's time zone. | Medium | High | Enter a gathering in the browser's local time, store the converted UTC value, and verify that the list and detail convert that same value back to the viewer's local time. Test at least one value near midnight UTC so a date change is covered. |
| The Sunday Potluck seed gathering still needs one fixed UTC sample value so every reset starts with the same test data. | Medium | Medium | Matthew and Kenneth must agree on the seed UTC value and use it consistently in the Plan/test data. The interface will display that stored value in each viewer's local time zone. |
| When only one member is eligible for a contribution, the form's initial picker behavior is not yet defined. | Medium | Medium | Product Owner confirms whether the control starts blank or selects the only eligible member. Regardless of UI default, @@`data.js`@@ must reject a missing @@`memberId`@@. Repeat T11 manually after the decision. |
| Someone may expect a second browser to show the same changes or mistake a demo member for a real account. | High | Medium | Use fictional names, label Alex as the demo member, and use one browser for the walkthrough. Shared data and real access control require a separate backend. |
| Displaying the host only when a gathering is opened may not give users enough support for fair rotation. | Medium | Medium | Keep the approved P1 behavior and ask about fair-hosting support during evaluation. Do not introduce rankings, scores, or an automatic next-host recommendation without a new requirement. |
| The Style Guide names Dashboard and Profile, but R1–R3 do not require either page. | Medium | Medium | Use the Style Guide for labels, buttons, confirmations, errors, focus styles, and visual design. Use Groups and gathering detail for P1 navigation; update the Style Guide separately if its navigation labels remain inconsistent. |
| The template or CDN resources may not load when `index.html` is opened directly. | Medium | Medium | Preview through a local static server, such as `python3 -m http.server 8000 --bind 127.0.0.1`, and keep the pinned CDN versions from the scaffold. |

---

## 6. Build and Validation Setup

From the local team repository:

- Keep planning documents in `docs/`.
- Keep the temporary Week 6 validation app in `validation/` and out of GitHub.
- Place the final publishable application at the repository root, consistent with ADR-00 and the Collection Template instructions.
- Start a live build session with T0 only, then continue one P1 task at a time.
- Record guesses, disagreements, failed tests, and source-document conflicts in Tasks §3 before changing scope.

Example validation server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory validation
```

Open `http://127.0.0.1:8000/` in the browser.

### T0 completion check

T0 is complete when:

- the original starter list and detail pages open through a static server;
- @@`.nojekyll`@@ is present;
- `index.html` uses the title `HostCircle`;
- @@`data.js`@@ uses ``APP_ID` = 'hostcircle'`;
- the application is outside `docs/`; and
- no HostCircle feature work beyond the shared starter setup has been counted as complete.

---

## 7. Change Control

- Keep this file at `docs/plan.md` when the team adopts it as the working Plan.
- Preserve approved versions. When the document is essentially complete but awaiting approval, create a newly named revision file rather than overwriting the earlier version.
- If an ADR changes, add a new ADR and mark the old ADR `Replaced by ADR-0X`.
- After a change to an approved version, bump the version, identify affected requirements/tasks/tests, and record the review date after the team agrees.
- Do not silently use a Plan decision to close an open Specification question. Product decisions belong in the Specification first.

---

## SVC Self-Check

- [x] **Simple:** The approach describes the complete P1 flow in plain language, and each ADR states one decision and its trade-off.
- [x] **Valuable:** Every ADR, screen, data operation, and scenario check traces to R1, R2, R3, or shared P1 setup.
- [x] **Complete except for team approval and two recorded Week 7 clarifications:** The stack, starter skill, database target, data conventions, screen order, scenario checks, and risks are documented. The remaining non-approval items are the Sunday Potluck seed date/time and the single-eligible-member picker default. Formal team approval is also pending.

