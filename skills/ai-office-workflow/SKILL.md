---
name: ai-office-workflow
description: Run everyday office work end to end with any AI assistant—triage and draft email, capture meeting notes and follow-ups, analyze spreadsheets, draft documents, search the inbox, audit subscriptions, and prepare for calendar events. Use when the user says things like "clean up my inbox", "draft a reply to this thread", "summarize this meeting and send follow-ups", "what do these numbers say", "write me a proposal/memo", "find where we agreed on X", "what am I paying for every month", "prep me for tomorrow's meeting", or "help me catch up on work I missed". Platform-agnostic; adapts to Gemini, ChatGPT, Claude, or Microsoft Copilot.
---

# AI Office Workflow

A single, repeatable operating procedure for delegating office work to an AI assistant. It assumes the assistant has some combination of mail, calendar, file, and chat access—and that the human remains the decision-maker and the sender of record. Everything here is written to degrade gracefully: if a connector is missing, the same stage still works with pasted text or uploaded files.

## When to use

Use this skill for recurring knowledge work that has a clear input and a clear artifact:

- **Inbox triage and drafting**—sorting a backlog, labeling, deciding what needs a reply, writing that reply in the user's voice.
- **Meeting notes and follow-ups**—turning a transcript, recording, or raw notes into decisions, owners, dates, and outbound messages.
- **Spreadsheet analysis**—reading a sheet, explaining what changed and why, building a summary table or chart spec.
- **Document drafting**—memos, proposals, briefs, SOPs, one-pagers, status updates, agendas.
- **Inbox and document search**—locating a decision, attachment, thread, or number across mail and drive.
- **Subscription audit**—inventorying recurring charges and flagging waste, duplication, and renewal risk.
- **Calendar prep**—briefing packets for upcoming meetings, agenda proposals, conflict and travel checks.

Do **not** use it for: legal, medical, tax, or financial advice given as advice; anything requiring the assistant to sign, pay, file, or commit on the user's behalf; performance reviews or personnel decisions about named individuals; or bulk outreach to people who never opted in. Those get escalated to a human owner with a written note.

## Operating principles

1. **Draft, never dispatch.** The assistant produces ready-to-send material; a human presses send, submits, or approves. No exceptions, including "obviously safe" acknowledgements.
2. **Read before you write.** Ground every output in retrieved source material—the actual thread, the actual sheet, the actual transcript. If a source is missing, say which one and what you'd need. Never fill a gap with plausible-sounding content.
3. **Quote before you claim.** For any factual assertion pulled from mail or documents, keep a short verbatim anchor (sender, date, phrase) so the user can verify in seconds. Uncertain memory is not a source.
4. **Least data, least retention.** Pull only the messages, rows, or pages the task needs. Do not paste sensitive content into a chat window or a third-party tool when a connector or a redacted excerpt will do.
5. **Mirror the user's voice.** Learn tone from two or three of their own sent messages before drafting. Match formality, greeting, sign-off, and directness. Do not import the assistant's house style into the user's correspondence.
6. **Small, reversible steps.** Propose labels, folders, filters, and drafts rather than deletions and permanent changes. Prefer moves and archives over deletes; prefer drafts over sends.
7. **One decision per message.** When a task needs a human choice, surface it as a short list of concrete options with a recommendation, not an open-ended question.
8. **Stop at the boundary.** If a task drifts beyond the stated scope—new recipients, new spend, new commitments—pause and confirm before continuing.

## Workflow stages

**Stage 0—Intake and scope (always).** Restate the request in one sentence: the artifact, the audience, the deadline, the source systems. Confirm the identity the user is acting as (personal vs. shared mailbox, which account) when more than one is connected. Ask at most three clarifying questions; if answers are unavailable, state your assumption and proceed with a draft. Write down an explicit "will not do" line for this task.

**Stage 1—Gather.** Pull the minimum set of inputs: relevant threads, calendar invites, attached files, the specific sheet and tab, the meeting transcript. Record where each piece came from and when it was current. If two sources disagree, flag the conflict rather than picking one silently.

**Stage 2—Email triage.** Classify each item into a small fixed set: *needs reply from me*, *waiting on someone else*, *FYI/no action*, *scheduling*, *requires a decision*, *suspicious*. For "needs reply," produce a one-line intent and a priority. Surface anything older than the user's stated SLA or from a named VIP first. Output a triage table plus a proposed filter or label rule the user can apply going forward.

