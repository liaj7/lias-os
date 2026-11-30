# AI Job Search Assistant

**An AI-assisted research and follow-up workflow built around a private Notion tracker.**

Designed by Lia to turn scattered hiring posts, messages and applications into a usable daily action list. Built and iterated with Codex. This repository shares the reusable instructions and a fictional walkthrough, not the private tracker or connected accounts.

[Read the reusable skill](../../skills/job-search-orchestrator/SKILL.md) | [See the fictional walkthrough](../../skills/job-search-orchestrator/references/demo.md)

## The Problem

Hiring leads arrive through X, LinkedIn, Telegram and email. The hard part is not collecting more links. It is identifying roles worth acting on, checking that they are still open, remembering conversations across channels, and writing outreach that reflects the actual job description.

## The Workflow

The intended daily run is 9:30 AM Asia/Seoul:

```mermaid
flowchart TD
    A[Public hiring posts and official job boards] --> C[Verify exact role and requirements]
    B[Authorized LinkedIn, X, Telegram and Gmail checks] --> C
    C --> D[Compare against private career facts and preferences]
    D --> E[Reconcile the existing Notion tracker]
    E --> F[Apply Today]
    E --> G[Interview Push]
    E --> H[Replies and Follow-ups]
    F --> I[Actionable morning brief and tailored drafts]
    G --> I
    H --> I
    I --> J[Lia chooses and sends outreach or applications]
    J -. candidate may email their own brief .-> K[Gmail]
    K -. optional user-managed relay .-> L[Instinct WhatsApp assistant]
```

- **Research:** independently source roles, not just recycle saved posts. Prefer original postings from the last 72 hours among similarly strong matches.
- **Screen:** verify the official application route, experience, pay and geography. A US-only remote role is not worldwide remote. Unknown pay stays unknown.
- **Reconcile:** match company, role and requisition before editing Notion. Preserve the user's columns, views, history and decisions.
- **Follow through:** inspect the latest authorized conversation before recommending a bump. An intro offer is not a completed introduction; inaccessible messages are not evidence of no reply.
- **Write:** produce a short, role-specific message with two or three concrete examples of relevant work. No fabricated qualifications or claim of an application that has not happened.
- **Prioritize:** separate fresh applications, strong active opportunities, replies and useful follow-ups. Do not fill a daily quota with poor matches.

## My Contribution

I defined the search preferences, tracker structure, outreach voice, review decisions and permission boundaries, then iterated on the workflow with Codex using real job-search needs. Important refinements included separating original post dates from bookmarks, preserving current conversation channels, and matching each outreach bullet to an actual job requirement rather than repeating a biography.

## Why This Is More Than A Prompt

| Failure mode | Operating rule |
| --- | --- |
| Old jobs presented as fresh | Track original posting evidence separately from verification and save dates |
| A prestigious but unsuitable role gets top priority | Screen hard requirements before ranking |
| Sent messages and replies get guessed | Require visible evidence and preserve unknown states |
| Tracker becomes harder to use | Read the existing schema; do not create new columns or views |
| Generic outreach needs rewriting | Map verified case studies to the exact job description |
| Login failure presented as a completed refresh | State checked and unchecked sources explicitly; continue public research |
| Personal information leaks into the portfolio | Publish instructions and synthetic examples only |

## What Is Included

- A reusable Codex skill with operating rules and a private-profile setup checklist.
- An outreach guide that favors relevant case-study evidence over generic introductions.
- A fictional walkthrough covering a new lead, an unknown remote restriction, an expired job and a follow-up.

## What Is Not Included

This is a documented, AI-operated workflow, **not a standalone job-search application or hosted automation service**. Publishing it on GitHub does not connect accounts, schedule runs or grant permission to send messages. The daily workflow depends on authorized tools and available sessions. Private-source access has required troubleshooting; this project does not claim flawless unattended coverage, guaranteed delivery, or measured interview uplift.

Briefs are delivered in chat. The candidate alone sends all email, DMs, follow-ups, introduction requests and applications, including messages to friends. There is no automated Gmail brief exception. An unsent email draft can be prepared when explicitly requested, but "ready to send" and approval of wording never grant the agent sending authority. Gmail and an optional Instinct relay are user-managed steps, not configured or contacted by this repository.

## Try It

1. Read the [skill](../../skills/job-search-orchestrator/SKILL.md) and [demo](../../skills/job-search-orchestrator/references/demo.md). No account connection is needed to review them.
2. To reuse the skill, place its `job-search-orchestrator` folder in your agent's supported skills directory. For a Codex installation using the default local skills directory, that is `~/.codex/skills/`.
3. Keep your candidate profile and tracker destination outside a public repository. Follow the [private setup checklist](../../skills/job-search-orchestrator/references/private-setup.md).
4. Ask: `Use $job-search-orchestrator to review these job leads and prepare today's verified action list. Do not send anything.`

## Privacy

No real tracker URLs, inbox transcripts, account identifiers, contact lists, credentials, cookies, resumes or application history are included. All people, employers, figures and links in the demonstration are fictional. Connectors and browser sessions must be authorized privately. Never upload a live tracker export to demonstrate this project.

## Validation

The skill passed the bundled frontmatter validator. An independent, read-only scenario review tested a later interview stage, a duplicate, US-only remote work, an unavailable latest thread, a hard experience mismatch and an unreadable job page. That review prompted clearer rules for promised decision dates, safe deduplication and exploratory messages. This checks instruction behavior on supplied fictional evidence, not live integrations or end-to-end reliability.

## Next Improvements

Measure verified new leads, duplicate rate, review time, draft revisions and successful source checks per run. Test any future cloud deployment against those checks before replacing the existing workflow. These are proposed measures, not reported results.
