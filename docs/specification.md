# HostCircle — Specification

**Version:** 1.0

**Approved on:** Approved **by:** Product Owner Jacob · Architecture Lead Kenneth Elmore · Delivery Lead Matthew McCreary

**Review status:** The Constitution is approved. Version 1.0 is ready for team review. The prototype test is now complete showing in E9-E11

## 0. Constitution

Non-negotiable principles this product must never violate, regardless of feature.

| # | Principle | Why it exists |
|---|---|---|
| **1** | **HostCircle must support fair hosting rotation and must not give one regular group member permanent control over another member's hosting assignments or contributions.** | The purpose of HostCircle is to help groups share hosting responsibilities fairly. Giving one regular member permanent control over another member's participation could work against that purpose. |
| **2** | **HostCircle must not publicly rank, score, or shame members based on how often they host or contribute.** | Tracking is meant to help the group stay organized and fair, not turn gatherings into a competition or create pressure between friends. |
| **3** | **HostCircle must only collect information needed to organize the group, its gatherings, hosting rotation, and contributions.** | The product shall stay focused on organizing gatherings and avoid collecting unnecessary personal information. |

---

## 1. Problem & Evidence

**Problem and success:** Friends and groups who regularly host gatherings usually keep their plans inside group chats, social media event, and even memory. The different hosts we interviewd mentioned duplicate items being brought like snacks and essential items like ice were missed. One interviewee said they relyon mostly memory and chats for plans. These are early findings from only 3 people.
Success: At least 80% of gatherings created should have a host and at least one contribution recorded from a 4 week pilot with a small number of groups.

**Evidence:**

| ID | What we heard or saw | From whom |
|----|----------------------|-----------|
| E1 | Planning begins about 2–3 weeks before an event; the host selects a date and uses a group chat to estimate attendance. | Two friends who host gatherings, combined interview notes. The notes do not separate which person made each point. Jakes Friends interviewed November 11th |
| E2 | Food and drinks are difficult to coordinate, the notes describe duplicate snack items while important things such as ice may be missed. | Same combined interview notes as E1. Jakes Friends interviewed November 11th |
| E3 | Hosting is chosen randomly, while the host keeps a list of people and the items they plan to bring to avoid duplicates or anything missing. | Same combined interview notes as E1. Jakes Friends interviewed November 11th |
| E4 | The host keeps backup supplies and may ask someone else to cover an item when a person cancels. | Same combined interview notes as E1. Jakes Friends interviewed November 11th |
| E5 | She plans through texts and Facebook event posts, but worries that friends who do not check Facebook may miss the invite. | Matthew's wife, interviewed by Matthew on Tuesday November 10th |
| E6 | She finds it hard to track what people are bringing and currently relies on memory and scattered text messages. | Matthew's wife, interviewed by Matthew on Tuesday November 10th |
| E7 | For her own event, she hosted because she started it; for other gatherings, whoever wants to host does. She said it is usually the same person hosting. | Matthew's wife, interviewed by Matthew on Tuesday November 10th |
| E8 | When plans or contributions change, she may change the food choices. | Matthew's wife, interviewed by Matthew by Tuesday November 10th |
| E9 | Created Game Night and made Jo the host with no issues. When adding napkins for Alex, typed the item first and tried to add it before realizing he had to pick a member, then completed it. | Prototype test, Tester 1 (a friend of Jake), Saturday, December 5, 2026. |
| E10 | Finished all three tasks with no issues. Asked whether he would enter his own contributions if he were bringing something. | Prototype test, Tester 2 (a friend of Jake), Saturday, December 5, 2026. |
| E11 | Finished all three tasks with no issues. Asked whether "title" was where the name of the game night goes. | Prototype test, Tester 3 (a friend of Jake), Friday, December 4, 2026. |

**Risk of assumption:** Groups will record who is bringing what in HostCircle instead of staying in their group chat. We'll find out in the prototype test by watching whether people complete "Add Contribution" without help.

**Prototype test:** Three people outside the team tried creating a gathering, assigning a host, and recording a contribution. All three finished without help. One tried to add a contribution before choosing a member, then fixed it on his own after the form flagged it, another asked whether he would enter his own contributions, another asked whether "title" meant the name of the gathering. Spec change: none, because every tester finished every task they were given, and the one error (a missing member) is the case R3 already says the form must catch. This test shows people can complete the steps without help, but does not show they would use HostCircle over traditional chats.

---

## 2. Scope

**In scope:** Creating gatherings, assigning a host to a gathering, and recording contributions, such as an item and its responsible member, for fixed fictional groups.

**Out of scope:** RSVP/headcount tracking (Q2), automatic next host choice, ranking, or scoring (Q1), duplicate item handling and cancellations (Q4), invitations and notifications (Q9), editing or deleting contributions, group and member management, and real login.

---

## 3. User Scenarios

**S1: Create a gathering** — Priority: P1
- Actor: Group member
- Trigger: The group decides to hold a gathering.
- Steps: Select a group > enter a title and date/time > create the gathering.
- Success outcome: The gathering appears in the group's gathering list.
- Failure outcome: A required title or date/time is missing > the gathering is not created and the missing information is identified.

