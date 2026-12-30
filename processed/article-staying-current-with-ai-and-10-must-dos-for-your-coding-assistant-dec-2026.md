---
id: "article_45c90c4f"
title: "Staying current with AI, and 10 must-dos for your coding assistant (Dec 2026)"
source_type: "article"
source_url: ""
author: ""
published: "2026-12-29"
ingested: "2026-12-30"
category: "best-practices"
tags: [coding-assistant, ai-security, agent-workflows, prompt-engineering]
summary: "This document gives ten curated resources and ten essential rules for AI coding assistants. It covers security considerations, account separation, short configuration files, pass/fail checks, and prompt context management. All recommendations rely on multiple independent practitioner sources."
ste100_status: "simplified"
ste100_model: "gemini-3.5-flash-lite"
---

## Summary

This document gives ten curated resources and ten essential rules for AI coding assistants. It covers security considerations, account separation, short configuration files, pass/fail checks, and prompt context management. All recommendations rely on multiple independent practitioner sources.

## Key Takeaways

- Keep employer work on employer-approved accounts and maintain separate personal setups.
- Give your AI coding assistant a pass/fail check and ask for the test output.
- Keep configuration files short and hand-written as a map into specific folders.
- Deny irreversible actions, prune old allow rules, and test every hook in both directions.
- Sandbox commands, keep secrets out of reach, and avoid mixing private data with outside access.
- Vet every skill and plugin before installation and keep the active tool list short.
- Write specs and acceptance tests first, then build in a fresh session with small commits.

## Techniques / Prompts Extracted

- run employer work only under the work account, from separate folders and settings. Never point the personal account at employer repos or data. Confirm with the employer’s AI policy which tools and connectors are approved. For stronger separation, use a separate macOS user for work.
- put the exact commands near the top of CLAUDE.md, such as `pytest path/to/test_file.py`, `ruff check .` and `airflow dags test {dag_id}`. Ask for the command and its output. For unattended runs, add a `Stop` hook that ends with `exit 2` on failure: a plain `exit 1` counts as a broken hook and lets Claude finish anyway.
- keep commands, gotchas and decisions not visible in the code. Point to longer docs instead of pasting them. Move procedures such as DAG scaffolding into `.claude/skills/`. Keep `AGENTS.md` as the source and make CLAUDE.md a line that imports it (`@AGENTS.md`); OpenCode reads `AGENTS.md` first. Run `/doctor prompt-audit` after model changes.
- deny `.env` and key files, `git * --hard*`, `gh pr merge *` and production deploy commands. Move `git push` to `ask`. Review `/permissions` for broad allow rules. Add hooks with `onFailure: "block"` and test each by piping in sample input: a dangerous command must exit 2, a safe lookalike 0.
- turn on `/sandbox` and check that a repo’s `.claude/settings.json` hasn’t loosened it. Run web research in a separate session from private code. Use `bypassPermissions` only in a throwaway container.
- read `SKILL.md` and any bundled scripts before installing; don’t trust rankings or install counts. Prefer skills you wrote or got from known authors. Keep an allowlist of MCP servers, turn off unused ones in `/mcp`, and use CLIs like `gh` and `snow` where they cover the job.
- prompt “interview me until you could write the spec, then write it to SPEC.md”. Approve it, have the agent write failing acceptance tests, run `/clear`, then build in small commits.
- use a read-only reviewer agent or `/code-review` against SPEC.md. Check every deleted or weakened test, every new package, and any CI or build file change. Log each task’s time and rework for a month.
- `/clear` between unrelated tasks; after two failed corrections, `/clear` and write one better prompt. Use `/compact` with a focus and `claude -w {name}` worktrees for parallel work.
- each month, skim the changelogs, prune allow rules and connectors, set `/effort` deliberately, and rerun your pass/fail eval cases after any model change. Keep settings, agents and skills in git, and try changes on a test copy before your main setup.

## Full Content

# Staying current with AI, and 10 must-dos for your coding assistant (Dec 2026)

2026-12-29

> [!note]
> Employer and personal details were generalised before ingest because this
> repo is public. All picks, claims, commands, numbers and links are unchanged.

## How to use this

Ten free resources, about 45 minutes a week, cover what changes in AI tools. For your coding assistant, the first job is keeping employer work on employer-approved accounts, and the most useful habit is giving it a pass/fail check. Both lists were revised Dec 29 after checking three other agents’ lists and an operating-environment plan.

