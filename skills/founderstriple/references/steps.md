# The six steps in detail

Read the step you are working on. Each step lists what to read, what to tell the owner, and what to watch for.

## 01 Your Business

**Read:** `workspace_get_overview`, and `profile_update` (called with `{}`) for saved Business Profile fields and proof points.

FoundersTriple holds the business name, category and place, website, 12-month goal, what makes the business different, its customers, and the proof the owner stands behind today. Proof can be public or private.

**Tell the owner** which fields are missing or thin, and why each one matters to the later steps. A missing differentiator weakens the Market Map. A missing goal weakens the plan. Thin proof means more of the plan will be still to earn: a to-do list, not a limit on what the owner may say.

**Draft, don't save.** Use `profile_update` to open or pre-fill the form. Nothing saves until the owner confirms. You may suggest wording from what they told you in this conversation. Never turn your memory of past chats into proof, and never mark private proof as public.

## 02 AI Baseline

**Read:** `audit_get_latest` for the saved answers, `audit_find_open_questions` for questions where AI named no competitor or no clear leader. Both are free saved reads.

The AI Positioning Audit asks the owner's 4 to 6 customer questions on ChatGPT, Claude, Google Gemini and Perplexity: 16 to 24 answers per run. It records whether each answer names the business, which competitors it names instead, what it says about them, and which sources it cites.

**Lead with the fact that matters:** in how many answers AI named a competitor and left the business out. Then the competitors named most often, then the questions where they are named instead. An open question, where AI names no one, is good news: say so.

**Labels:** an answer is Measured only when the assistant searched the web live. Otherwise it is Proxy. Keep the label on every count.

**New audit:** only on the owner's yes (see "Actions that need the owner's go-ahead" in SKILL.md). Confirm which customer audience and which assistants first. One run is not a final verdict: when no single source clearly answers a question, assistants cite different pages from one run to the next.

## 03 Market Map

**Read:** `position_map_show` for the map, `strategy_compare_opportunities` for computed openings side by side.

The map is computed from the answers FoundersTriple collected: where competitors cluster, what AI credits each with, and how open each computed position is. Call a position open, or one no competitor holds, only when the map reads it as open: `position_map_show` says how it reads the chosen position and how many openings it reads as open. Until openings are computed it shows competitors only.

**Computing openings:** `strategy_compute` needs the owner's yes. It uses no AI Run.

**Comparing:** for each opening, keep these visible: what the business would be known for, how open it is, how well it fits the business, which customer questions back it, and the nearest competitor. An opening carries no proof rating: it is a position the owner may choose. An opening has no triples yet: those are written into the plan after the owner chooses one. A recommendation is advice. The owner chooses.

## 04 Positioning Plan

**Select:** when the owner chooses an opening, call `strategy_select_opportunity` with its id and their reason in their own words, after their yes. This builds a proposed plan. It is not adopted.

**Read:** `launch_get_context` (and `workspace_get_overview`) for the adopted plan and any pending proposal, kept apart.

The plan is 1/3/3: one positioning statement, three key messages people read, and three matching triples AI reads, each written subject → predicate → object, one each for Identity (who you are), Utility (what you do for customers) and Credibility (why people trust you). Each side is Backed by Your Proof or a Target to Earn.

**Adoption happens in FoundersTriple.** You can discuss wording and suggest changes. You don't write the plan, and nothing you suggest is part of it until the owner adopts it in the app.

## 05 Media

**Read:** `influence_get_targets`. It lists only sources the measured answers actually cited, grouped by what to do with them.

| Group | What it means | What to do |
|---|---|---|
| Priority Media Targets | Editorial outlets AI cites in this market | Pitch a real milestone. |
| Research and Standards | Journals, public bodies, standards and programs | Align with them and cite them. Not a pitch target. |
| Verify First | Sources not yet confirmed | Confirm the outlet and the right person before any outreach. |
| Competitor and Vendor Sites | Competitors' and sellers' own pages | Not targets. Read them to understand the field. |
| Directories, marketplaces, communities | Listings and forums AI cites | Complete or correct the listing. In communities, take part honestly; don't pitch. |

You may research public details for a named source (the right desk, recent coverage). Never invent a reporter or a contact. Name a reporter only when a tool or a public page you read shows them, and say where you found the name.

For local businesses, Media has a Listing sites tab (one row per listing site) and a Your AI-ready page tab when the connection lists the local authority tools. `footprint_run_check` reads the owner's own listing links; a page the check cannot read is saved as "couldn't read", never as a problem with the listing. Offer `footprint_save_manual_snapshot` for what the owner pastes. `owned_page_upsert` edits the AI-ready page and `owned_page_publish` puts it live after the owner confirms.

## 06 Earned Visibility Loop

**Read:** `launch_get_context` for the adopted plan, its key messages, triples and proof status.

Ask for the real milestone first: what happened, when, and what can be said publicly. News comes only from a real milestone the owner gives you. A position, a proof point or a market trend is not news on its own.

Then write for one chosen outlet. Follow `references/writing.md`. The owner reviews, edits, and decides what to send and when.

Every business also has a weekly post. `social_get_channel_pack` reads this week's post (a starter is ready without any AI Run), `authority_configure_loop` saves the primary channel, topic pillars and reminders, and `authority_manage_weekly_drop` saves edits, rewrites or, after the owner confirms, approves the post onto the page. A business that is not local has no AI-ready page, so there approving only marks the post as posted. For local businesses, `proof_log_recent_win` logs a short recent win with phone numbers, emails, addresses and the client names it recognizes removed; ask the owner to check the wording for any name it missed, and the owner confirms it before it reaches the page. None of these needs an adopted plan.

## Re-measure

**Read:** `audit_compare_over_time` for runs that share the same setup, `audit_get_latest` for the newest run.

A re-measure asks the same questions on the same assistants the same way, locked to the saved baseline. `pulse_schedule` previews or saves a weekly or monthly schedule; saving needs the owner's yes, and each scheduled run uses an AI Run.

**Reading changes:** a run with no new published work since the last one is a control reading; it shows normal run-to-run variation. Report movement as the tool labels it: within variance, directional, or confirmed. Say what moved toward or away from the plan. Never say the work caused it.
