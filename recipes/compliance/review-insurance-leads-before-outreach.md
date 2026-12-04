---
title: Review insurance leads before outreach
summary: "A review queue for U.S. insurance agencies to check lead evidence, contact channels and local time before outreach."
domain: compliance
for: team
roles: "Intake coordinators log sources, reviewers record decisions, and producers open the queue before contacting a lead."
needs: "A lead source that preserves the original disclosure, plus reviewers who can check the agency's current contact rules and suppression records."
keywords: [insurance leads, outreach review, do not call, consent, calling hours, lead intake]
version: 1
license: CC-BY-4.0
---

# Review insurance leads before outreach

*A recipe from the Fibery Process Cookbook: the process in plain words, and the model to build it in any tool.*

**Make the evidence visible before contact.** For an independent U.S. insurance agency that receives quote requests or buys leads.

## The idea

A **Lead** is one inbound quote request or purchased lead. The **Intake coordinator** logs its source and keeps a pointer to the original disclosure. A **Contact review** is one decision for one channel and planned time. A **Reviewer** checks that decision against the agency's current requirements. A **Producer** uses it to decide their next step. The agency treats a recorded opt-out as a contact hold for the lead. The Reviewer follows the agency's suppression procedure for its exact scope.

In any work tool, this becomes a lead record with linked contact reviews. The daily board shows what needs evidence, what needs a new time, and what is ready for the producer to check. A rule marks open reviews as suppressed when the agency records an opt-out.

## How it runs

1. **A quote request arrives.** The Intake coordinator records *Riverbend auto quote* as a Lead and links to the original consent evidence. They record its **Source**, **Received at** time, **Jurisdiction**, and an **Evidence reference** to the archived disclosure and its timestamp. They confirm the recipient's local time zone or flag it for the Reviewer to resolve.
2. **The reviewer checks one method.** The Reviewer creates a Contact review in *Received* for the **Channel** and **Planned at** time. They match the original wording to the agency and the proposed channel. They check the applicable Do Not Call lists and the agency's internal suppression record. They record a dated **Scrub reference**, the **Reviewed evidence** pointer to the exact disclosure version, and a **Decision reason** with the rule or policy used.
3. **A gap asks for evidence.** The Riverbend request has incomplete disclosure text, so the Reviewer marks its text review *Evidence needed*. The Intake coordinator requests the original version from the lead source. If that evidence arrives, the Reviewer returns the review to *Received* and checks it again. The Producer sees who is following up on the gap.
4. **The time changes the decision.** The Reviewer confirms the proposed manual call's local window and moves the review to *Window closed* when that window is shut. The Producer proposes a new time. The Reviewer closes the original review with its decision intact and creates a fresh review for that time. The Reviewer checks it and records the result and **Reviewed at** time. A documented, current review moves to *Ready*. When the channel fails a required check, the Reviewer records the reason and moves it to *Suppressed*.
5. **The producer checks the handoff.** The Producer checks the Ready review against the current channel, local time, and suppression record immediately before acting. They record the **Outcome** and move that Contact review to *Closed* when the attempt or a decision to end follow-up is documented. Another attempt, another time, or another channel starts a fresh Contact review.
6. **An opt-out takes precedence.** The Intake coordinator records **Opt out** and **Opt out at** on the Lead as soon as the agency learns of the request. The **Stop on opt out** rule moves its open Contact reviews to *Suppressed*. The Producer and Reviewer keep prior Closed reviews as history and follow the agency's suppression procedure for any other affected records.

## What people look at

- **At intake** — **Review queue**, a board showing the next decision and its Reviewer.
- **Before outreach** — **Producer handoff**, a grid showing the proposed channel, time and review evidence.
- **When investigating a change** — **Review history**, a timeline of what was decided and when.
- **When learning the work** — **How to run Review insurance leads before outreach**, the one-screen guide.

## The rules

These are all the automations; everything else in the story is done by people.

- **Stop on opt out** records the higher-priority decision. When a Lead's Opt out is checked, its linked reviews in *Received*, *Evidence needed*, *Window closed*, or *Ready* are set to *Suppressed*.

No automations in your tool? Then a person does each of these at the same moment, and the promises they keep below become practices.

## What must stay true

Whatever anyone edits, adapts or corrects, these hold; each says what keeps it so.

- ★ An opt-out overrides any open review. Kept by **Stop on opt out** for linked records. A practice for identifying other affected records from the agency's suppression system.
- ★ A review covers one channel at one planned time. A practice, with the channel and planned time visible in **Producer handoff** so the Producer can compare them before acting.
- The Reviewer records which original disclosure and dated scrub were checked. Shown on **Producer handoff**, where missing references are visible. A practice for bringing the actual evidence into the review.
- Historical decisions survive corrections to the lead. A practice, with the corrected evidence assigned to a fresh Contact review and the old decision visible in **Review history**.
- Access to the original disclosure stays limited to the people who need it. A practice, with the Evidence reference and Reviewed evidence pointing to the agency's restricted evidence store.

## Making it yours

Decide these before you set it up; each has a default if you shrug.

| Question | Default | What changes |
|---|---|---|
| Do you already track leads and producers in your tool? | Keep the existing Lead and producer assignments. | The team opens one Lead per request. Link the Contact review to the existing Lead record. |
| Where does the agency keep consent evidence? | A restricted evidence store. | Reviewers retrieve the original through Evidence reference. Point the Lead record to that store. |
| Who does the final handoff check? | The Producer handling the request. | Each review has an accountable person. Assign Producer in the Contact review and show it in Producer handoff. |
| What if you screen a list in a batch? | Keep individual Contact reviews. | The Reviewer can sort by shared source, and each lead retains its own channel decision and references. |

