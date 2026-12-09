# Retro: tenant-bills-app v1 (2026-12-06)

Scope: all Claude Code sessions of `tenant-bills-app` v1 (2026-10-26 to 2026-12-08): functional breakdown, grillings, specs, about 55 tickets, implementation. Records: the [retro summary](https://github.com/JeremieLitzler/tenant-bills-app/blob/main/docs/retros/2026-12-06-retro/GRILLING-SUMMARY.md), the [research on the rework causes](https://github.com/JeremieLitzler/tenant-bills-app/blob/main/docs/retros/2026-12-06-retro/v1-rework-causes.md), and the [issue #5 grilling summary](../docs/grillings/2026-12-08-challenge-complexity/GRILLING-SUMMARY.md).

## Root cause

The first period-file model was more complex than the job needed. It copied how the spreadsheet works, and most of that complexity came from the agent's recommendations, accepted to go faster without checking them against the big picture. In three v1 grillings, 86 % of 140 decisions took the recommendation, 79 % with a bare "yes" or "A". #106 replaced the model three weeks later ("too complex for no legitimate reason"), and six ADRs and about 25 tickets written up front had to be rewritten.

The first reading, "backend first, UI late", did not hold up after research: #106 came from a domain ticket, not a screen.

## Actions taken on the skills

- **`grilling-rounds`, shorter rounds** (JeremieLitzler/dotfiles#19, merged): a diagram on each flow, state or screen question; the summary opens with a diagram; the summary is temporary in repos with ADRs or a glossary.
- **`grilling-rounds`, one question at a time** (JeremieLitzler/dotfiles#24):
  - each question asked alone with `AskUserQuestion`, open questions in plain chat, a view file per round in VS Code;
  - each recommendation names the simplest option that does the job, and what any extra buys;
  - a recommendation that reverses a settled decision names it;
  - the agent diffs the view file against a copy, so a comment anywhere is caught;
  - a fresh sub-agent reviews the whole grilling before the user reviews the summary.
- **Global `CLAUDE.md`** (JeremieLitzler/dotfiles#24): `to-tickets` runs for one spec at a time, once the previous spec is built.
- **Dropped**: the `/project-timeline` skill, screens first (JeremieLitzler/dotfiles#20, closed), since it addressed the wrong cause.

## Follow-ups

- JeremieLitzler/dotfiles#25: a skill measuring acceptance rate and time per question.
- #6: the next retro evaluates these changes against the v1 baseline.
- JeremieLitzler/iamjeremie.me-with-hugo-theme-stack#28: the REX article on this retro.