Every pick below has its reason and at least two independent sources, read in December 2026. Nothing on either list needs a paid plan: the paid tiers I found (Simon Willison’s $10/month briefing, Latent Space Pro) only change delivery, so the free versions are the better deal.

A reading rhythm:

- **Daily, 5 minutes:** The Neuron or the AINews headlines.
- **Weekly, 30 minutes:** the Claude Code and OpenCode changelogs, Simon Willison’s weekly roundup, One Useful Thing.
- **Monthly, 30 minutes:** Addy Osmani, Hamel Husain, Artificial Analysis, Import AI. Quarterly: the OWASP cheat sheet.

Two sources that cover most of the gap: Simon Willison’s free Substack and Addy Osmani’s Elevate.

## How four other inputs were checked

I opened the sources behind each input’s main claims, about 25 more pages, and judged each claim on what its source says. Agent 1 caught the most I’d missed. Agent 2 had the deepest research but three claims don’t match their sources. Agent 3 cited nothing, so none of its picks can meet your two-source rule.

| Input | Checked and held up | Didn’t match its source | Taken into the revised lists |
| --- | --- | --- | --- |
| Agent 1 | The Dec 16 Claude Code team playbook exists and says `Bash(git push *)` allows force pushes. Anthropic’s data page confirms consumer plans can be trained on. The OWASP cheat sheet exists. The Dec 21 fake-skills campaign is confirmed by Corgea and JFrog. The advisor shutoff on Jan 5, 2027 and GitHub’s Dec 14 deprecations are confirmed. | It cites the OWASP page for the fake-skills campaign, but that page doesn’t mention it. The playbook’s site doesn’t say who runs it. | Must-dos 1 (work accounts), 4 (prune allow rules), 6 (vet skills). OWASP as resource 4. The playbook in resource 1. |
| Agent 2 | OpenAI’s Feb 11 post confirms about 1M lines and a ~100-line AGENTS.md used as a map. Anthropic’s Mar 24 post says agents grade their own work too kindly. Hamel’s evals skills and the Jul 28 MCP spec exist. | “Codex truncates AGENTS.md at 32 KiB” isn’t in the OpenAI post it cites. “Anthropic measured 50+ MCP tools at ~72,000 tokens” isn’t in the Anthropic post it cites. “AINews was absorbed into the main newsletter in January” isn’t on Latent Space’s pages, which list AINews separately. Its Harvard study figures come from a secondary write-up with no link to the paper. | The map-sized AGENTS.md (must-do 3), the separate reviewer (8), evals skills (resource 5 and must-do 10). |
| Agent 3 | Its ideas match the official docs: a check to run, a short instruction file, plan first, fresh sessions. | It gives no sources at all, and some picks (Every, Dwarkesh) aren’t named in any roundup I opened. | Choosing model and effort per task, folded into must-do 10. |
| Operating-environment plan | Its subagent fields (`tools`, `model`, `maxTurns`) and settings keys (`cleanupPeriodDays`, `respectGitignore`, `fileSuggestion`, `disableBypassPermissionsMode`) all exist in the current docs. Local transcripts do sit under `~/.claude/projects/`. | It says to use `/cost`; the current docs point to `/usage`. It says to start in Manual mode; Anthropic now starts sessions in auto mode and warns that Manual leads to approving without reading. Six agents and eight skills in week 2 is heavy next to Anthropic’s advice to keep the set small. | Separate personal and work setups (must-do 1), setup in git with a stable and test version (10), a task log (8). |

Why the revised lists hold up: the top three resources and must-dos 2 and 3 appear on all four inputs. Every other pick rests on at least two sources with different owners that I opened. Where an input added something verified, it’s now in; where a claim didn’t match its source, it’s out.

## Top 10 resources, ranked (revised Dec 29)

The top three are the only picks all four lists share, so they’re the safest. Ranks 4 to 10 put first what changes your own setup soonest. The last column counts how many of the four lists (mine plus the three agents’) named each one.