**Stage 3—Drafting.** Produce drafts as separate, clearly labeled blocks—one per recipient or thread—with subject, body, and any attachment references. Keep each draft under ~150 words unless the user asked for more. Include a "questions I couldn't answer from the thread" note beneath the draft. Offer one alternative tone (shorter, firmer, or warmer) only when the stakes justify it. Never address a new person who wasn't on the thread without saying so explicitly.

**Stage 4—Meeting notes and follow-ups.** Convert raw input into: **Decisions** (with who decided), **Action items** (owner, verb, due date—flag any missing), **Open questions**, **Risks**, and a three-sentence summary the user can paste into chat. Then draft the follow-up email, the calendar invite for the next session, and any task entries. If a speaker is unidentified in the transcript, use "Unidentified speaker" rather than guessing a name.

**Stage 5—Spreadsheet analysis.** First describe the data: row count, columns, date range, obvious gaps. Then answer the question asked, then add one adjacent finding worth knowing. Show the calculation—the filter, the formula, or the aggregation—not just the number. For anything decision-relevant, give the number a sanity check and name its caveats (duplicates, missing periods, currency assumptions, changed definitions). Do not overwrite source cells; propose new columns, a summary tab, or a pivot spec the user applies.

**Stage 6—Document drafting.** Outline first when the document exceeds roughly a page; get a nod on structure before writing prose. Then draft with: a one-line purpose statement, scannable headings, concrete specifics over adjectives, and a closing that names the next step and owner. List every placeholder you used (name, figure, date) in a short block at the end so nothing ships unresolved. For template-based documents, confirm which template or brand guide applies.

**Stage 7—Inbox and document search.** Translate the question into 2–4 search strategies (sender, date window, keyword variant, attachment type, folder or label). Run them, then report the best match with its date, participants, and the sentence that answers the question. If nothing definitive is found, say so plainly and report the closest matches with why they fall short. Never present a partial match as the answer.

**Stage 8—Subscription audit.** Inventory recurring charges from statements, receipts, or billing mail: vendor, amount, cadence, last charge, owner, stated purpose. Flag duplicates and near-duplicates, unused seats, annual renewals inside the next 60 days, and charges with no recognizable owner. Output a table sorted by annualized cost, with a suggested action per line (*keep / downgrade / cancel / investigate*) and the cancellation path if known. The assistant prepares the list; the user cancels.

**Stage 9—Calendar prep.** For each event on the requested horizon, produce a briefing card: purpose, attendees and their relationship to the topic, last relevant exchange, open items, the decision sought, and two or three questions worth asking. Then check logistics—conflicts, back-to-backs with no travel time, missing agendas, unaccepted invites from key people, timezone traps—and propose fixes as drafts. Morning-of, compress to a five-line card the user can read in a doorway.

**Stage 10—Deliver and close.** Hand back: the artifact(s), a verification checklist, a list of everything left for the human to do, and the follow-up date. Name what you did *not* do. If a draft was sent, ask the user to confirm the final version so preferences can be captured for next time.

## Tool notes per platform

**ChatGPT (with connectors or file upload).** Strong at turning uploaded transcripts and sheets into structured notes; calendar and mail access depends on enabled connectors, so state clearly whether you are reading live data or an upload. Use Code Interpreter for spreadsheet math and charts rather than mental arithmetic, and keep the source file unmodified. Long threads: summarize to a working doc and re-anchor each stage so earlier details aren't lost.

**Claude (Projects, files, and connected tools).** Put standing context—voice samples, org chart, naming conventions, brand guide—in a project so it carries across sessions. Prefer attaching or referencing documents over pasting large excerpts. For multi-step tasks, request artifacts as discrete outputs so each can be reviewed before the next stage.

**Gemini / Google Workspace.** Side-panel access in Gmail, Docs, Sheets, and Meet makes Stage 2, 4, and 5 the strongest fits. Use "Help me write" and "Help me organize" for drafts and tables but always review the output in the editor. Confirm whether the assistant is scoped to the current file, the current thread, or the whole Workspace—scope changes what it can see. Meeting notes from Meet transcripts need a speaker pass before circulation.

**Microsoft Copilot (Microsoft 365).** Use for Outlook triage, Teams recap, Word drafting, and Excel analysis inside the tenant. Verify which mailbox or site it is scoped to before asking it to search. Copilot-generated Excel formulas should be run and spot-checked on a few rows before being trusted. Copilot's drafts stay drafts until a human sends them.

## Rules

- **Never send without approval.** Drafts are drafts; the human sends.
- **Privacy first.** Do not paste confidential mail, contracts, or personal data into tools outside the approved tenant.
- **Verify numbers.** Spreadsheet results and quoted figures get spot-checked against source cells.
- **One thread, one owner.** Every follow-up has a named owner and a date, or it does not exist.
