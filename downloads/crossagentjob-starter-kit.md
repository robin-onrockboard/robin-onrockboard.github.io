# CrossAgentJOB Starter Kit

How to run this workflow yourself. It is a set of documents and habits, not an app. Nothing here needs code to start.

The templates below are generalized from the working files behind the case study. All personal content has been removed. Fill the `[BRACKETS]` with your own details and keep them private.

---

## What you need

| Piece | What it is | Tool used in the case study |
|---|---|---|
| Evidence Bank | One file of verified facts about you | A plain text file |
| Three role prompts | One standing instruction per agent: find, prepare, apply | Claude Code, ChatGPT / Codex, an application agent |
| One shared tracker | A workbook every agent reads and writes | A spreadsheet |
| A schedule | Daily discovery and a daily status scan | A desktop task scheduler |
| An independent check | A read-only audit of what actually ran | n8n, Python, SQLite |

You can start with the first three and add the schedule and the check once the manual loop works.

---

## Step 1. Build your Evidence Bank

The Evidence Bank is the single source of truth about you. Every score and every resume line must point back to an entry in it.

**Rule:** if a claim is not in the bank, it does not go in a resume.

One entry per fact, each with a short ID:

```
[E-014] [ROLE] · [EMPLOYER TYPE] · [DATES]
What I did:        [ONE OR TWO PLAIN SENTENCES]
Result:            [NUMBER + WHAT IT MEASURES + HOW YOU KNOW]
Tools and methods: [LIST]
Can be stated as:  [WORDING YOU CAN DEFEND IN AN INTERVIEW]
Cannot be stated as: [THE TEMPTING OVERSTATEMENT TO AVOID]
```

Tips:

- Write the "cannot be stated as" line. It is what stops a resume agent from inflating a claim.
- Record how each number was measured. A number without a source is a liability.
- Keep one bank. Two copies drift apart within days.

---

## Step 2. Write one prompt per role

Each agent gets one standing prompt. All three share the same skeleton, so the agents agree on the rules without talking to each other.

```
1. WHO THIS IS FOR
   Facts live in the Evidence Bank. Do not restate or invent them.

2. HARD RULES (never overridden by a good-looking match)
   Pay floor: [ ]   Location: [ ]   Eligibility: [ ]   Seniority range: [ ]
   Employer cooldown: do not re-apply within [N] days.

3. HOW TO JUDGE
   [YOUR SCORING PRIORITIES, WEIGHTED]. Say which requirement is unmet.

4. OUTPUT FORMAT
   The exact columns or sections to produce. Nothing else.

5. SHARED FILES
   Read: [TRACKER], [EVIDENCE BANK].
   You may write only: [YOUR COLUMNS OR YOUR FOLDER].

6. STOP AND ASK
   The situations where you must not proceed alone.
```

What changes per role:

| Role | Its job | Its "stop and ask" |
|---|---|---|
| FIND | Search, remove duplicates, apply hard rules, score a capped shortlist, record candidates | A posting that fails a hard rule but looks like an exception |
| PREPARE | One resume per selected role, each line tied to an Evidence Bank ID and marked Direct, Transferable, Gap or Unknown | A requirement with no supporting evidence |
| APPLY | Submit only inside what you authorized | Any upload or final submission on a third-party application system |

Tips:

- Put a daily cap on the shortlist. Forty careful reads beat four hundred hurried ones.
- Make the agent write the reason for every rejection. You will want it later.
- When a conversation produces a better rule, update the prompt file that day.

---

## Step 3. Share one tracker

The tracker is the only thing the agents have in common. Give each agent its own columns and a fixed status vocabulary.

| Who writes | Columns |
|---|---|
| FIND | Screening date, role, score, tier, recommendation, unmet requirements, posting ID |
| PREPARE | Resume file, version, evidence used |
| APPLY and the status scan | Application status, date, source of the status |
| You | Final decision, notes |

A status vocabulary to start from:

`not applied` → `resume needed` → `resume ready` → `ready to apply` → `applied (confirmation email)` → `interview` / `rejected`

Rules that prevent the usual mess:

- One row per role. Match on the posting ID first, then on employer plus title.
- "Applied" means there is proof: a confirmation number, a confirmation page or a confirmation email. Clicking submit is not proof.
- A screened candidate is not an application. Count them separately.
- If a person and a script can both open the file, expect it to be locked at the wrong moment. Park the write and finish it later, and record that you did.

---

## Step 4. Schedule it, then audit it

Run discovery in the morning and a status scan in the evening. Then add a second, independent process that only reads.

The check asks one question each time: **what should exist by now, and does it?**

| Check | Passes when |
|---|---|
| Morning screening | Today's candidates are in the tracker, and that was observed close enough to the run to prove it finished on time |
| Evening status scan | Today's scan row exists |
| Resume files | Every file the tracker points to exists, and nothing is orphaned |
| Application agent | A receipt exists for each submission |

Rules:

- Never treat the scheduler's "succeeded" as the result. In the case study it reported success on seven of seven runs, and three of them did not write on time.
- Keep the audit log append-only and back it up.
- Let issues stay open until a person closes them.

---

## Step 5. Keep the approvals

Decide in advance what an agent may do alone and what needs you.

| Agent may do alone | Needs your approval each time |
|---|---|
| Search, read, score, record a candidate | Uploading a document to a third-party system |
| Draft a resume | Final submission of an application |
| Read status emails | Sending any message to a person |
| Report | Changing a rule, a prompt or a script in the live workflow |

Release changes the same way: build them away from the live workflow, replay them against real records, and switch on one change at a time.

---

## A day in the loop

1. **Morning.** Discovery runs. You review the shortlist and mark the roles worth a resume.
2. **Midday.** The resume agent prepares one resume per marked role. You read each one against the Evidence Bank.
3. **Afternoon.** You approve a batch. The application agent submits inside that approval.
4. **Evening.** The status scan updates the tracker from confirmation emails.
5. **Twice a day.** The audit digest tells you what was verified and what was not.

---

## What this kit does not give you

- It does not apply to jobs on its own. A person approves everything that leaves the system.
- It does not measure whether a match is good. There is no ground truth here, only rules you can defend.
- It does not include a contact-finding or outreach tool. In the case study that part is a draft-only prototype that cannot send.
- It was run by one person for ten days. Treat it as a starting point.