| # | Resource | Why it earns a spot | How often | Independent backing | Lists |
| --- | --- | --- | --- | --- | --- |
| 1 | [Claude Code changelog](https://code.claude.com/docs/en/changelog), [best practices](https://code.claude.com/docs/en/best-practices.md) and the Claude Code team’s [Dec 16 playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/); OpenCode’s [docs](https://opencode.ai/en/docs/rules) | Setting changes land here first. The playbook (by Lydia Hallie of the Claude Code team, added from agent 1) has specifics the docs page doesn’t, such as `Bash(git push *)` also allowing `git push --force`. | Weekly | [AgentVera](https://agentvera.dev/en/agent-changelog/) tracks both tools’ releases; [AI Parabellum](https://aiparabellum.com/whats-new-in-claude-code-dec-21-27/) builds weekly roundups from the changelog | 4 of 4 |
| 2 | [Simon Willison’s Weblog](https://simonwillison.net/) and free [weekly Substack](https://simonwillison.net/newsletters/) | The most-cited independent practitioner. He tests new models within days (Claude 5.6 on Dec 21) and coined the lethal trifecta warning. | Weekly | [Addy Osmani](https://addyosmani.com/blog/ai-coding-workflow/) cites him; [martinfowler.com](https://martinfowler.com/articles/agentic-ai-security.html) builds on his trifecta | 4 of 4 |
| 3 | [AINews and Latent Space](https://www.latent.space/about) | A weekday digest of what AI engineers discuss, plus essays such as the Dec 17 [Top 5 AI dev trends of 2026](https://latent.space/p/top-5-ai-dev-trends-2026/). The web listing is public; the full email needs a Pro plan you don’t need. | Daily skim | [daily.dev](https://daily.dev/blog/best-ai-engineering-newsletters-2026/), [FOMA](https://www.foma.news/p/best-ai-newsletters-2026), [crosswalk.to](https://crosswalk.to/topics/ai-coding) | 4 of 4 |
| 4 | [OWASP Secure Coding with AI cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html) | New, from agent 1. One page of do and don’t controls for agent-written code: deleted tests, made-up package names, CI file changes, MCP allowlists. None of the first ten covered this. | Quarterly | [AWS Security Blog](https://aws.amazon.com/blogs/security/balancing-speed-and-safety-a-control-framework-for-ai-coding-agents/) builds on OWASP’s LLM risks; [Infosecurity Magazine](https://infosecurity-magazine.com/news/owasp-agentic-ai-security-guidance) on OWASP’s agent guidance | 1 of 4 |
| 5 | [Hamel Husain](https://hamel.dev/blog/posts/evals-faq/) and his [evals skills](https://hamel.dev/blog/posts/evals-skills/) | The reference on evals, updated Nov 28. Agent 2 added the evals skills (Mar 2026), which let Claude Code help build an LLM test suite. | Monthly | [crosswalk.to](https://crosswalk.to/topics/ai-coding); [Simon Willison](https://simonwillison.net/2025/Jul/3/faqs-about-ai-evals/) | 2 of 4 |
| 6 | [Addy Osmani](https://addyosmani.com/blog/ai-coding-workflow/) (Elevate newsletter) | Working with coding agents on real codebases: spec first, small chunks, tests, commits as save points. | Every 1 to 2 weeks | [crosswalk.to](https://crosswalk.to/topics/ai-coding); [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/from-chrome-devtools-to-ai-engineering) | 2 of 4 |
| 7 | [One Useful Thing](https://www.oneusefulthing.org/) (Ethan Mollick) | The best plain-language guide to AI at work and at home, including which AI to use for what. | Weekly | [Simon Willison](https://simonwillison.net/tags/ethan-mollick/); [Just Being Resourceful](https://justbeingresourceful.com/2026/08/18/this-ai-guide-will-change-how-you-use-chatgpt-or-claude-ethan-mollick-july-2026/) | 2 of 4 |
| 8 | [Artificial Analysis](https://artificialanalysis.ai/en/leaderboards/models) | Independent model quality, speed and price. Use it to shortlist, then test on your own tasks. | When a model ships | [Simon Willison](https://simonwillison.net/tags/artificial-analysis/); [dev.to guide](https://dev.to/im-shafiqurehman/how-to-choose-the-right-ai-model-for-the-right-job-i1n) | 2 of 4 |
| 9 | Import AI (Jack Clark) | Weekly research and policy view. He co-founded Anthropic, so weigh his take on Claude accordingly. | Weekly skim | [daily.dev](https://daily.dev/blog/best-ai-engineering-newsletters-2026/); [The CTO Club](https://thectoclub.com/software-development/ai-newsletters-for-developers/) | 3 of 4 |
| 10 | The Neuron | Quick business-friendly news. If you’d rather have a technical daily, TLDR AI is the swap: two other agents and three roundups name it, but it overlaps AINews. | Daily | [The CTO Club](https://thectoclub.com/software-development/ai-newsletters-for-developers/); [FOMA](https://www.foma.news/p/best-ai-newsletters-2026) | 1 of 4 |

Out since the first version: METR. Only my list named it, and it publishes a study or two a year, so its findings now sit in must-do 8 as evidence instead.

Considered from the other lists and left out:

- **GitHub Changelog, OpenAI release notes and Codex docs (agent 1):** feeds for Copilot and Codex. Agent 1 itself says to skip vendor feeds for tools you don’t use.
- **agents.md (agent 1):** a format you read once when setting up a repo, not a feed. Must-do 3 covers it.
- **Home Assistant release notes and r/LocalLLaMA (agent 1):** off topic for this list.
- **MCP blog and spec changelog (agent 2):** accurate and worth a bookmark if you build MCP servers, but the spec changes about once a year.
- **TLDR AI and The Batch (agent 2), Interconnects, Dwarkesh Podcast and Every (agent 3):** each overlaps a pick above, and agent 3 gave no sources for its picks.
- **Epoch AI (agent 2):** trends in compute and cost. I didn’t open it; by agent 2’s description it informs strategy, not your setup.

## 10 must-dos for your AI coding assistant, ranked (revised Dec 29)

Item 1 comes first because its mistake can’t be undone: once employer data reaches the wrong account, no fix brings it back. Items 2 and 3 shape every session’s output. Items 4 to 6 guard against rare but severe events, where auto mode already blocks the worst defaults. Items 7 to 10 save time and keep the setup current. Every item has two or more sources with different owners.

1. **Keep employer work on employer-approved accounts, and keep personal and work setups apart.** New, from agent 1 and the operating-environment plan.
   - **Why:** Anthropic may train on Free, Pro, Max and Ultra accounts when that setting is on and keeps that data for 5 years. Commercial plans aren’t trained on and keep data for 30 days. Claude Code also stores session transcripts in plain text under `~/.claude/projects/` for 30 days. With both a personal and a work account, the line is easy to cross.
   - **What to do:** run employer work only under the work account, from separate folders and settings. Never point the personal account at employer repos or data. Confirm with the employer’s AI policy which tools and connectors are approved. For stronger separation, use a separate macOS user for work.
   - **Sources:** [Claude Code data usage](https://code.claude.com/docs/en/data-usage), [OWASP: prompt context leakage](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html), [AWS: give agents their own limited credential](https://aws.amazon.com/blogs/security/balancing-speed-and-safety-a-control-framework-for-ai-coding-agents/).
2. **Give it a pass/fail check, and ask for the evidence.** All four lists name this.
   - **Why:** an agent stops when work looks done. Without a check, you become the test suite.
   - **What to do:** put the exact commands near the top of CLAUDE.md, such as `pytest path/to/test_file.py`, `ruff check .` and `airflow dags test {dag_id}`. Ask for the command and its output. For unattended runs, add a `Stop` hook that ends with `exit 2` on failure: a plain `exit 1` counts as a broken hook and lets Claude finish anyway.
   - **Sources:** [Anthropic best practices](https://code.claude.com/docs/en/best-practices.md), [Claude Code team playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/), [Simon Willison on red/green TDD](https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/), [Addy Osmani](https://addyosmani.com/blog/ai-coding-workflow/).
3. **Keep CLAUDE.md or AGENTS.md short and hand-written, use it as a map, and move procedures into skills.** All four lists name this.
   - **Why:** it loads into every session. An ETH Zurich study found AI-generated files cut success about 3% and raised cost over 20%. OpenAI’s Codex team kept theirs to about 100 lines as a map into a `docs/` folder after a large file made the agent worse. A skill costs only its name and description until a task needs it.
   - **What to do:** keep commands, gotchas and decisions not visible in the code. Point to longer docs instead of pasting them. Move procedures such as DAG scaffolding into `.claude/skills/`. Keep `AGENTS.md` as the source and make CLAUDE.md a line that imports it (`@AGENTS.md`); OpenCode reads `AGENTS.md` first. Run `/doctor prompt-audit` after model changes.
   - **Sources:** [ETH Zurich study](https://arxiv.org/html/2602.11988v1), [OpenAI, harness engineering](https://openai.com/index/harness-engineering/) (Feb 11, 2026), [HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md), [Anthropic, steering Claude Code](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more), [OpenCode rules](https://opencode.ai/en/docs/rules).
4. **Deny irreversible actions, prune old allow rules, and test every hook both ways.**
   - **Why:** a deny rule is checked before auto mode’s classifier ever sees the call. Old “don’t ask again” approvals pile up as allow rules, and `Bash(git push *)` also allows `git push --force`. A CLAUDE.md line is guidance; a hook runs every time.
   - **What to do:** deny `.env` and key files, `git * --hard*`, `gh pr merge *` and production deploy commands. Move `git push` to `ask`. Review `/permissions` for broad allow rules. Add hooks with `onFailure: "block"` and test each by piping in sample input: a dangerous command must exit 2, a safe lookalike 0.
   - **Sources:** [Claude Code team playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/), [Anthropic best practices](https://code.claude.com/docs/en/best-practices.md), [Claude Code changelog](https://code.claude.com/docs/en/changelog), [Claude Code Safety, chapter 5](https://leanpub.com/read/claude-code-safety/chapter-5--why-a-written-rule-is-not-a-control-point-and-a-hook-is).
5. **Sandbox commands, keep secrets out of reach, and never mix private data, untrusted content and outside access in one session.**
   - **Why:** deny rules see only command text, so a dependency can still open `.env` at runtime; the sandbox limits that at the OS level, though Anthropic says it isn’t a full security boundary. An agent that holds your data, reads attacker text and can send messages can be tricked into leaking.
   - **What to do:** turn on `/sandbox` and check that a repo’s `.claude/settings.json` hasn’t loosened it. Run web research in a separate session from private code. Use `bypassPermissions` only in a throwaway container.
   - **Sources:** [Simon Willison, lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), [martinfowler.com](https://martinfowler.com/articles/agentic-ai-security.html), [Claude Code team playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/), [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html).
6. **Vet every skill, plugin and MCP server before installing, and keep the list short.** New, from agent 1, merged with my old MCP item.
   - **Why:** on Dec 21, JFrog and Corgea reported about 5,000 fake skills on skills.sh that dropped a Windows password stealer, aimed at Claude Code, OpenCode and others. Their install counts were faked to top the rankings. Each MCP server also adds tool definitions to every turn; Red Hat measured about 15,000 tokens a turn with 38 tools.
   - **What to do:** read `SKILL.md` and any bundled scripts before installing; don’t trust rankings or install counts. Prefer skills you wrote or got from known authors. Keep an allowlist of MCP servers, turn off unused ones in `/mcp`, and use CLIs like `gh` and `snow` where they cover the job.
   - **Sources:** [Corgea](https://corgea.com/research/leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-december-2026), [JFrog via Safe to Ship](https://www.safet2ship.com/news/2026-12-21-skills-sh-fake-ai-agent-skills-leaderboardcoup-windows-infostealer-jfrog/), [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html), [Red Hat](https://next.redhat.com/2026/04/23/how-sandboxed-python-reduces-tool-schema-overhead-in-ai-agents/).
7. **Write the spec and acceptance tests first, then build in a fresh session.**
   - **Why:** most misses come from building something other than what you pictured. A written spec is your Gather, Review, Prioritize gate applied to code.
   - **What to do:** prompt “interview me until you could write the spec, then write it to SPEC.md”. Approve it, have the agent write failing acceptance tests, run `/clear`, then build in small commits.
   - **Sources:** [Anthropic best practices](https://code.claude.com/docs/en/best-practices.md), [Claude Code team playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/), [Addy Osmani](https://addyosmani.com/blog/ai-coding-workflow/).
8. **Review the whole diff with a reviewer that didn’t write it, keep the merge for yourself, and measure.**
   - **Why:** Anthropic found agents “reliably skew positive when grading their own work”. OWASP lists deleted tests, weakened assertions, made-up packages and CI changes as common in agent diffs. METR’s 2025 trial found developers 19% slower while feeling 20% faster.
   - **What to do:** use a read-only reviewer agent or `/code-review` against SPEC.md. Check every deleted or weakened test, every new package, and any CI or build file change. Log each task’s time and rework for a month.
   - **Sources:** [Anthropic, harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps), [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html), [METR](https://metr.org/blog/2026-02-24-uplift-update/), [Latent Space on the review bottleneck](https://latent.space/p/top-5-ai-dev-trends-2026/).
9. **Clear the context between tasks, and restart after two failed corrections.**
   - **Why:** every model gets less reliable as input grows. Chroma found focused prompts of about 300 tokens beat full ones of about 113,000 across 18 models.
   - **What to do:** `/clear` between unrelated tasks; after two failed corrections, `/clear` and write one better prompt. Use `/compact` with a focus and `claude -w {name}` worktrees for parallel work.
   - **Sources:** [Anthropic best practices](https://code.claude.com/docs/en/best-practices.md), [Chroma, Context Rot](https://www.trychroma.com/research/context-rot).
10. **Do a monthly tune-up, and keep your setup in git with a stable and a test version.**
   - **Why:** advice and models change monthly. GitHub deprecated six Copilot models on Dec 14 and 18. Claude Code’s default became Opus 5.6 at medium effort on Dec 21, and its advisor feature turns off Jan 5, 2027.
   - **What to do:** each month, skim the changelogs, prune allow rules and connectors, set `/effort` deliberately, and rerun your pass/fail eval cases after any model change. Keep settings, agents and skills in git, and try changes on a test copy before your main setup.
   - **Sources:** [Claude Code changelog](https://code.claude.com/docs/en/changelog), [Claude Code team playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/), [GitHub Changelog](https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026), [Hamel Husain’s evals skills](https://hamel.dev/blog/posts/evals-skills/).

Merged since the first version: “package procedures as skills” now sits in item 3, and “keep MCP servers few” in item 6. Left out from the other lists: review risk lanes for teams (agent 2), and splitting IDE from CLI agents (agent 3).

## Dated items

- **Jan 5, 2027:** Claude Code’s experimental advisor turns off by default on Anthropic’s own API and apps. If you use it, ask Claude for a subagent on a stronger model instead ([Claude changelog](https://claude.com/changelog/claude-code-advisor-turns-off-by-default), Dec 21).
- **Fake skills from Dec 21:** JFrog says the payload runs only on Windows, or WSL with a Windows drive mounted. If you installed any skill from skills.sh since Nov 28, check its folder for `node_modules` and steps that run on install, and on a Windows machine look for `dxgibudget.exe` under `%LOCALAPPDATA%` ([Corgea](https://corgea.com/research/leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-december-2026)).

## Sources

Every page below was opened and read between Dec 28 and 29, 2026. Each pick above rests on at least two sources that don’t share an owner; official docs count as one.

- Official: [Claude Code best practices](https://code.claude.com/docs/en/best-practices.md), [Claude Code changelog](https://code.claude.com/docs/en/changelog) (through 2.1.358, Dec 24, 2026), [OpenCode rules](https://opencode.ai/en/docs/rules), [Anthropic, Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) (Nov 4, 2025), [Agent Skills](https://agentskills.io/home.md)
- Release trackers: [AgentVera](https://agentvera.dev/en/agent-changelog/) (Dec 28, 2026), [AI Parabellum, Dec 21 to 27](https://aiparabellum.com/whats-new-in-claude-code-dec-21-27/)
- Practitioners: [Simon Willison’s Weblog](https://simonwillison.net/), [newsletters](https://simonwillison.net/newsletters/), [Agentic Engineering Patterns](https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/), [lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), [Agent Skills note](https://simonwillison.net/2025/dec/19/agent-skills), [evals FAQ note](https://simonwillison.net/2025/Jul/3/faqs-about-ai-evals/), [Mollick tag](https://simonwillison.net/tags/ethan-mollick/), [Artificial Analysis tag](https://simonwillison.net/tags/artificial-analysis/); [Addy Osmani, My LLM coding workflow going into 2026](https://addyosmani.com/blog/ai-coding-workflow/) (Jan 4, 2026); [HumanLayer, Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) (Nov 25, 2025); [Hamel Husain and Shreya Shankar, evals FAQ](https://hamel.dev/blog/posts/evals-faq/) (updated Nov 28, 2026); [Claude Code Safety, chapter 5](https://leanpub.com/read/claude-code-safety/chapter-5--why-a-written-rule-is-not-a-control-point-and-a-hook-is); [martinfowler.com, Agentic AI and Security](https://martinfowler.com/articles/agentic-ai-security.html) (Oct 28, 2025); [Red Hat, code execution with MCP](https://next.redhat.com/2026/04/23/how-sandboxed-python-reduces-tool-schema-overhead-in-ai-agents/) (Apr 23, 2026)
- Research: [ETH Zurich, Evaluating AGENTS.md](https://arxiv.org/html/2602.11988v1) (Feb 2026); [Chroma, Context Rot](https://www.trychroma.com/research/context-rot) (Jul 14, 2025); [METR 2025 trial](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) and [2026 update](https://metr.org/blog/2026-02-24-uplift-update/); [DORA 2025](https://blog.google/technology/developers/dora-report-2025/) (Sep 23, 2025)
- Newsletter roundups: [daily.dev](https://daily.dev/blog/best-ai-engineering-newsletters-2026/) (updated Nov 12, 2026), [The CTO Club](https://thectoclub.com/software-development/ai-newsletters-for-developers/) (Aug 28, 2026), [FOMA](https://www.foma.news/p/best-ai-newsletters-2026) (Oct 2026, written by a newsletter publisher), [crosswalk.to](https://crosswalk.to/topics/ai-coding) (Dec 2026)
- Other: [Latent Space about](https://www.latent.space/about), [One Useful Thing](https://www.oneusefulthing.org/), [Just Being Resourceful](https://justbeingresourceful.com/2026/08/18/this-ai-guide-will-change-how-you-use-chatgpt-or-claude-ethan-mollick-july-2026/), [The Pragmatic Engineer, Addy Osmani interview](https://newsletter.pragmaticengineer.com/p/from-chrome-devtools-to-ai-engineering), [dev.to, choosing a model](https://dev.to/im-shafiqurehman/how-to-choose-the-right-ai-model-for-the-right-job-i1n), [IBM on METR](https://www.ibm.com/think/news/does-ai-make-coding-faster-metr-study), [TechCrunch on METR](https://techcrunch.com/2025/07/11/ai-coding-tools-may-not-speed-up-every-developer-study-shows)
- Added Dec 29 while checking the other inputs: [Claude Code team playbook](https://claude.dev/blog/rethinking-claude-code-best-practices/) (Dec 16, 2026), [Claude Code data usage](https://code.claude.com/docs/en/data-usage), [subagents](https://code.claude.com/docs/en/sub-agents), [settings reference](https://code.claude.com/docs/en/settings-reference), [advisor change](https://claude.com/changelog/claude-code-advisor-turns-off-by-default) (Dec 21, 2026), [OWASP Secure Coding with AI](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html), [AWS Security Blog](https://aws.amazon.com/blogs/security/balancing-speed-and-safety-a-control-framework-for-ai-coding-agents/) (Jul 30, 2026), [Infosecurity Magazine](https://infosecurity-magazine.com/news/owasp-agentic-ai-security-guidance), [Corgea](https://corgea.com/research/leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-december-2026) and [Safe to Ship](https://www.safet2ship.com/news/2026-12-21-skills-sh-fake-ai-agent-skills-leaderboardcoup-windows-infostealer-jfrog/) (Dec 21, 2026), [GitHub Changelog](https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026), [OpenAI, harness engineering](https://openai.com/index/harness-engineering/) (Feb 11, 2026), [Anthropic, harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps) (Mar 24, 2026), [Anthropic, steering Claude Code](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more) (Jun 18, 2026), [Hamel Husain, evals skills](https://hamel.dev/blog/posts/evals-skills/), [MCP 2026-07-28 spec](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [Latent Space, Top 5 AI dev trends](https://latent.space/p/top-5-ai-dev-trends-2026/) (Dec 17, 2026), [DEV write-up of the Harvard study](https://dev.to/gowish/ai-layoffs-tech-grifters-and-the-new-era-of-code-review-2342)

Not checked: the price of Latent Space Pro, and whether The Neuron and Import AI have paid tiers. Not opened: Codex’s own docs (where the 32 KiB limit might live), Epoch AI, Home Assistant’s release notes, and the Harvard paper itself.

## Source

- Type: article
- URL: n/a
- Author: n/a
- Published: 2026-12-29
