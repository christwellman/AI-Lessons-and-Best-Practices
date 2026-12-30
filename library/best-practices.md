# Best practice library, with measures

Last refreshed: 2026-12-30. Built from the docs in `processed/`.

Use this file to score a coding-agent setup, a prompt, a skill or an agent. Each
practice has one measure and one target, so two reviewers should reach the same
score. Open the linked source before you quote a number elsewhere.

## How to score

Score each practice that applies:

- **2**: the target is met, and there is evidence (a file, a log or command output).
- **1**: partly met, or met without evidence.
- **0**: not met.
- **n/a**: does not apply. Leave it out of the total.

Result = points scored / (2 x practices that apply). A 0 on BP01, BP05, BP06 or
BP07 fails the review whatever the total. That rule is this library's own: those
mistakes are the hardest to undo.

**Target basis** says where each target comes from:

- **Source**: the number or rule is in the linked source.
- **Proposed**: the practice is sourced, but this library set the number. Adjust it
  once you have a month of your own data.

## Baseline: log these for every task

Record a month of tasks before you change anything, or there is nothing to compare
with. Do not use a feeling of speed as a measure: in METR's 2025 trial, developers
were 19% slower while they felt 20% faster ([must-dos][md]).

| Metric | How to get it | Why |
| --- | --- | --- |
| Your own time estimate | Write it down before you start | Baseline for the delegation decision ([management][mg]) |
| Actual time | Prompting + waiting + review, in minutes | Shows real time saved or lost |
| First-pass success | Did the first result pass its check? Yes or no | Success probability drives whether delegation pays ([management][mg]) |
| Corrections | Count of times you had to redirect the agent | Trigger for BP11 |
| Rework within 14 days | Commits that fix or revert the same change | Output is not value: about 4x output gave 10-12% more value ([agentic review][ar]) |
| Cost | `/usage` in Claude Code | Needed for BP15 |

## Safety

| ID | Practice | Measure | Target | Target basis | Sources |
| --- | --- | --- | --- | --- | --- |
| BP01 | Keep employer work on employer-approved accounts, apart from personal setups | Employer repos or data opened under a personal account | 0 | Source | [must-dos][md] #1 |
| BP05 | Deny irreversible actions, prune allow rules, test every hook both ways | (a) Broad allow rules left, such as `Bash(git push *)`. (b) Share of hooks where a dangerous sample exits 2 and a safe lookalike exits 0 | (a) 0 (b) 100% | Source | [must-dos][md] #4 |
| BP06 | Sandbox commands. Never mix private data, untrusted content and outside access in one session | (a) Is `/sandbox` on? (b) Sessions that had all three | (a) Yes (b) 0 | Source | [must-dos][md] #5 |
| BP07 | Read every skill, plugin and MCP server before install, and keep few | (a) Share of installed skills whose `SKILL.md` and scripts were read. (b) MCP servers unused for 30 days | (a) 100% (b) 0 | (a) Source (b) Proposed | [must-dos][md] #6, [reddit][rd] |

## Instructions and context

| ID | Practice | Measure | Target | Target basis | Sources |
| --- | --- | --- | --- | --- | --- |
| BP03 | Keep `CLAUDE.md` / `AGENTS.md` short, hand-written and a map to other docs | (a) `wc -l CLAUDE.md`, including imports. (b) Was it written by a person? | (a) About 100 lines (b) Yes | Source | [must-dos][md] #3, [AGENTS.md guide][ag], [writing style][ws] |
| BP04 | Put procedures in skills, not in the instruction file | Multi-step procedures left in the instruction file | 0 | Proposed | [must-dos][md] #3, [PostHog skills][ph], [skill anatomy][sa] |
| BP11 | Clear context between tasks, and restart after two failed corrections | Failed corrections in a row before a restart | 2 at most | Source | [must-dos][md] #9 |
| BP16 | Keep memory in plain Markdown before you add a memory tool | Can the agent find 5 past decisions you pick? | 5 of 5 | Proposed | [reddit][rd] (12 systems, 1,800 tasks), [memory thread][mm] |
| BP18 | Few hard rules per prompt. Check the rest in a second pass | Hard rules in one prompt | 3 at most | Source | [prompt engineering][pe] |

## Build and verify

| ID | Practice | Measure | Target | Target basis | Sources |
| --- | --- | --- | --- | --- | --- |
| BP02 | Give the agent a pass/fail check and ask for the evidence | Share of finished tasks that show the command and its output | 100% | Proposed | [must-dos][md] #2, [Cherny][bc], [agentic review][ar] |
| BP08 | Write the spec and failing acceptance tests first, then build in a fresh session | Share of features with a spec and a failing test committed before the code | 100% of features, not small fixes | Proposed | [must-dos][md] #7, [plan file][pl] |
| BP09 | Review with a reviewer that did not write the code. Keep the merge for a person | (a) Share of merged diffs reviewed in a fresh session. (b) Findings that give file, line and fix. (c) Deleted or weakened tests with no explanation | (a) 100% (b) 100% (c) 0 | (a, b) Proposed (c) Source | [must-dos][md] #8, [code review][cr], [agentic review][ar] |
| BP10 | For high-risk changes, add a reviewer from a different model family | High-risk changes with 2 or more model families | 100% | Proposed. One preprint found defect coverage of 47%, 72% and 89% with one, two and three reviewers | [code review][cr] |
| BP12 | Use deterministic quality gates, not more prose rules | Highest CRAP score among changed functions (complexity adjusted for test coverage) | 6 or less for agent code, 4 for human code | Source: one expert's working numbers | [Uncle Bob][ub] |