**S2: Assign a host** — Priority: P1
- Actor: Group member
- Trigger: The group has decided who will host a gathering.
- Steps: Open the gathering > select a member of the group as host > save the assignment.
- Success outcome: The selected member is shown as the gathering's host.
- Failure outcome: The selected person is not a member of the group > the assignment is not saved and the issue is identified.

**S3: Record and review contributions** — Priority: P1
- Actor: Group member
- Trigger: A member agrees to bring an item to a gathering.
- Steps: Open the gathering > enter the item and responsible member > save > review the contribution list.
- Success outcome: The item appears with the responsible member in the gatherings contribution list.
- Failure outcome: The item or responsible member is missing > the contribution is not saved and the missing information is identified.

---

## 4. Requirements & Acceptance Tests

R1–R3 are all P1. Together they are the smallest complete journey, create a gathering, name its host, and list who is bringing what.

| ID | Requirement | Priority | Acceptance test (do → expect) | Evidence |
|----|-------------|----------|-------------------------------|----------|
| R1 | When a group member creates a gathering with a title and a date/time in their local time, the system shall save it to the selected group and show it in that group's gathering list at each viewer's local time. | P1 | Create a gathering with a title and date/time > it shows in the selected group's list with those details. Submit without a title or date/time > it is not created and the missing information is identified. Open Sunday Potluck (stored 2026-12-06T01:00:00Z) > a viewer in Chicago sees Saturday, Dec 5 at 7 p.m.; a viewer in Indianapolis sees 8 p.m. | E1, E5, ASSUMPTION (time zones, ADR-05) |
| R2 | When a group member assigns a host to a gathering, the system shall associate the selected group member with the gathering as its host. | P1 | Assign a member of the gathering's group as host > that member is shown as host. Attempt to assign a person outside the group > the assignment is rejected. | E3, E7 |
| R3 | When a group member records a contribution for a gathering, the system shall save the item description and responsible member and make them available in the gathering's contribution list. | P1 | Record an item and member > both appear together in the gathering's contribution list. Omit either value > the contribution is not saved and the missing information is identified. Open a fresh contribution form > Responsible member shows no selection, even if only Alex is eligible. | E2, E3, E4, E6 |

---

## 5. Open Questions

| ID | Question | Raised by | Owner | Status |
|----|----------|-----------|-------|--------|
| Q1 | Does HostCircle calculate or recommend whose turn is next? | Product Owner, after interviews | Product Owner | Resolved: P1 records each gathering's host and shows it when the gathering is reopened, no automatic next host, ranking, or score. |
| Q2 | Is RSVP/headcount tracking in the first version? | Product Owner, after interviews | Product Owner | Resolved: not in P1, reconsider after evaluation. |
| Q3 | What counts as a contribution, and is quantity needed? | Product Owner, after interview | Product Owner | Resolved: one item description plus one responsible group member, quantity goes in the description ex. "Two bags of ice". |
| Q4 | Should duplicate items be prevented, and what happens when a contributor cancels? | Product Owner, after interview | Product Owner | Resolved: deferred, not in P1, the group sorts it out. |
| Q5 | Who may assign a host or record a contribution for another member? | Product Owner/Architecture Lead | Product Owner | Resolved: any member of the gathering's group may record the host and an item another group member agreed to bring, the host and responsible member must belong to that group, editing and deleting are not in P1. |
| Q6 | Fixed sample groups or user-managed groups? | Architecture Lead | Architecture Lead | Resolved: fixed fictional groups; Alex (Game Club, Sunday Supper), Jo (Game Club), Sam (Book Swap only). |
| Q7 | Is a four week pilot doable, and how is fairness feedback collected? | Product Owner | Product Owner | Resolved: deferred, the pilot is a post-course evaluation. |
| Q8 | Is the 80% measure appropriate? | Product Owner | Product Owner | Resolved: deferred, stays as the proposed evaluation target. |
| Q9 | Should HostCircle show details to members who miss social media invites? | Product Owner, after Matthew's interview | Product Owner | Resolved: deferred, invitations and notifications are not in P1. |
| Q10 | Should the contribution member picker start blank or select the only eligible member? | Architecture Lead (Plan 5) | Product Owner | Resolved: starts blank, the form identifies a missing member and saves nothing. |

---

## 6. Constraints & Assumptions

- The class build is a simulation: fixed fictional groups, one demo member (Alex), and data saved in one browser only.
- The four-week pilot and 80% measure are proposals for a later evaluation, not part of the class build.
- E1–E4 combine notes from two friends and do not identify which person made each point. E5–E8 summarize a separate interview Matthew conducted with his wife on Tuesday, November 10th. 

---

## 7. Review & Approval

Approval is recorded in the header once the Product Owner, Architecture Lead, and Delivery Lead have each replied approved. Earlier review: Jake (Product Owner) reviewed the draft requirements and priorities on 2026-11-22.

---

## SVC Self-Check

- [X] **Simple** — each requirement is one sentence in one EARS pattern (When..., the system shall...).
- [X] **Valuable** — the Constitution has 3 principles, the Evidence table has rows from people outside the team plus the prototype test, each P1 requirement cites evidence or says ASSUMPTION, and the riskiest assumption is named.
- [ ] **Complete** — S1–S3 each have an actor, trigger, steps, and both outcomes; every requirement has an ID, priority, and acceptance test; no open question blocks a P1 requirement. Still needed: team approval, and Jim's OK to keep all three scenarios as P1.
