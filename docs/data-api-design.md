# HostCircle — Data & API Design

> **When:** Week 3 (Sections 0–2), Week 4 (Sections 3–4) · **Owner:** Kenneth Elmore, Architecture Lead / Data & API owner
>
> **Version:** 0.3 (Revision 2) · November 28, 2026
>
> **Approved on:** Pending team review

This revision aligns the Data & API Design with Specification decisions Q1, Q2, Q3, Q5, and Q6 and with Plan Revision 2 ADR-00 through ADR-07. It defines the P1 technical contract for the simulated course build. Final team approval remains pending.

## 0. Database & Storage

**Database target:** PostgreSQL via Supabase, as established in Plan ADR-00.

**P1 course build:** Simulated backend using one seed JSON file per entity in `data/`, data access functions in `data.js`, and `localStorage` for browser persistence after first use. The simulation must follow the entities, stored field names, endpoint behavior, validation rules, and response shapes below.

**Hosting:** GitHub Pages from the repository root, as established in Plan ADR-00.

**We store:** Groups, group membership, gatherings, assigned hosts, and contributions with their responsible members.

**We do NOT store:** Passwords, payment information, contact lists, private messages, RSVP/headcount data, invitations, member rankings, contribution scores, automatic next-host recommendations, or unrelated profile data.

**Sensitive fields:** `Member.display_name` is personal data. The public prototype uses fictional names. A future real implementation must authenticate users and restrict each group's records to authorized group members.

**P1 data source:** The prototype uses fixed fictional groups and members. Alex is the demo member and belongs to Game Club and Sunday Supper. Jo belongs to Game Club. Sam belongs only to Book Swap. Membership choices come from `GroupMember`; P1 has no group-creation, member-creation, membership-management, or login endpoints.

**Fair hosting support:** P1 records the assigned host on each Gathering and displays that host when the Gathering is opened. The group remains responsible for agreeing on future hosts. P1 does not calculate, rank, score, or recommend the next host, so no separate HostHistory or rotation entity is required.

**Open product questions not modeled in P1:** Q4 and Q9 remain open in the Specification. Because no current P1 requirement calls for duplicate prevention, cancellation workflows, invitations, notifications, or external communication, those capabilities are not modeled in this revision. Pilot feasibility and pilot measurement (Q7 and Q8) are evaluation questions rather than P1 data/API requirements. Any later requirement change must update the Specification, this document, the Plan, and affected Tasks.

## 1. Entities

Every P1 field below traces to R1, R2, or R3.

### Entity: Group

| Field | Type | Key | Required? | Req ID |
|---|---|---|---|---|
| `id` | uuid | PK | Yes | R1 |
| `name` | varchar(100) |  | Yes | R1 |

### Entity: Member

| Field | Type | Key | Required? | Req ID |
|---|---|---|---|---|
| `id` | uuid | PK | Yes | R2, R3 |
| `display_name` | varchar(80) |  | Yes | R2, R3 |

### Entity: GroupMember

| Field | Type | Key | Required? | Req ID |
|---|---|---|---|---|
| `group_id` | uuid | PK, FK → Group | Yes | R1, R2, R3 |
| `member_id` | uuid | PK, FK → Member | Yes | R1, R2, R3 |

The composite primary key prevents duplicate membership.

### Entity: Gathering

| Field | Type | Key | Required? | Req ID |
|---|---|---|---|---|
| `id` | uuid | PK | Yes | R1 |
| `group_id` | uuid | FK → Group | Yes | R1 |
| `title` | varchar(120) |  | Yes | R1 |
| `scheduled_at` | timestamptz |  | Yes | R1 |
| `host_member_id` | uuid | FK → Member | No | R2 |

`host_member_id` is optional so a gathering can be created before the group agrees on its host. The data layer must verify that a non-null host belongs to the Gathering's Group through `GroupMember`.

### Entity: Contribution

| Field | Type | Key | Required? | Req ID |
|---|---|---|---|---|
| `id` | uuid | PK | Yes | R3 |
| `gathering_id` | uuid | FK → Gathering | Yes | R3 |
| `member_id` | uuid | FK → Member | Yes | R3 |
| `description` | varchar(200) |  | Yes | R3 |

A P1 contribution consists of one item `description` and one responsible group member. No separate quantity or category field is required. Quantity may be included in the description, such as `Two bags of ice`. The data layer must verify that the responsible member belongs to the Gathering's Group through `GroupMember`.