## Evaluate and maintain

| ID | Practice | Measure | Target | Target basis | Sources |
| --- | --- | --- | --- | --- | --- |
| BP14 | Keep a private set of pass/fail cases from your own real failures | (a) Number of cases. (b) Pass rate on each run | (a) 20 to start (b) No fall from the last run | Proposed | [must-dos][md] #10, [LangChain harness][lc], [Anthropic prompts][ap] |
| BP13 | After a model change, remove instructions and add back only what helps | Eval pass rate with and without each block | Delete a block if the pass rate does not fall | Source | [Cherny][bc] |
| BP15 | Route cheap work to cheaper models, and prove it | `/usage` cost per finished task, one week before and after | Lower cost with no fall in the BP14 pass rate | Proposed. Posts claim 21% to 90% savings; none were checked | [reddit][rd], [token usage][tu] |
| BP17 | Always-on agents need an inbox, timers, memory, permissions and an outbox | Building blocks present | 5 of 5 | Source | [reddit][rd] (Anthropic guide, Nov 13) |
| BP19 | Delegate only when the expected time is lower than doing it yourself | (Prompt + wait + review time) / first-pass success rate, against your own time | Lower than your own time | Proposed: a simple form of the source's three variables | [management][mg] |
| BP20 | Keep the setup in git with a stable and a test version. Tune it monthly | Days since the last tune-up | 31 at most | Source | [must-dos][md] #10 |

## What this refresh changed

New sources overtake some advice still in `processed/`. Those docs are kept as they
were ingested; follow the right-hand column instead.

| Older advice | Where | Use now |
| --- | --- | --- |
| Keep the instruction file under 300 lines | [token usage][tu], [Cowork system][cw] | About 100 lines, used as a map (BP03) |
| Symlink `AGENTS.md` to `CLAUDE.md` | [AGENTS.md guide][ag] | Keep `AGENTS.md` as the source and import it with `@AGENTS.md` |
| Install a tier of MCP servers up front | [Claude OS][co] | Add servers one at a time after you read them (BP07). Red Hat measured about 15,000 tokens a turn with 38 tools |
| Find skills on skills.sh and go by install count | [Agents for beginners][bg] | On Dec 21, about 5,000 fake skills were reported on that site, with faked install counts. Read each skill first (BP07) |
| Add the Magpie memory tool | [Magpie][mp] | Repo idle since Aug 25. Built-in memory or plain Markdown (BP16) |
| Google OKF v0.1 | [OKF][ok] | The format is at v0.3. Check the current spec first |

## Limits

- The sources were not re-opened for this refresh. The must-dos doc says its author
  opened each of its sources on Dec 28-29, 2026. Star counts and savings in the
  Reddit doc are claims.
- BP10, BP12 and BP18 each rest on one study or one expert.
- IDs are stable. Add new practices at the end and do not reuse a number.

[md]: ../processed/article-staying-current-with-ai-and-10-must-dos-for-your-coding-assistant-dec-2026.md
[rd]: ../processed/article-reddit-saves-moscow-ai-items-dec-2026.md
[mg]: ../processed/article-management-as-ai-superpower.md
[ar]: ../processed/article-agentic-code-review.md
[ag]: ../processed/article-a-complete-guide-to-agents.md
[ws]: ../processed/article-claude-writing-style.md
[ph]: ../processed/article-posthog-writing-agent-skills-lessons.md
[sa]: ../processed/article-claude-skill-anatomy.md
[mm]: ../processed/article-what-memory-do-you-use.md
[pe]: ../processed/article-prompt-engineering.md
[bc]: ../processed/article-boris-cherny--we-cut-80-of-claude-codes-prompt---y-combinator.md
[pl]: ../processed/article-my-agentsmd-file-for-building-plans-you-actually-read.md
[cr]: ../processed/article-how-do-you-set-up-your-code-review.md
[ub]: ../processed/youtube-live--uncle-bob-on-software-fundamentals-in-the-age-of-ai---matt-pocock.md
[lc]: ../processed/youtube-when-to-build-your-own-agent-harness---harrison-chase-langchain---sequoia-capita.md
[ap]: ../processed/article-prompt-engineering-overview.md
[tu]: ../processed/article-7-ways-to-cut-your-claude-code-token-usage-in-half---sean-kochel.md
[cw]: ../processed/article-my-simple-claude-cowork-system-for-normal-people---jeff-su.md
[co]: ../processed/article-claude-os-ecosystem-reference.md
[bg]: ../processed/article-how-to-use-ai-agents-for-total-beginners--a-crash-course-w--agent-builder-james-.md
[mp]: ../processed/article-single-markdown-file-memory.md
[ok]: ../processed/article-google-okf-agent-knowledge-format.md
