# HostCircle — Business Case

> **When:** Week 1 · **Owner:** Jacob (Product Owner) · **Done when:** every item in the SVC Self-Check at the end is true.
>
> **Version:** 1.0
>
> **Sponsor decision:** Go / No-go · **By:** ___ · **Date:** ___

## 1. Problem

**Who is affected?** Friends who regularly take turns hosting gatherings such as game nights, dinners, and watch parties.

**What's wrong today?** Plans and who's bringing what stay only in group chats, social media event posts, and memory. Hosts we interviewed described duplicate snacks while essentials like ice were missed, and one said they rely on memory and scattered texts.

**How will we know it worked?** In a four week test with a small number of groups, at least 80% of gatherings created have a host and at least one contribution recorded, and participants say the sharing seems more fair.

## 2. Proposed Solution

A simple website where a friend group creates a gathering, records who is hosting, and lists what each person is bringing, so everyone can see the same plan in one place.

## 3. Options Considered

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| Do nothing | Keep using group chats, memory, and personal lists | No cost, nothing new to learn | Duplicate and missing items keep happening |
| Option A | Use a shared calendar, group chat, or shared list | Free, groups may already use them | Details end up in different places |
| **Option B (recommended)** | Build HostCircle | One shared place for the host and who's bringing what | Takes build time, a real service has ongoing costs |

## 4. Can We, and Is It Worth It?

| Question | Answer |
|----------|--------|
| **Will people actually use it?** | Probably. Hosts we interviewed already track plans and items by hand. |
| **Can we build it with what we have?** | Yes. The course template gives us a starting point, and our validation build already ran create-gathering, assign-host, and record-contributions. |
| **Can it be done in time to matter?** | Yes. The first version was validated in Weeks 6–7, and the final build is scheduled for Week 8. |
| **What does it cost?** | $0 out of pocket: free hosting on GitHub Pages and browser storage for the class build. About 12 team hours in total (guess). A real hosted database later could be free at small scale, check paid tiers before any real launch. |
| **What do we gain?** | Measurable: the share of gatherings with a host and a recorded contribution (target 80%), and whether participants say sharing feels fair. Real but harder to measure: fewer last minute disasrers over missing items. |

## 5. Recommendation

Approve Option B: build HostCircle's first version by creating a gathering, assigning a host, and recording contributions this term. It has already been validated, and if we wait, groups keep tracking plans in chats and memory, which is where the duplicate and missing items came from.

## SVC Self-Check

- [x] **Simple** — about one page, no tech stack or screen details.
- [x] **Valuable** — names a specific group and pain; success is measurable.
- [x] **Complete** — "Do nothing" is compared, costs are included, and the recommendation is one clear choice. Pending the sponsor's decision.