### P1 validation rules

1. `Gathering.title` must contain non-whitespace text and must not exceed 120 characters.
2. `Gathering.scheduled_at` is required. The member enters the gathering date/time in the browser's local time. The UI converts it to an ISO-8601 UTC value before calling `data.js`; the simulated data layer stores and returns that UTC value. When displayed, the UI converts the stored UTC value to the viewer's local time. P1 does not use one fixed application time zone or a separate event-time-zone selector.
3. A caller may read or change a Gathering only when the caller belongs to its Group.
4. A non-null `host_member_id` must identify a Member in the Gathering's Group.
5. `Contribution.description` must contain non-whitespace text and must not exceed 200 characters.
6. `Contribution.member_id` must identify a Member in the Gathering's Group.
7. A member of the Gathering's Group may save the host agreed on by the group and may record an item another member of that Group agreed to bring.
8. P1 does not expose contribution editing/deletion, gathering deletion, group/member management, RSVP/headcount tracking, external notifications, or automatic next-host selection.

### Deletion policy

P1 exposes no delete endpoints and implements no deletion workflow. Future database integrity rules may cascade Group deletion to `GroupMember` and `Gathering`, cascade Gathering deletion to `Contribution`, and block Member deletion while referenced. Those rules require separate product approval before implementation.