- A small team can assign Intake coordinator and Reviewer to the same person. Make the roles visible so their decisions remain easy to trace.
- Add a periodic review of blocked cases once the daily queue works. An unresolved disclosure stays in Evidence needed until someone can document it or ends follow-up.
- The agency maintains current policies for its states, insurance products and channels. The reviewer applies those policies for each review and checks primary authority when needed.

## Details for building

What follows is what the process is built from, in words any tool can follow; the story above is enough to run it.

Each kind of record (Lead, Contact review) is a database or a table, depending on the tool, or a tab in a spreadsheet. A relation links two kinds; its inverse is the name it has on the other side. A state is a step in a workflow, and a finished state ends it. A rule is an automation, a button is an automation someone presses, and a formula is a field the tool computes. A nested view shows each record's children beneath it; where a tool can't nest, group the children by their parent instead.

A Lead may have several Contact reviews. Each Contact review belongs to one Lead and retains its own decision and evidence references.

```mermaid
erDiagram
    Lead ||--o{ Contact-review : has
```

**Who sees what.** Lead and Contact review are for assigned agency staff with a role in intake, review or outreach. The original disclosures and scrub evidence stay in the restricted evidence store.

### Lead

One quote request from a lead source.

| Field | Type | Why |
|---|---|---|
| Name | text | A readable agency reference |
| Source | text | Where the Intake coordinator obtained the request |
| Intake coordinator | person; inverse **Intake leads** | Who logs the source and handles evidence gaps |
| Received at | date-time | When the agency obtained the request |
| Jurisdiction | text | State plus local time zone when established |
| Evidence reference | url | Restricted pointer to the original disclosure and timestamp |
| Opt out | checkbox | Current internal suppression outcome, set by the Intake coordinator |
| Opt out at | date-time | When the agency learned of the opt-out |

### Contact review

One channel decision for one lead and planned time.

| Field | Type | Why |
|---|---|---|
| Lead | relation, many-to-one → Lead; inverse **Contact reviews** | Connects the review to the request and its current suppression record |
| Name | text | Readable reference combining the lead and proposed channel |
| Reviewer | person; inverse **Assigned reviews** | Who checks evidence and records the outcome |
| Producer | person; inverse **Producer reviews** | Who checks the handoff before contact |
| Channel | single select (Manual call, Autodialed call, Text) | A new channel gets its own review |
| Planned at | date-time | Proposed time compared against the recipient's local window |
| Scrub reference | text | Dated pointer to the agency's applicable suppression results |
| Reviewed evidence | url | Pointer to the exact disclosure version the Reviewer used |
| Decision reason | rich text | Findings and the authority or internal policy considered |
| Reviewed at | date-time | When the Reviewer made the current decision |
| Outcome | rich text | Producer records contact outcome or reason for ending follow-up |
| State | single select (Received, Evidence needed, Window closed, Ready, Suppressed, Closed) | Which action is next |

States: Received → Evidence needed or Window closed → Ready → Closed (finished). Suppressed (finished) can end any open review. Default: Received. Source of truth: the latest suppression record takes precedence over review state, and the Producer checks it before contact.

### Views

| View | Type | Of | Grouping | Shows | Filter | Sort |
|---|---|---|---|---|---|---|
| Review queue | board | Contact review | columns State | Lead, Channel, Reviewer, Planned at | State is Received, Evidence needed, Window closed or Ready | Planned at, earliest first |
| Producer handoff | grid | Contact review | | Lead, Producer, Channel, Planned at, Reviewed evidence, Scrub reference, Reviewed at, Decision reason | State is Ready | Planned at, earliest first |
| Review history | timeline | Contact review | | Reviewed at, with color for State | Reviewed at is set | Reviewed at, newest first |
| How to run Review insurance leads before outreach | document | | | One screen with a link back to this recipe | | |

### App

None needed. The review queue and the handoff cover the daily decisions.

### Reports

None needed. The history view holds the individual decisions an agency checks.

### Sample story

Riverbend auto quote has a text review in Evidence needed and a manual call review in Window closed. Cedar quote has a Ready review with a planned time this afternoon and dated references. Alder quote has a Closed review with an outcome. Harbor quote was opted out yesterday and its previously Ready text review is now Suppressed. Each Lead points to a restricted evidence record.

## Sources

- Federal Communications Commission, delivery restrictions and the distinction between contact methods. [47 CFR § 64.1200](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-64/subpart-L/section-64.1200)
- Federal Trade Commission, suppression practices and the role of the National Do Not Call Registry for covered telemarketing. [Complying with the Telemarketing Sales Rule](https://www.ftc.gov/business-guidance/resources/complying-telemarketing-sales-rule)
- Yellow Stake, 2026, the independent agency sequence for assigning a request, checking local time and permissions, and recording the outcome. [How to work an internet insurance lead](https://yellowstake.com/guides/how-to-work-an-internet-lead)

## Build it

In Fibery, open Claude with the Fibery plugin, attach this recipe and say "set up Review insurance leads before outreach". Claude asks a few questions, then sets it up in about ten minutes.

Anywhere else, give this recipe to your AI assistant and name your tool, or build it by hand from Details for building.

---

*From the Fibery Process Cookbook (https://github.com/Fibery-inc/process-cookbook), licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): copy, adapt and build it anywhere, crediting the cookbook.*
