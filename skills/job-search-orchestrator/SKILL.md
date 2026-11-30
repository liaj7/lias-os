---
name: job-search-orchestrator
description: Research and verify job opportunities, reconcile an existing private tracker, review authorized application conversations, and prepare tailored outreach and a daily action brief. Use for job-search pipeline upkeep, not autonomous applications or employer outreach.
---

# Job Search Orchestrator

Turn verified opportunities and conversation changes into actions the candidate can take. Treat the existing tracker as the source of truth, not a blank template to redesign.

## Establish Context

Read the privately supplied career facts, preferences, outreach rules, tracker schema and current sending permissions. Use [private-setup.md](references/private-setup.md) when setting up a new deployment or information is missing. Do not infer qualifications from interest in an industry.

Prepare drafts only. The candidate alone sends all email, DMs, follow-ups, introduction requests and applications. This includes friends and existing contacts; there is no automated self-brief email exception. "Send now", "ready to send", "I want it sent" and "follow up" mean prepare copy for the candidate to send, not authority to transmit. Do not enter another person's chat composer, click Send, submit an application or delegate sending to a different agent/service. Approval of wording never grants sending authority. A skill does not grant account access or create a schedule. Do not change permissions or publish private records.

## Source And Verify

- Independently research public hiring posts, official employer/ATS pages and suitable job boards even when private sources are blocked or empty. Also inspect authorized saved posts/jobs, bookmarks, lead contacts, application mail and messages.
- Verify the exact role and requisition against the complete current description. Record the role-specific application or verified role-specific DM route, original post, source date and verification date separately.
- Prefer original postings within 72 hours, with 24-hour posts first among similarly strong fits. A repost, bookmark, crawl or verification date is not the original date. Unknown dates stay unknown; useful older live roles belong in a separate group.
- Screen hard experience, skills and work-eligibility requirements before ranking. Distinguish minimum from preferred experience. Use the candidate's configured ceiling, salary target and remote preferences rather than substituting universal thresholds.
- Remote is a geographic arrangement, not a word to copy from the title. Verify whether the candidate can work from the intended country; otherwise state the uncertainty. Relocation interest is not legal work authorization.
- Distinguish base pay, OTE and equity. Unknown pay is not evidence of meeting the target. Lower-priority exceptions may be retained if the user's preferences allow them, but hard unmet requirements must remain visible and out of the recommended application queue.
- Connect each recommendation to a verified result and identify its largest gap. Do not rank on prestige alone or pad a quota.

## Reconcile Without Damaging The Tracker

Read the live schema, options and relevant rows before editing. Match company AND role AND requisition where available. Check for alternate naming and duplicates before creating a row. Do not merge or delete existing duplicate rows without authorization and a plan to preserve distinct history. If writes fail, do not claim the tracker was updated.

Use existing properties for company, role, exact application route, direct contact/thread, original hiring source, notes, fit, priority and dates. Keep evidence in the user's existing evidence/notes field. Do not add, rename, reorder or remove columns, status options or views. Use the existing default view for record upkeep; preserve action-view layouts. Adjust an existing rolling-date filter only when authorized and necessary.

Preserve manual decisions and application history. Fit and priority are recommendations, not permission to set `Not Applying`. Do not overwrite a user-assigned outcome merely because the role looks unsuitable.

If this tracker counts role-specific outreach as applied, its Applied Date is the first verified role-specific outreach or formal submission, whichever came first. Differentiate the two in notes. An intro request to a friend is not employer outreach or an application. A present Applied Date only changes blank/ready status to Applied, never overwrites a later interview, offer or rejection stage. Follow-ups do not replace the first date.

Mark an exact role expired only on reliable closure evidence. An unreadable JavaScript page or a missing search result is not enough. Expired is not rejected. Classify a rejection before or after an interview only from evidence; a networking call is not an interview. Preserve an unverified legacy outcome until resolved.

## Review Conversations

Read the latest actual authorized thread before recommending an action. Record a sending date, sender, reply or read receipt only when directly supported. A blank field means unconfirmed, not unsent; blocked access means unchecked, not silent. An email does not prove it was read without a supported read signal.

Distinguish an intro offer, a forwarded blurb and a completed introduction. Use the current channel and avoid duplicate cross-channel bumps. Do not return to X or LinkedIn when the conversation has moved to Telegram. Consider follow-up after roughly three to five business days when useful, not daily or after repeated unanswered bumps. An unavailable latest thread blocks an automated bump recommendation. Wait through a promised decision date or requested waiting period. Respect local holidays and stated availability; clarify ambiguous date formats before calculating elapsed days.

## Draft And Prioritize

Read [outreach.md](references/outreach.md) before producing outreach. Keep the draft field exclusively copy-ready message text; put screening notes, holds and uncertainty elsewhere. Use short follow-ups for existing conversations and forwardable third-person blurbs for warm introductions.

Use existing action views according to the user's rules:

- **Apply Today/Now:** genuinely actionable, high-fit, high-priority, fresh roles with a verified route. Do not fabricate freshness or eligibility to populate it.
- **Interview Push:** active, high-priority opportunities with evidence the candidate has an advantage, not merely a famous company or networking chat.
- **Follow-up/DM Check:** current verified conversations where a reply or well-timed bump needs action.

Report concise bullets under **Apply Today**, **Interview Push**, **Replies & Follow-ups**, and **Tracker Changes**. Separate new roles from existing ones, link exact actions, and state source coverage gaps alongside actionable findings. Do not call a partial audit a full refresh. No access-only or empty routine email. Escalate a repeated critical login blocker in chat when user intervention is necessary, while continuing public sourcing.

Return the brief in chat only. Do not automatically create Gmail briefs/drafts or deliver through another messaging service. Create an unsent email draft only when explicitly requested, checking for a duplicate first. The candidate sends it themselves. Never infer delivery to a separate relay service. A draft is not sent; an attempted write is not a verified update.

## Check The Result

Verify affected records and meaningful external changes using the tool's authoritative result; resolve warnings or ambiguous writes before claiming completion. Report what changed, what remains unchecked and what the candidate should do next. Never claim work happened simply because a scheduled trigger fired.

For an offline demonstration, use [demo.md](references/demo.md). Its fictional evidence is sufficient only for that exercise, not for live recommendations.