## 2. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    GROUP ||--o{ GROUP_MEMBER : contains
    MEMBER ||--o{ GROUP_MEMBER : joins
    GROUP ||--o{ GATHERING : has
    MEMBER o|--o{ GATHERING : hosts
    GATHERING ||--o{ CONTRIBUTION : receives
    MEMBER ||--o{ CONTRIBUTION : brings

    GROUP {
        uuid id PK
        varchar name
    }

    MEMBER {
        uuid id PK
        varchar display_name
    }

    GROUP_MEMBER {
        uuid group_id PK, FK
        uuid member_id PK, FK
    }

    GATHERING {
        uuid id PK
        uuid group_id FK
        varchar title
        timestamptz scheduled_at
        uuid host_member_id FK
    }

    CONTRIBUTION {
        uuid id PK
        uuid gathering_id FK
        uuid member_id FK
        varchar description
    }
```

The ERD reflects the five P1 entities and their required relationships. Same-group host and contributor validation is an application/data-layer rule; the listed foreign keys alone do not prove that a referenced Member belongs to the same Group as the Gathering.

## 3. Normalization Check

- [x] **1NF:** Each field holds one value. Contributions are separate records rather than a list stored on Gathering.
- [x] **2NF:** Each non-key field depends on its entity's full primary key. `GroupMember` has no non-key fields.
- [x] **3NF:** Group, Member, Gathering, and Contribution details are stored on their own entities rather than duplicated on related entities.

**Intentional exceptions:** None for P1. `memberDisplayName` is a derived API response value and is not stored on `Contribution`.

## 4. API Endpoints

The P1 simulated API uses the following six operations. Each operation has one matching function in `data.js`. Stored fields use snake_case; response properties use camelCase.

| Req ID | Method | Path | Request | Success response | Errors | Who can call it |
|---|---|---|---|---|---|---|
| R1 | `POST` | `/v1/groups/{groupId}/gatherings` | `{ "title": string, "scheduledAt": ISO-8601 UTC datetime }` | `201` with created Gathering | `400`, `403`, `404` | Member of the selected Group |
| R1 | `GET` | `/v1/groups/{groupId}/gatherings` | None | `200` with array of Gatherings | `403`, `404` | Member of the selected Group |
| R1 | `GET` | `/v1/gatherings/{gatheringId}` | None | `200` with Gathering, including host reference | `403`, `404` | Member of the Gathering's Group |
| R2 | `PATCH` | `/v1/gatherings/{gatheringId}` | `{ "hostMemberId": uuid }` | `200` with updated Gathering | `400`, `403`, `404` | Member of the Gathering's Group; selected host must belong to that Group |
| R3 | `POST` | `/v1/gatherings/{gatheringId}/contributions` | `{ "memberId": uuid, "description": string }` | `201` with created Contribution | `400`, `403`, `404` | Member of the Gathering's Group; responsible member must belong to that Group |
| R3 | `GET` | `/v1/gatherings/{gatheringId}/contributions` | None | `200` with array of Contributions | `403`, `404` | Member of the Gathering's Group |

**Authentication distinction:** The P1 simulation has no actual login or authentication layer, so its defined error set is `400`, `403`, and `404`. The simulated data layer enforces the fixed demo member's group access and uses `403` for access or same-group eligibility failures. A future authenticated Supabase implementation should additionally return `401` for missing or invalid authentication.

**P1 host update behavior:** `PATCH /v1/gatherings/{gatheringId}` assigns or replaces the host with an eligible member of the Gathering's Group. Clearing a host by setting `hostMemberId` to `null` is not defined in P1 because host removal is not a current requirement.

### Error behavior

- `400 Bad Request`: Required field missing, blank, malformed, too long, or invalid date/time.
- `403 Forbidden`: Demo member cannot access the Group/Gathering, or selected host/contributor is outside the Gathering's Group.
- `404 Not Found`: Requested Group or Gathering does not exist.

### Response shapes

#### Gathering

```json
{
  "id": "uuid",
  "groupId": "uuid",
  "title": "Game Night",
  "scheduledAt": "2026-12-06T01:00:00Z",
  "hostMemberId": "uuid-or-null"
}
```

`scheduledAt` is always an ISO-8601 UTC value in requests and responses. The interface converts a member's browser-local input to UTC before saving and converts the stored UTC value to the viewer's local time when displaying it. The example above is a UTC contract example only; it does not establish a fixed application time zone. The proposed Sunday Potluck seed uses the same value but remains pending confirmation in the Week 7 Gap Log.

#### Contribution

```json
{
  "id": "uuid",
  "gatheringId": "uuid",
  "memberId": "uuid",
  "description": "Two bags of ice",
  "memberDisplayName": "Jo"
}
```

`memberDisplayName` is derived from the related Member record and is not stored on Contribution.

## 5. Requirement Traceability

| Requirement | Entities and fields | Endpoints | Plan/Tasks coverage | Status |
|---|---|---|---|---|
| R1 | Group, GroupMember, Gathering (`id`, `group_id`, `title`, `scheduled_at`) | `POST/GET /v1/groups/{groupId}/gatherings`; `GET /v1/gatherings/{gatheringId}` | Plan §3 rows 2–4; T1–T6 | P1 contract defined; browser-local input, UTC storage/response, and viewer-local display align with ADR-05. |
| R2 | Member, GroupMember, Gathering (`host_member_id`) | `PATCH /v1/gatherings/{gatheringId}`; read with `GET` on the same path | Plan §3 rows 4–5; T6–T8 | P1 contract defined; same-group permission and eligibility rule approved. |
| R3 | Member, GroupMember, Contribution (`gathering_id`, `member_id`, `description`) | `POST/GET /v1/gatherings/{gatheringId}/contributions` | Plan §3 rows 4 and 6; T6, T9–T11 | P1 contract defined; contribution definition and same-group permission rule approved. |

## 6. Review Notes

- The five-entity model and six P1 operations align with Plan Revision 2 and Tasks T0–T11.
- ADR-05 is implemented as browser-local entry, UTC storage/API responses, and viewer-local display. No `time_zone` field or event-time-zone selector is required for P1.
- Q1 requires no HostHistory entity or next-host endpoint for P1.
- Q2 requires no RSVP, Attendance, Guest, or Invitation entity or endpoint for P1.
- Q3 is represented by `Contribution.description` plus `Contribution.member_id`.
- Q5 is enforced through caller group membership and same-group host/contributor validation.
- Q6 is represented by fixed seed data and no group/member management endpoints.
- Q4 and Q9 are not modeled because the current P1 requirements do not include duplicate prevention, cancellation workflows, contribution editing/deletion, invitations, notifications, or external communication.
- The ERD source has been completed and reviewed for consistency with the entity tables. Final team review remains pending.

## SVC Self-Check

- [x] **Simple:** Entities are nouns from the Specification; API paths use nouns; each operation maps to R1, R2, or R3.
- [x] **Valuable:** Every field and endpoint traces to a P1 requirement; same-group permissions, time handling, and sensitive-data handling are explicit.
- [x] **Complete except for team approval:** The database matches ADR-00; the time contract matches ADR-05; Q1, Q2, Q3, Q5, and Q6 are incorporated; the ERD matches the entity tables; endpoint permissions and P1 deletion scope are explicit; requirement traceability is complete. Formal team approval is still pending.
