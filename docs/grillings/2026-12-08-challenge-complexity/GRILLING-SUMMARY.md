# Grilling summary — challenge complexity (issue 5, v1 retro of tenant-bills-app)

## Shared understanding

```mermaid
flowchart TB
    C[Root cause: recommendations accepted unchecked, about 79 % bare A] --> G[grilling-rounds]
    G --> G1[Each recommendation names the simplest option and what the extra buys]
    G --> G2[A reversal of a settled decision is named]
    G --> G3[One AskUserQuestion per question; open questions in plain chat]
    G --> G4[View file per round in the session folder; the agent diffs your edits]
    G --> G5[A fresh sub-agent reviews the whole grilling before requesting the summary review by human]
    C --> T[Global CLAUDE.md: to-tickets one spec at a time]
    C --> M[Dotfiles issue: measure skill, acceptance rate and time per question]
    M --> R[Catalog issue: the next retro evaluates this retro's changes, Q16 included]
    C --> A[iamjeremie.me issue: REX article on the v1 retro of tenant-bills-app]
    C --> E[Catalog retro entry: root cause and the actions on the skills]
```

Issue 5 started from the v1 retro's root cause: the agent recommended more than the job needed, and Jeremie accepted it to go faster. Research on three v1 grillings (140 decisions) confirmed it. About 86 % of answers took the recommendation, 79 % with a bare "yes" or "A", and some complexity came from Jeremie's own answers. The suspected culprit, the "Settled" recap, did not overstate any answer. It had one omission: the recap of breakdown Q30b dropped a rule, and period-file Q6 reversed it unseen. One remark outside an answer heading ("there is unnecessary complexity") was never read.

So the fixes act where the recommendation is made, not at the end of a round, where a check gets a fast answer. A recommendation names the simplest option and what any extra buys. It names any settled decision it reverses; Settled lines stay short, since the named reversal already catches what an omission let through. The agent diffs each file it gave Jeremie, so a comment anywhere is caught. A fresh sub-agent reviews the whole grilling before Jeremie reviews the summary.

The biggest change came mid-grilling. To measure acceptance and time per question, Jeremie reversed the v1 retro's choice of round files. Questions are now asked one at a time with `AskUserQuestion`, and a view file per round shows the whole round in VS Code. The view files stay in the session folder rather than the scratchpad, because grillings span reboots. Open questions go to plain chat, where a long answer is easier to write. Each change to `grilling-rounds` is tested two ways. A replay of this grilling's answers checks the agent's rules, and the measures, at the next project's retro, check Jeremie's answers.

Detailed tickets are now written one spec at a time, since the 55 up-front tickets multiplied the cost of #106. The rule is one line in the global `CLAUDE.md`, because `to-tickets` cannot be edited.

## Decision index

