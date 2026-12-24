---
name: decide
description: Turn a decision into a recommendation that fits the user. Answers small everyday choices (what to eat, buy, which tool) from saved policies without research; for big ones (investments, purchases, jobs, study, what to build) runs the research skill and judges the facts against the user's profile. Also runs scheduled watches, such as matching the resume against the job market, that report only what changed. Use when the user asks what to choose, buy, eat, invest in, apply for or study, asks whether something is worth it, or an automation job asks to run a watch.
---

## Layout

All state lives in `decisions/` in the user's private notes repo (in the Chats workspace: `shared/notes/decisions/`). This skill repo is public: never write personal data here.

| Path | Holds |
| --- | --- |
| `profile.md` | Goals, budget, constraints, skills, resume location, preferences |
| `policies.md` | One-line defaults for small decisions |
| `log/<YYYY-MM-DD>-<slug>.md` | One brief per big decision, plus its outcome |
| `watches/<slug>.md` | Watch question, inputs, sources, last state |

Create a missing file on first use.

## Rules

- **Small** (cheap, reversible, recurring): answer in one line from `policies.md`, no research. If no policy fits, pick, answer, and propose a policy line to add.
- **Big** (costly, hard to reverse, or the user asks): load the `research` skill for the facts, then judge them against `profile.md`. Keep facts and judgement in separate sections; research stays neutral, the judgement is yours.
- If a profile fact that decides the answer is missing, ask once and save the answer to `profile.md`. Never guess money, health or legal facts.
- Brief sections, in order:
  1. Recommendation (one line)
  2. Options, including doing nothing and alternatives the user didn't name
  3. Evidence for and against each, with sources
  4. Fit with the profile
  5. Cost of being wrong
  6. What would change the call
  7. Next step
- Watches report only what changed since the last state. Nothing new: reply `No change` and stop.
- Job-market sources: company boards on Greenhouse, Lever and Ashby, HN "Who's Hiring" and job-board RSS feeds. Do not scrape LinkedIn. Lead the digest with skills that recur in fitting postings but are missing from the resume.
- Commit and push the notes repo after each brief or watch run.

## Procedures

### Add a watch

1. Write `watches/<slug>.md`: question, inputs (profile fields, resume), sources, schedule, and an empty `## Last state`.
2. Create an `automation` job on that schedule with the prompt `Use the decide skill to run watch <slug>.`

### Run a watch

1. Read the watch file and its `## Last state`.
2. Collect current items with the `research` skill.
3. Compare by stable IDs (posting URL, ISIN, product URL), not by wording.
4. If anything is new or gone, write the digest, then replace `## Last state` with the current IDs.

### Record an outcome

When the user says how a decision turned out, add `## Outcome` to its log entry. If it shows a wrong assumption, fix `profile.md` or `policies.md`.