- Q1, v01: each recommendation names the simplest option that does the job; when it recommends more, it says what the extra buys and for which real use.
- Q2, v01: that rule goes in `grilling-rounds` only.
- Q3, v01: specs up front, detailed tickets for one spec at a time, once the previous spec is built.
- Q4, v01, refined by Q4b: the timing measure is not built during this retro.
- Q4b, v03: the measure skill (acceptance rate, time per question) is built in its own dotfiles issue after this grilling, with `skill-creator` using this grilling session as the sample.
- Q5, v01, re-asked as Q15: see Q15.
- Q6, v01: the catalog entry states the root cause and lists the actions taken on the skills because of it.
- Q7, v01: `chezmoi apply` for `grilling-rounds` runs once the retro is over (after the dotfiles PR, Q25).
- Q9, v02: an issue in `iamjeremie.me-with-hugo-theme-stack` holds the REX article plan: outline, one sub-agent per section reading the session history and the retro findings, a last sub-agent checking coherence. Created when the grilling is over.
- Q10, v02: the agent keeps a copy of each file it writes for Jeremie and diffs it against the saved version; every change is an input to classify.
- Q11, v02, narrowed after the summary: a recommendation that contradicts a settled decision names it. Settled lines stay short as today (Jeremie reverted "restate in full").
- Q12, v02, re-asked as Q16: see Q16.
- Q13, v02: no diagram per round for now.
- Q14, v02: one line in the global `CLAUDE.md`: "Run `to-tickets` for one spec at a time, once the previous spec is built." Untested.
- Q15, v03: the article issue lists cause 6 among its inputs.
- Q16, v03: no guard against bare "A" on Jeremie's side for now; the next retro reviews this choice, in the catalog issue that evaluates this retro's changes.
- Q17, v03: one `AskUserQuestion` per question, recommended option first; a view file shows the round and gets each answer. Reverses the v1 retro Q9.
- Q18, v03: one fresh sub-agent reads every round, the answers and the summary, and reviews the whole grilling before Jeremie reviews the summary.
- Q20, v04: replay tests the agent's rules; the measures test Jeremie's answers.
- Q21, v04: both, replay (with this grilling's rounds and answers) and the measures.
- Q22, v04: one view file per round in the session folder, deleted after the summary is confirmed. Changes part of Q17.
- Q23, v04: Jeremie can write in the view file; the agent diffs it before each update.
- Q24, v04: a question with no natural options is asked in plain chat.
- Q25, v04: one dotfiles PR (`grilling-rounds`, `CLAUDE.md` line), then `chezmoi apply`; one catalog PR (retro entry, this summary); then the three issues, each body approved before creation: the measure skill (dotfiles), the REX article (`iamjeremie.me-with-hugo-theme-stack`), and the next retro evaluating this retro's changes (this catalog repo).

## Rejected alternatives

- Q1: an "Is this needed now?" line per round; "at the end of the round, I might tend to skip it with a fast decision". Relying on ponytail, which targets code.
- Q2: a global `CLAUDE.md` line for grillings, `to-spec` and `to-tickets`, or for every session; `grilling-rounds` is "a skill I can adjust".
- Q3: one-line stub tickets for every spec; every ticket detailed up front, which felt overwhelming.
- Q4b: building the measure inside this retro.
- Q9: a brainstorm folder in `my-claude-conversations`; planning the article in this grilling.
- Q10: a `## Remarks` slot at the end of each round; it would still miss a comment under a Settled line.
- Q11: Settled lines restating each decision in full; chosen in v02, then reverted after the summary.
- Q13: a mermaid diagram of the settled design at the top of each round.
- Q14: a rule in `grilling-rounds`, not loaded when `to-tickets` runs; a line in each project's `AGENTS.md`.
- Q15: a "For the article" line in the catalog entry; a file in `my-claude-conversations`; a comment on issue 5.
- Q16: asking again when every complexity-adding option got a bare "A"; one reason per answer.
- Q17: keeping round files; mixing `AskUserQuestion` and round files.
- Q18: a sub-agent check before each round; a check of the summary alone, which leaves a gap.
- Q21: measures alone; replay alone.
- Q22: view files in the scratchpad; "some grilling sessions have spanned over a PC reboot".
- Q23: a read-only view file.
- Q24: always 2 to 4 options with guesses; a long answer is easier in chat, with `@` mentions or skills.
- Q25: one PR per decision.

## Decided without being grilled

- Three issues, not two (corrected after your feedback): the measure skill in dotfiles, the REX article in `iamjeremie.me-with-hugo-theme-stack`, and an issue in this catalog repo to evaluate how the changes of this retro perform at the next retro, Q16 included.
  - Correct
- The diff copy of each view file lives in `~/.claude/projects/<project>/grilling-copies/<session>/`, which survives reboots and stays outside the repo. It is deleted with the view files (chosen after your feedback).
  - Correct
- A plain-chat question (Q24) is still timed for the measure, from the agent's message to Jeremie's reply; it has no acceptance rate, since it has no recommended option to pick.
  - Confirmed.
- The Q18 end review is part of the next version of `grilling-rounds`, shipped in the dotfiles PR, not a new skill or issue. It is not run on this grilling, which used the old format.
  - Confirmed.
- Retro entry file name: `retros/2026-12-06-tenant-bills-app-v1.md`. This summary stays in `docs/grillings/2026-12-08-challenge-complexity/`, since the catalog repo has no ADRs or glossary.
  - Confirmed.
