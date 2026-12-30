---
id: "article_89de69be"
title: "Reddit saves ranked with MoSCoW: AI and coding-agent items (Dec 30, 2026)"
source_type: "article"
source_url: ""
author: ""
published: "2026-12-30"
ingested: "2026-12-30"
category: "tools"
tags: [claude-code, ai-agents, workflow-setup, github-repos]
summary: "This document lists top Reddit posts about AI and coding agents from December 2026. It highlights GitHub repositories, workflows, and tools for Claude Code. The content includes setup guides, model routing techniques, and memory management strategies."
ste100_status: "simplified"
ste100_model: "gemini-3.5-flash-lite"
---

## Summary

This document lists top Reddit posts about AI and coding agents from December 2026. It highlights GitHub repositories, workflows, and tools for Claude Code. The content includes setup guides, model routing techniques, and memory management strategies.

## Key Takeaways

- Install Anthropic's claude-code-playground and official plugins to improve your setup.
- Use Obsidian skills with Claude Code to write valid wikilinks and properties.
- Adopt the Spotify Method or opusplan mode to lower Claude Code token costs.
- Run git commands to analyze unfamiliar codebases before you read them.

## Techniques / Prompts Extracted

- Most-changed files: git log --format=format: --name-only --since="1 year ago" | sort | uniq -c | sort -nr | head -20
- Top contributors: git shortlog -sn --no-merges
- Bug clusters: git log -i -E --grep="fix|bug|broken" --name-only --format='' | sort | uniq -c | sort -nr | head -20
- Activity by month: git log --format='%ad' --date=format:'%Y-%m' | sort | uniq -c
- Firefighting: git log --oneline --since="1 year ago" | grep -iE 'revert|hotfix|emergency|rollback'

## Full Content

# Reddit saves ranked with MoSCoW: AI and coding-agent items (Dec 30, 2026)

> [!note]
> Source: a ranked export of saved Reddit posts, refreshed Dec 30, 2026. Only the AI and
> coding-agent items rated Must, Should or Could are here. Items on other topics,
> items rated Won't, and personal notes were left out because this repo is public.
> Star counts, savings figures and commit dates are claims from the posts or the export.

## Must

### Anthropic's own team put their Claude Code setups on GitHub. 7 free repos to load before you type a word

- Resource: [anthropics/claude-code-playground](https://github.com/anthropics/claude-code-playground) · Discussion: [Reddit post](https://www.reddit.com/r/SATNA_PROJECT/comments/1yjh5tz/anthropics_own_team_put_their_claude_code_setups/)
- Theme: Claude Code workflow & setup. Posted: 2026-12-12
- Roundup of seven Anthropic-published repos: claude-code-playground (DevRel's real hooks, CLAUDE.md and settings.json), anthropics/skills (208k★), claude-plugins-official (50k★, includes claude-md-management) and more. All verified live and active this month.
- Key takeaway: Install claude-plugins-official's claude-md-management and diff your settings.json/hooks against claude-code-playground.
- Prerequisites: Claude Code installed; git
1. Clone it: `git clone https://github.com/anthropics/claude-code-playground.git` into ~/projects.
2. Open each entry's folder and follow its own "Run it" README section. Nothing is installed at the repo root.
3. Compare the entries' hooks, CLAUDE.md and settings.json with yours in ~/.claude and your project.
4. For installable plugins, use the companion repo anthropics/claude-plugins-official (add it with `claude plugin marketplace add anthropics/claude-plugins-official`).
- Effort: 45–90 min
- Caveat: The README says it is a playground, not an official product: provided as-is, with no guarantee entries still work.

### Claude How To: Master Claude Code in a Weekend (42k stars)

- Resource: [luongnv89/claude-howto](https://github.com/luongnv89/claude-howto) · Discussion: [Reddit post](https://www.reddit.com/r/BestGitHubRepos/comments/1xcbe7h/claude_how_to_master_claude_code_in_a_weekend_42k/)
- Theme: Claude Code workflow & setup. Posted: 2026-10-22
- luongnv89/claude-howto (48k★, pushed Dec 12): 10 tutorial modules from slash commands to agent teams, with copy-paste CLAUDE.md, hook, MCP and subagent templates and in-tool quizzes.
- Key takeaway: Run the self-assessment and only do the modules you score low on (hooks, agent teams, plugins).
- Prerequisites: Claude Code 2.1+ (guide synced to v2.1.346)
1. Clone: `git clone https://github.com/luongnv89/claude-howto.git` into ~/projects.
2. Start with the "Get Started in 15 Minutes" section.
3. Install a sample skill: `cp -r 03-skills/code-review-specialist ~/.claude/skills/`.
4. Then follow the learning path to add hooks, subagents, MCP and plugins over a weekend.
- Effort: 15 min to start; 11–13 h for the full path
- Caveat: Free (MIT). Skip modules you already know; use /self-assessment to choose.

### Obsidian’s CEO published skills for AI agents. Here are 6 free repos to check before building your vault setup from scratch.

- Resource: [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) · Discussion: [Reddit post](https://www.reddit.com/r/SATNA_PROJECT/comments/1xte8sk/obsidians_ceo_published_skills_for_ai_agents_here/)
- Theme: Obsidian & second brain. Posted: 2026-11-11
- kepano's obsidian-skills (58.8k★, pushed today) teaches agents Obsidian Markdown, Bases, JSON Canvas and the CLI; the post adds defuddle, obsidian-clipper, clipper-templates and importer.
- Key takeaway: Install obsidian-skills in Claude Code and point it at your vault so it writes valid wikilinks, properties and Bases.
- Prerequisites: Claude Code CLI; Obsidian vault
1. In Terminal run `claude plugin marketplace add obsidianmd/obsidian-skills`, then `claude plugin install obsidian@obsidian-skills`.
2. Or inside a session: `/plugin marketplace add obsidianmd/obsidian-skills` then `/plugin install obsidian@obsidian-skills`.
3. Open Claude Code in your vault folder and ask it to tidy links or build a Base.
4. Update later with `claude plugin update obsidian@obsidian-skills`.
- Effort: 5 min
- Caveat: The repo moved from kepano/ to obsidianmd/; the link uses the current name.

### Anthropic published a guide on building always-on agents (Nov 13). It breaks them into 5 parts: inbox, timers, memory, permissions, outbox

- Resource: [claude.com](https://claude.com/resources/articles/building-always-on-agents) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeAI/comments/1xxdzcf/anthropic_published_a_guide_on_building_alwayson/)
- Theme: Agent harnesses & orchestration. Posted: 2026-11-16
- Recap of Anthropic's Nov 13 'Building always-on agents' design guide: five building blocks (event inbox, timers, memory, permissions, outbox) for agents that sleep and wake on runs.
- Key takeaway: Map your own agent/routine setup onto the five blocks and fix the weakest (usually memory or outbox).
- Prerequisites: None to read; building needs the Messages API, Agent SDK or Claude Managed Agents (beta)
1. Read the guide (~14 min).
2. List your own agents/routines and mark which of the five primitives each has.
3. Fix the weakest one, usually memory or the outbox.
4. If you build one, choose custom build (API/SDK) or Managed Agents, as the guide describes at the end.
- Effort: 20 min read; build time varies
- Caveat: A design guide, not a product. Top comments note much of it resembles cron plus a queue.

### CLAUDE + OBSIDIAN + KARPATHY’S LLM WIKI = A WIKI THAT MAINTAINS ITSELF

- Resource: [joshpocock/karpathy-obsidian-vault](https://github.com/joshpocock/karpathy-obsidian-vault) · Discussion: [Reddit post](https://www.reddit.com/r/SATNA_PROJECT/comments/1wni0v4/claude_obsidian_karpathys_llm_wiki_a_wiki_that/)
- Theme: Obsidian & second brain. Posted: 2026-09-22
- A Claude + Obsidian implementation of Karpathy's 'LLM wiki': CLAUDE.md as schema, sources in, a cross-linked, cited Markdown wiki out, plus a maintenance loop.
- Key takeaway: Pair it with obsidian-skills and run the maintenance loop on one research topic first.
- Prerequisites: Obsidian; Claude Code
1. Download the template ZIP from the repo and unzip it anywhere (e.g. ~/Documents).
2. In Obsidian choose "Open folder as vault" and pick it.
3. Open a terminal in the folder and run `claude`.
4. Drop a source into `raw/` and type `compile`.
5. Use `lint` later to find contradictions, gaps and orphan pages.
- Effort: 15 min setup
- Caveat: This is a community template (61★), not from the Reddit post itself; the post's Karpathy gist link is dead. Works well up to ~500 articles.

## Should

### I turned Boris Cherny's new Dec 23 Claude Code workflow into one /claude-ready setup skill instead of a 200-line CLAUDE.md (open-source repo)

- Resource: [shifulegend/claude-ready](https://github.com/shifulegend/claude-ready) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeCode/comments/1ysxfjw/i_turned_boris_chernys_new_dec_23_claude_code/)
- Theme: Claude Code workflow & setup. Posted: 2026-12-24
- Updated version of the /claude-ready setup skill (shifulegend/claude-ready, 321 stars, pushed Dec 28), now matched to Boris Cherny's Dec 23 Claude Code workflow: most work in Projects and cloud sessions, Auto Mode on, a short CLAUDE.md, principles in separate docs/ files, and a verify skill. It audits a repo read-only first, then writes a CLAUDE.md under 80 lines, path-scoped rules, and permission guardrails.
- Key takeaway: Run /claude-ready in one active project in ~/projects, review the audit, and compare the generated CLAUDE.md with what you have.
- Prerequisites: Claude Code CLI, git, Bash and jq; A project folder to audit
1. Clone it: git clone [https://github.com/shifulegend/claude-ready.git](https://github.com/shifulegend/claude-ready.git) into ~/projects.
2. Install for all repos: cd claude-ready && bash scripts/install.sh --global
3. Open Claude Code inside a project, e.g. cd ~/projects/{project} && claude, and run /claude-ready.
4. Review the read-only audit (manifests, CLAUDE.md length, verify commands, sensitive paths, MCP servers).
5. Answer its 3 to 5 questions in one reply to approve or adjust the rules, hooks and protected paths.
6. Let it merge the approved config, then run /context all and /doctor prompt-audit to check the result. Optionally finish with /auto-mode-setup and /verify as the playbook suggests.
- Effort: 20-40 min per repo
- Caveat: It overlaps Claude Code's built-in /init and the official claude-md-management plugin. Review the diff before letting it merge, and commit first so you can roll back.

### NotebookLM has an official MCP server now. I let Claude build a notebook with it (no code, free plan)

- Resource: [omidsaffari.com](https://omidsaffari.com/blog/notebooklm-mcp) · Discussion: [Reddit post](https://www.reddit.com/r/notebooklm/comments/1y84jgr/notebooklm_has_an_official_mcp_server_now_i_let/)
- Theme: MCP & agent integrations. Posted: 2026-11-29
- Google's official NotebookLM MCP (public preview) let Claude create a notebook and add 16 web sources. It can't yet query notebooks or make Audio Overviews.
- Key takeaway: Connect it to Claude Code for research-to-notebook handoff, and use the unofficial one only if you need Q&A.
- Prerequisites: Personal Google account that has signed in to Gemini Notebook (Workspace not supported); Google Cloud project and gcloud CLI; Claude Code
1. `export PROJECT_ID="YOUR_PROJECT_ID"` and `gcloud services enable notebook.googleapis.com --project="$PROJECT_ID"`.
2. `gcloud auth application-default login --scopes="https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/notebook"`, then `export ACCESS_TOKEN=$(gcloud auth application-default print-access-token)`.
3. `claude mcp add gemini-notebook-api --transport http https://notebook.googleapis.com/mcp --header "Authorization: Bearer $ACCESS_TOKEN" --header "x-goog-user-project: $PROJECT_ID"`.
4. Ask "List the notebooks I own" to test.
- Effort: 30–45 min
- Caveat: Public preview. The token expires after one hour and must be refreshed. Can't yet answer questions from a notebook.

### 20 GitHub tools for Claude Code worth bookmarking — start with 3, not all 20

- Resource: [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) · Discussion: [Reddit post](https://www.reddit.com/r/SATNA_PROJECT/comments/1xg64ff/20_github_tools_for_claude_code_worth_bookmarking/)
- Theme: GitHub repo roundups. Posted: 2026-10-26
- 20 Claude Code tools grouped by problem (memory, context efficiency, planning), e.g. claude-mem (123k★), planning-with-files (28k★), everything-claude-code (323k★), all pushed this week.
- Key takeaway: Pick at most one memory and one context-efficiency tool, as the post advises.
- Prerequisites: Node/npx; Claude Code
1. Open the Reddit post and pick one tool for memory, one for context and one for planning.
2. For claude-mem run `npx claude-mem install`; the installer finds your agents and asks which to set up.
3. Work normally; the next session in a project starts with memory from the first.
- Effort: 15 min per tool
- Caveat: Install one at a time. Cloud Sync has a free 30-day trial.

### Cut your Claude Code cost by 90% using the Spotify Method

- Resource: [spotify/portal-ai-plugins](https://github.com/spotify/portal-ai-plugins) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeAI/comments/1wbmcgw/cut_your_claude_code_cost_by_90_using_the_spotify/)
- Theme: Model routing & token cost. Posted: 2026-09-09
- Spotify's portal-ai-plugins: the 'shunt' plugin delegates token-heavy reads to a cheaper model via the Portal CLI, claiming up to 90% lower Claude Code cost.
- Key takeaway: Install portal + shunt on one repo and compare /usage for a week.
- Prerequisites: Claude Code; Spotify Portal access for the Portal workflows
1. `claude plugin marketplace add spotify/portal-ai-plugins`
2. `claude plugin install portal@portal`
3. `claude plugin install shunt@portal` (the token-saving delegation).
4. Start a new session and run `/portal:setup`.
- Effort: 15–20 min
- Caveat: The 90% figure is the post's claim; measure with /usage. Portal itself targets Spotify's software catalog.

### Claude Code has an opusplan mode: Opus plans, Sonnet builds. Here’s the setup.

- Resource: [code.claude.com](https://code.claude.com/docs/en/model-config) · Discussion: [Reddit post](https://www.reddit.com/r/SATNA_PROJECT/comments/1x50yo9/claude_code_has_an_opusplan_mode_opus_plans/)
- Theme: Model routing & token cost. Posted: 2026-10-13
- `claude --model opusplan` uses Opus in Plan Mode and Sonnet for execution. It's documented behavior and still a supported alias (Opus 5.5 / Sonnet 5.5 as of Nov 2026).
- Key takeaway: Make opusplan your default model for feature work.
- Prerequisites: Claude Code
1. Start with `claude --model opusplan`, or switch inside a session with `/model opusplan`.
2. Enter plan mode and let Opus design the change, then approve to let Sonnet execute.
3. To keep it, set the model in settings or via the /model picker.
- Effort: 2 min
- Caveat: Only differs when you use plan mode.

### I built a free, local chat room so Claude Code can coordinate with Codex, Gemini, and Cursor without me playing human copy-paste (MIT)

- Resource: [utazora/utazora (formerly agent-hub)](https://github.com/utazora/utazora) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeAI/comments/1yez16v/i_built_a_free_local_chat_room_so_claude_code_can/)
- Theme: Agent harnesses & orchestration. Posted: 2026-12-07
- agent-hub (236★, pushed today): a local 127.0.0.1 chat room where Claude Code, Codex, Gemini and Cursor post findings and coordinate file ownership.
- Key takeaway: Use it when you run Claude Code and Codex on the same repo.
- Prerequisites: Node.js 22.13+ (24 recommended) or Homebrew; Git
1. Homebrew: `brew install ichikuruma22-star/tap/agent-hub`, then `agent-hub start --open`.
2. Or: `git clone https://github.com/ichikuruma22-star/agent-hub.git`, `cd agent-hub`, `node --no-warnings cli.mjs start --open`.
3. Preview config changes with `node --no-warnings cli.mjs setup --dry-run`, then run `node --no-warnings cli.mjs setup` (optionally `--client claude,codex,cursor`).
4. In the app choose Connect Apps and pick your tools.
- Effort: 20 min
- Caveat: Setup edits client config files (it backs them up first). Local only.

### Made Opus the principal dev and DeepSeek its team. 63% fewer Opus tokens

- Resource: [muaaz9329/cheap-ag](https://github.com/muaaz9329/cheap-ag) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeCoding/comments/1xjr68j/made_opus_the_principal_dev_and_deepseek_its_team/)
- Theme: Model routing & token cost. Posted: 2026-10-30
- cheap-ag (351★, active): Opus plans and reviews while DeepSeek handles file reads, boilerplate and test reruns; the author reports 63% fewer Opus tokens.
- Key takeaway: Try it when you hit weekly Opus limits.
- Prerequisites: Node 20+; Claude Code; API key for a cheaper provider (e.g. OpenRouter, DeepSeek) or Ollama locally
1. Paste the README's "Let agent install" prompt into Claude Code; it asks which provider and models.
2. Run `npx cheap-agent login --preset {provider}` yourself in Terminal and type the API key there.
3. Check `claude mcp list` shows cheapag.
- Effort: 20–30 min
- Caveat: Hosted providers bill per token; never paste API keys into chat.

### I took apart Claude Code, OpenCode and Pi, then turned what I learned into a free course on harness engineering

- Resource: [itsdecodingai/building-a-coding-agent-from-scratch-course](https://github.com/itsdecodingai/building-a-coding-agent-from-scratch-course) · Discussion: [Reddit post](https://www.reddit.com/r/LLMDevs/comments/1xe3vbw/i_took_apart_claude_code_opencode_and_pi_then/)
- Theme: Learning & courses. Posted: 2026-10-24
- Free course (1.4k★) on harness engineering from tearing down Claude Code, OpenCode and Pi; build a coding agent from scratch.
- Key takeaway: Work through the agent-loop and tools lessons.
- Prerequisites: git, make, uv; An LLM API key (Gemini, OpenRouter or Modal)
1. `git clone https://github.com/decodingai-magazine/building-a-coding-agent-from-scratch-course.git` (redirects to itsdecodingai/).
2. `cd building-a-coding-agent-from-scratch-course && make install`.
3. `cp .env.example .env` and set your LLM API key.
4. `uv run decode`, then type `/demo-` and pick a demo.
5. Work through the 8 lessons.
- Effort: 5 min demo; several hours for the course
- Caveat: API usage costs money.

### Comment on: The Git Commands I Run Before Reading Any Code

- Discussion: [Reddit post](https://www.reddit.com/r/webdev/comments/1ugpfhe/the_git_commands_i_run_before_reading_any_code/ou2x483/)
- Theme: Dev tools. Posted: 2026-06-27
- A comment listing git one-liners to run before reading an unfamiliar codebase: files that change most, top contributors, where bug fixes cluster, monthly commit activity, and revert/hotfix frequency.
- Key takeaway: Run the 'what changes the most' and 'where bugs cluster' commands in one of your repos.
- Prerequisites: git, and a cloned repository
1. cd into the repo.
2. Most-changed files: git log --format=format: --name-only --since="1 year ago" | sort | uniq -c | sort -nr | head -20
3. Top contributors: git shortlog -sn --no-merges
4. Bug clusters: git log -i -E --grep="fix|bug|broken" --name-only --format='' | sort | uniq -c | sort -nr | head -20
5. Activity by month: git log --format='%ad' --date=format:'%Y-%m' | sort | uniq -c
6. Firefighting: git log --oneline --since="1 year ago" | grep -iE 'revert|hotfix|emergency|rollback'
- Effort: 5 min
- Caveat: Counts include renamed files separately; treat them as a rough guide.

### Claude transcript search tool works better than agentic memory systems: the bitter lesson

- Resource: [chad-loder/tx-rs](https://github.com/chad-loder/tx-rs) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeCode/comments/1yhpsy9/claude_transcript_search_tool_works_better_than/)
- Theme: Agent memory & context. Posted: 2026-12-10
- tx-rs (active): a CLI that lets Claude search its own session transcripts ('tx said decided'), which the author found beat memory systems.
- Key takeaway: Raise the transcript retention setting, then try tx.
- Prerequisites: Homebrew
1. `brew install chad-loder/tap/tx`.
2. Add the README's "Past decisions" paragraph to ~/.claude/CLAUDE.md so Claude runs `tx` before re-deriving decisions.
3. Try `tx heard {word}` or `tx said {word}`.
- Effort: 10 min
- Caveat: Claude Code deletes transcripts older than 30 days by default.

### sleepy token: My Claude limit kept resetting unused, so now Claude builds the ideas from my notes while I sleep

- Resource: [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · Discussion: [Reddit post](https://www.reddit.com/r/claudeskills/comments/1yg18pv/sleepy_token_my_claude_limit_kept_resetting/)
- Theme: Model routing & token cost. Posted: 2026-12-08
- sleepytoken (1.5k★, active): one command before bed has Claude build ideas from your notes and TODOs until your limit runs out.
- Key takeaway: Point it at your Obsidian ideas folder on a light-usage week.
- Prerequisites: Homebrew (or npm/cargo); Claude Code or another supported agent
1. `brew install sleepytoken`.
2. `sleepytoken status` to see agents and remaining usage.
3. `sleepytoken ideas` to see what it would pick.
4. `sleepytoken run --until 07:30` before bed.
- Effort: 15 min
- Caveat: Runs agents unattended; review what it built. Watch for fake crypto tokens using the name.

### Matt Pocock's Claude Code habits: 5 takeaways about the human, not the AI agent

- Resource: [mattpocock/skills](https://github.com/mattpocock/skills) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeAI/comments/1xat7xn/matt_pococks_claude_code_habits_5_takeaways_about/)
- Theme: Claude Code workflow & setup. Posted: 2026-10-20
- Five human-side habits from Matt Pocock's Claude Code setup: actually answer /grill-me, learn to brake before accelerating, keep agents small.
- Key takeaway: Adopt /grill-me before big features.
- Prerequisites: Claude Code
1. `claude plugin install mattpocock-skills@claude-plugins-official`.
2. Run /grill-me before a big feature and actually answer the questions.
- Effort: 10 min
- Caveat: Pick one install method only.

### Hook is really one feature worth learning

- Resource: [code.claude.com](https://code.claude.com/docs/en/hooks) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeCode/comments/1vizi2d/hook_is_really_one_feature_worth_learning/)
- Theme: Claude Code workflow & setup. Posted: 2026-08-08
- Why hooks are the Claude Code feature worth learning: deterministic scripts that save tokens and enforce rules reliably.
- Key takeaway: Move one CLAUDE.md rule into a PreToolUse hook.
- Prerequisites: Claude Code
1. Read the hooks reference.
2. Add a hook in settings JSON: choose an event (e.g. PreToolUse), a matcher and a command.
3. Test with a harmless command first.
- Effort: 30–60 min
- Caveat: Hooks run shell commands; review them.

### One question I ask my coding agent before closing every session, and what it caught in 68 runs

- Resource: [LippInc/save-before-compact](https://github.com/LippInc/save-before-compact) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeCode/comments/1xjfize/one_question_i_ask_my_coding_agent_before_closing/)
- Theme: Claude Code workflow & setup. Posted: 2026-10-30
- A /substantial hotkey that asks the agent what's worth saving before /clear, with save-before-compact and retro-skill repos (retro-skill active).
- Key takeaway: Add a pre-/clear 'anything worth saving?' command.
- Prerequisites: Claude Code
1. Copy the skill folder to `~/.claude/skills/save-before-compact/` so SKILL.md is there.
2. Run `/save-before-compact` before /clear.
3. Add the README's RESUME.md line to the project's CLAUDE.md.
4. Add RESUME.md and .claude/checkpoints/ to .gitignore.
- Effort: 5 min
- Caveat: Optional hooks are Windows-only PowerShell.

### librarian: a skill that teaches Claude to keep its memory notes in order

- Resource: [gesposito/agent-librarian](https://github.com/gesposito/agent-librarian) · Discussion: [Reddit post](https://www.reddit.com/r/claudeskills/comments/1yfeuqq/librarian_a_skill_that_teaches_claude_to_keep_its/)
- Theme: Agent memory & context. Posted: 2026-12-07
- librarian skill (agent-librarian, active): makes Claude dedupe, date and prune its auto-memory notes.
- Key takeaway: Install it if your memory folder has grown messy.
- Prerequisites: Bun
1. `bun install`, then `bun test`.
2. `bun bin/install.ts --dry-run`, then without --dry-run.
3. `librarian doctor`, `librarian scan`, `librarian audit`.
- Effort: 20 min
- Caveat: Small project (14★).

### I tested 12 AI memory systems across 1,800 tasks. A plain Markdown wiki still tied for first.

- Discussion: [Reddit post](https://www.reddit.com/r/AI_Agents/comments/1wjq4vh/i_tested_12_ai_memory_systems_across_1800_tasks_a/)
- Theme: Agent memory & context. Posted: 2026-09-18
- 1,800-task test of 12 memory systems with Claude Code agents: a plain Markdown wiki tied for first.
- Key takeaway: Keep memory as Markdown rather than adding a vector store.
- Prerequisites: None
1. Read the results.
2. Keep memory as Markdown in Obsidian unless you need more.
- Effort: 10 min read
- Caveat: Benchmark; nothing to install.

### How often do you actually run /insights?

- Resource: [code.claude.com](https://code.claude.com/docs/en/commands) · Discussion: [Reddit post](https://www.reddit.com/r/ClaudeAI/comments/1x6g720/how_often_do_you_actually_run_insights/)
- Theme: Claude Code workflow & setup. Posted: 2026-10-15
- Thread on the built-in /insights command, which writes an HTML report on how you use Claude Code and what to change.
- Key takeaway: Run /insights monthly.
- Prerequisites: Claude Code (local sessions)
1. In a local Claude Code session run `/insights`.
2. Read the HTML report it generates.
- Effort: 5 min
- Caveat: Not available in cloud sessions.

### Make your coding agent break your app before your users do (prompt)

- Discussion: [Reddit post](https://www.reddit.com/r/vibecoding/comments/1ycw8an/make_your_coding_agent_break_your_app_before_your/)
- Theme: Claude Code workflow & setup. Posted: 2026-12-04
- A pre-launch QA/security audit prompt: the agent attacks staging with test accounts, proves issues and fixes nothing until you approve a plan.
- Key takeaway: Save it as a /break-it command.
- Prerequisites: A staging URL and test accounts
1. Copy the prompt from the post.
2. Fill in staging URL and test account file.
3. Let the agent find and prove problems; approve fixes only after its plan.
- Effort: 10 min to set up
- Caveat: Only on staging with dummy data.

## Could

| Item | Theme | Link |
| --- | --- | --- |
| This GitHub's #1 Trending Tool Just Replaced Every Claude Code Workflow | Claude Code workflow & setup | https://github.com/affaan-m/ECC |
| Comment on: I accidentally built a thing that now runs almost everything I work on | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1wsfsp7/i_accidentally_built_a_thing_that_now_runs_almost/pcld677/ |
| I made a Claude Code mod that draws a live map of what the agent is doing | Claude Code workflow & setup | https://github.com/alexeyw/lot-map |
| Google Open Sources Harness2 for Self Improving AI Agents | Agent harnesses & orchestration | https://github.com/google-research/harness2 |
| 198 design systems, ready to drop into Claude Design (open source, free) | Claude Code workflow & setup | https://github.com/feimacode/open-design-agent-kit |
| Example of a real working loop orchestrator | Agent harnesses & orchestration | https://www.reddit.com/r/ClaudeAI/comments/1vnnpur/example_of_a_real_working_loop_orchestrator/ |
| Paste this Prompt in Opus 5.5 and reverse Engineer anything in minutes from internet | Model routing & token cost | https://www.reddit.com/r/SATNA_PROJECT/comments/1x7infe/paste_this_prompt_in_opus_55_and_reverse_engineer/ |
| I copied Muse's memory setup for my own Hermes agent and experienced significant improvement in results | Agent memory & context | https://mouse.dev/blog/muse-runtime-export/ |
| 500 AI Agents Projects: The most comprehensive collection of AI agent projects, use cases, and working implementations (40k stars) | Agent harnesses & orchestration | https://github.com/ashishpatel26/500-AI-Agents-Projects |
| What tool, app, or service have you built with Claude that actually helps you in your daily life? | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1y27etc/what_tool_app_or_service_have_you_built_with/ |
| AI Agents for Beginners: 18 Lessons to Get Started Building AI Agents (78k stars) | Agent harnesses & orchestration | https://github.com/microsoft/ai-agents-for-beginners |
| Harness Leaderboard Qwen 4 35b Update | Agent harnesses & orchestration | https://www.reddit.com/r/LocalLLaMA/comments/1ydstpg/harness_leaderboard_qwen_4_35b_update/ |
| WOW!, the project coordinator is fantastic. Its basically fixed the UI of Claude. | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1yf74ac/wow_the_project_coordinator_is_fantastic_its/ |
| TIL you can use an open source model as a subagent | Model routing & token cost | https://github.com/RohanAdwankar/ws-term |
| I turned 10 years of dashboard design into a Claude skill, so AI stops making generic UIs | Agent skills | https://github.com/masudurui/joy-dashboards-skill |
| Update: I rebuilt Ponytail, my "lazy senior dev" skill, from scratch. Ponytail 5 is out | Agent skills | https://github.com/DietrichGebert/ponytail |
| Anthropic uploaded 8+ hours of talks from "Code w/ Claude" SF — all 19 videos (free on YouTube) | Learning & courses | https://www.youtube.com/live/GMIWm5y90xA |
| What’s a good prompt to let Claude loose on when you got fair bit of weekly usage left? | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1yeeado/whats_a_good_prompt_to_let_claude_loose_on_when/ |
| Sketchy: a skill that makes Claude draw clean, interactive diagrams in the chat (free, open source) | Agent skills | https://github.com/ddkbs/sketchy |
| My Claude Code workflow after months of daily use | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeCode/comments/1vmey7d/my_claude_code_workflow_after_months_of_daily_use/ |
| my agent skills stack in 2026, actually copy-pasteable | Agent skills | https://github.com/ai-evals-course/evals-skills |
| Hermes Cheat Sheet 10/2026 | Agent harnesses & orchestration | https://x.com/HermesWatcher/status/2107221333323247933 |
| agentmemory: Your coding agent remembers everything. No more re-explaining. (29.4k stars) | Agent memory & context | https://github.com/rohitg00/agentmemory |
| Top 10 Skill Repos This Week (Nov 29, 2026) | Agent skills | https://www.reddit.com/r/SkillsForAgents/comments/1y8onyq/top_10_skill_repos_this_week_nov_29_2026/ |
| Why I left OpenCode for Pi, then came back for v2 | Agent harnesses & orchestration | https://www.reddit.com/r/opencodeCLI/comments/1xcgnpr/why_i_left_opencode_for_pi_then_came_back_for_v2/ |
| Fable 5.2 REVIEW Here is what's actually different and what to try first (cheaper, faster, way fewer blocks) | Model routing & token cost | https://www.reddit.com/r/ClaudeAI/comments/1xs2wdl/fable_52_review_here_is_whats_actually_different/ |
| I've used Claude Code every day for a year. This is the workflow I now start every project with | Claude Code workflow & setup | https://github.com/truongfelix/workflow |
| DeepSeek Harness is Insanely Good | Model routing & token cost | https://www.reddit.com/r/LocalLLaMA/comments/1vw10m3/deepseek_harness_is_insanely_good/ |
| Tried Opencode Go, Claude Code, and Codex, here's the best. | Agent harnesses & orchestration | https://www.reddit.com/r/opencode/comments/1x4fq0e/tried_opencode_go_claude_code_and_codex_heres_the/ |
| I built Procoder: a senior developer layer for AI coding agents — and it replaces Superpowers, Ponytail and Serena in my workflow | Agent skills | https://github.com/azrtydxb/procoder |
| The First and Last Plugin You Should Ever Install in a Claude Code Project: Quartermaster, the Plugin That Turns Your Claude Code into a Continuously Self-Improving Machine | Claude Code workflow & setup | https://github.com/Eigenwise/eigenwise-toolshed |
| How I got my Mac to read my Claude Code chats at night and extend my token usage by 1/3rd | Model routing & token cost | https://www.reddit.com/r/ClaudeAI/comments/1w06a7b/how_i_got_my_mac_to_read_my_claude_code_chats_at/ |
| My Claude Code kept rereading the same repo instead of preserving what it learned, so I built an open-source fix. 1,200 stars later, the new version used 90% less tokens than grep while still finding every expected symbol. | Model routing & token cost | https://github.com/mex-memory/mex |
| Duet is amazing but it feels like people don’t know how to use it - here’s how I’ve used it so far | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeDuet/comments/1y4j625/duet_is_amazing_but_it_feels_like_people_dont/ |
| A beginner-to-builder learning path through Claude's features (free resources included) | Claude Code workflow & setup | https://github.com/powerbibro/powerbibro |
| I built 1k+ free, good looking SVG diagram templates | Claude Code workflow & setup | https://svgdiagram.ai/templates |
| Bedtime tasks for Claude Code: /goal or /loop？ | Agent skills | https://www.reddit.com/r/claudeskills/comments/1wea0rj/bedtime_tasks_for_claude_code_goal_or_loop/ |
| What am I actually missing by using Claude Code instead of Hermes? | Agent harnesses & orchestration | https://www.reddit.com/r/hermesagent/comments/1wd35ow/what_am_i_actually_missing_by_using_claude_code/ |
| From SKILLS to AGENTS | Agent skills | https://www.reddit.com/r/claudeskills/comments/1wfakkd/from_skills_to_agents/ |
| Head Of Design At X's New Claude Skill Is Insane | Agent skills | https://www.youtube.com/watch?v=of628n5754g |
| I made an universal critical thinking skill | Agent skills | https://www.betaspacestudio.com/en/resources/universal-critical-thinking |
| Improved Model Routing: Hermes Advanced Delegation Plugin, Kanban & Auxiliary Models Tutorial | Model routing & token cost | https://www.youtube.com/watch?v=CtnwJp6MyUc |
| Is anyone using Claude for actual email triage — on a real work inbox, every day? | Claude Code workflow & setup | https://github.com/ldbumble/taskuary |
| Agent Dispatcher — Automatically routes tasks to the right role, skills, tools, and context (27 roles · 79 local skills · 31 external skills · 8 recipes · 19 MCP servers · 50 detection signals) | Agent skills | https://github.com/nahid-sparktales/agent-dispatcher |
| Build a modern LLM from scratch. Every line commented. Explained like we are five. | GitHub repo roundups | https://github.com/raiyanyahya/how-to-train-your-gpt |
| What files do you keep besides CLAUDE.md? | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1vdhjm3/what_files_do_you_keep_besides_claudemd/ |
| I built a way for Duet to hand work to my other agents (Muse, Grok Bot, ChatGPT, Gemini) and take work back | Agent harnesses & orchestration | https://vedettahq.com/ |
| Anthropic published an AI-native SDLC playbook. The interesting part isn't the six stages, it's what replaces line-by-line review | Claude Code workflow & setup | https://claude.com/blog/the-ai-native-sdlc-playbook |
| When to use Cowork vs Claude vs Claude Code | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1wh7isk/when_to_use_cowork_vs_claude_vs_claude_code/ |
| this my gold Claude.md instructions file | Claude Code workflow & setup | https://www.reddit.com/r/PromptEngineering/comments/1uozuko/this_my_gold_claudemd_instructions_file/ |
| How do I create a "master orchestrator" that knows all my projects in Claude Code? | Agent harnesses & orchestration | https://www.reddit.com/r/ClaudeAI/comments/1yn4d3d/how_do_i_create_a_master_orchestrator_that_knows/ |
| Comment on: Which single skill has been the biggest game changer for you? | Agent skills | https://github.com/danium/lateral-thinking |
| I replaced vector-search RAG with Markdown + Knowledge Graphs using Claude CLI. The results surprised me. | Agent memory & context | https://www.reddit.com/r/AI_Agents/comments/1xpjfau/i_replaced_vectorsearch_rag_with_markdown/ |
| Yes, Chef: Delegate Tasks to Local Models with Claude Code | Model routing & token cost | https://cascadia.to/blog/yes-chef-delegate-tasks-to-local-models-with-claude-and-codex |
| a month ago i posted my dashboard skill here. it just crossed 1,000 stars, so here's what changed (2.1) and where it still breaks | Agent skills | https://github.com/abdiraimov-otabek/dashboard-design-skill |
| Skill to convert any it book to interactive course like hyperskill | Agent skills | https://github.com/sebastianhaba/book-to-course-skill |
| What's the best optimization you've made to your setup? | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeAI/comments/1y7g415/whats_the_best_optimization_youve_made_to_your/ |
| I've just open sourced a tool I've built to act as a second brain | Agent memory & context | https://github.com/matthojo/athena |
| What orchestrator are you using? | Agent harnesses & orchestration | https://www.reddit.com/r/ClaudeCode/comments/1viwdnh/what_orchestrator_are_you_using/ |
| How to build a harness that actually improves your agent (based on 57 papers) | Agent harnesses & orchestration | https://www.reddit.com/r/AI_Agents/comments/1xjc4rc/how_to_build_a_harness_that_actually_improves/ |
| I built explain-change to walk me through a PR before review | Agent skills | https://github.com/aictrl-dev/skills |
| I turned 11 real-world editorial style guides into Agent Skills | Agent skills | https://github.com/Neeeophytee/agent-stylebooks |
| How DoorDash Reduced LLM Search Costs by 98% Without Losing Accuracy | Model routing & token cost | https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/ |
| Hermes Agent For Beginners: How To Run Local AI Agent Easily + Map Of Advanced Features | Agent harnesses & orchestration | https://www.youtube.com/watch?v=aUVC9BwoLPg |
| I adapted The Elements of Style to make Claude Code write in plain English | Claude Code workflow & setup | https://github.com/sdi2200262/elements-of-style-for-agents |
| Claude.md Governance templates | Agent skills | https://www.reddit.com/r/claudeskills/comments/1wkz4ck/claudemd_governance_templates/ |
| Claude as orchestrator, Deepseek as coder | Model routing & token cost | https://www.reddit.com/r/DeepSeek/comments/1yeu3zo/claude_as_orchestrator_deepseek_as_coder/ |
| How do you manage all your AI agent skills from one central location? Tired of .agents, .claude, .opencode copies everywhere. | Agent skills | https://www.reddit.com/r/claudeskills/comments/1xd3ql5/how_do_you_manage_all_your_ai_agent_skills_from/ |
| Claude Code kept re-reading my memory folder and burning context. Now it queries the folder like a database instead. | Agent memory & context | https://github.com/iwe-org/iwe |
| What are you guys automating with Claude? Need ideas | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeCode/comments/1yj5dl4/what_are_you_guys_automating_with_claude_need/ |
| Picking up my OpenCode projects from anywhere on my iPhone | Agent harnesses & orchestration | https://apps.apple.com/app/id6813506926 |
| Claude Explore is an app store for tools people already built, and your portfolio now gets its own URL so you can share your creations. Claim your claude.ai/u/ handle before someone else does! | Claude Code workflow & setup | https://claude.ai/explore |
| I made a Claude Code skill that fixes AI slop in mobile apps, based on 105,027 App Store reviews | Agent skills | https://github.com/erkamyaman/unslop-anything |
| I built a skill to make our team docs stop reading like AI. Telling Claude "write like a human" made it worse | Agent skills | https://github.com/ilien-dev/quiron |
| A token saver for Claude Code that doesn't exaggerate: 21% on everyday tasks | Model routing & token cost | https://github.com/illien-dev/sharur |
| Best mac app / dashboard for managing multiple agents and projects | Agent harnesses & orchestration | https://www.reddit.com/r/ClaudeCode/comments/1wsfm2w/best_mac_app_dashboard_for_managing_multiple/ |
| 8 Mods based Claude Code plugins that made it much more powerful | Claude Code workflow & setup | https://github.com/tamaratran/fast-jev-compaction |
| A sidebar for Matt Pocock's /wayfinder | Agent skills | https://github.com/nicksmits1/wayfinder-sidebar |
| Tired of managing .env files? Meet Yily, an open-source secrets manager | Dev tools | https://github.com/yannick2009/yily |
| Keeping Claude Code Config Up To Date | Claude Code workflow & setup | https://www.reddit.com/r/ClaudeCode/comments/1xi8cjq/keeping_claude_code_config_up_to_date/ |
| I open-sourced the skill we used to publish our own skills: .well-known/agent-skills/index.json, digests, and every install path | Agent skills | https://github.com/evilmartians/agent-skills |
| I've created three Claude Code skills that run a whole ticket set through subagents and leave me only the decisions (built on Matt Pocock's skills) | Agent skills | https://github.com/orkhanfarmanli/orchestra |
| Top 5 things Hermes is actually good at, with the prompts. | Agent harnesses & orchestration | https://www.reddit.com/r/better_claw/comments/1vbwjjk/top_5_things_hermes_is_actually_good_at_with_the/ |
| How I made my agents remember EVERYTHING | Agent harnesses & orchestration | https://slaunt.ai/ |
| I expected my 24 GB Mac mini to force me into cloud-only AI. It didn’t. | Claude Code workflow & setup | https://www.youtube.com/watch?v=9-bT62YWAI |
| Best Claude Code setup for a solo inexperienced dev on Pro: Skills, subagents what actually saves tokens? | Model routing & token cost | https://www.reddit.com/r/claudeskills/comments/1yhmctj/best_claude_code_setup_for_a_solo_inexperienced/ |
| Claude Sheets vs. Excel, Claude Whiteboards vs. Miro: what the new features actually do (and 8 things most people will miss) Plus, Claude Dashboards got renamed to Claude Data and almost nobody noticed what changed. Full breakdown inside. | Claude Code workflow & setup | https://www.reddit.com/r/promptingmagic/comments/1xu57rd/claude_sheets_vs_excel_claude_whiteboards_vs_miro/ |
| I turn websites into self-healing CLIs/MCP servers: GitHub Actions detects drift, a cloud agent fixes it | MCP & agent integrations | https://github.com/hoaj/site-cli-creator |
| PromptBar - a tiny menu bar app to edit and copy your daily prompts | Prompt collections | https://promptbar.app/ |
| 90% of problems here are solved by beads. | Agent harnesses & orchestration | https://github.com/gastownhall/beads |
| Four skills that keep my preferences and tools across projects (free, open source) | Agent skills | https://github.com/gesposito/dotfactory |
| I made a set of commands that rewrites a rough prompt before answering it (free, Claude + ChatGPT) | Claude Code workflow & setup | https://github.com/nishkarsh-shah/prompt-master |
| Connect Hermes to Assist in Home Assistant, and she’s an action button push away from your iPhone. With Voice!!! | Agent harnesses & orchestration | https://www.reddit.com/r/hermesagent/comments/1x707rz/connect_hermes_to_assist_in_home_assistant_and/ |
| I built /drill-me — the inverse of the viral /grill-me. Instead of Claude extracting what YOU know, it teaches you what IT knows (with real spaced repetition) | Agent skills | https://github.com/timini/drill-me |
| I made a Claude Code skill that learns how you like things done from your past sessions, so the agent finishes in one go | Agent skills | https://github.com/C33NIE/maximaize |
| Microsoft's Intelligent Terminal vs herdr | Agent harnesses & orchestration | https://devblogs.microsoft.com/commandline/intelligent-terminal-v0-3-a-new-way-to-see-and-manage-your-tabs-and-agents/ |
| The model is not why your agent is worse than the demo | Model routing & token cost | https://loreto.io/papers/the-harness-layer |
| How do you set up your code review skill? | Agent skills | https://www.reddit.com/r/claudeskills/comments/1vpr1o9/how_do_you_set_up_your_code_review_skill/ |
| I tested five code review skills on real tasks to see which works best | Agent skills | https://www.reddit.com/r/AI_Agents/comments/1wj95gf/i_tested_five_code_review_skills_on_real_tasks_to/ |
| Perplexity launches fully local AI agents on Mac that can work across apps without sending private data to the cloud | Agent harnesses & orchestration | https://x.com/perplexityai/status/2112571597798461920?s=20 |
| 4 tools that made it easyy for me to run multiple coding agents | Agent harnesses & orchestration | https://www.reddit.com/r/AI_Agents/comments/1xpgs53/4_tools_that_made_it_easyy_for_me_to_run_multiple/ |
| I built a way to get a better understanding of my Claude Code Sessions | Claude Code workflow & setup | https://github.com/ARahim3/DigUp |
| How we made coding agents cheaper and faster at automating tasks | Model routing & token cost | https://x.com/oliviersm199/status/2091977935171317863 |
| I stopped starting Claude Code sessions from a blank prompt. Each one starts from a card on my board. | Claude Code workflow & setup | https://go.viite.ai/kit-en?s=reddit |
| I built a connector so Claude can actually run my social media (it's in the official directory now) | MCP & agent integrations | https://claude.ai/directory/api-breakreach-com |
| Agent HUD Open: a macOS HUD for coding-agent sessions and local usage history | Agent harnesses & orchestration | https://github.com/jazzenchen/agent-hud-open |
| I have found that writing some lines in CLAUDE.md makes Claude better than default. | Claude Code workflow & setup | https://techpotions.com/products/claude-md-templates |
| How to write simple with ChatGPT (and why it works) | Prompt collections | https://www.reddit.com/r/ChatGPTPro/comments/1bnlxke/how_to_write_simple_with_chatgpt_and_why_it_works/ |
| We've All Been Wasting AI Credits. Here's a Better Workflow. | Agent skills | https://www.reddit.com/r/claudeskills/comments/1ytouun/weve_all_been_wasting_ai_credits_heres_a_better/ |
| Comment on: Share an app that has genuinely made your everyday life easier. | Model routing & token cost | https://opencode.ai/console/go |
| I built a tool to let Claude learn from top experts (made this video using it) | MCP & agent integrations | https://asktenured.com/ |
| I Built 10 AI Agents With NotebookLM and Claude (Steal All 10 Links) | MCP & agent integrations | https://www.learnwithmeai.com/p/notebooklm-claude-agents |
| Comment on: I found a trick that really work | Agent memory & context | https://www.reddit.com/r/ClaudeAI/comments/1mhschj/i_found_a_trick_that_really_work/n6zsilm/ |
| I created a skill that does a full SEO audit of your site, giving recommendations for fixes. It combines the best of the most popular SEO skills out there. | Agent skills | https://skillfiles.io/public/andyjessop/seo-audit |
| Top 10 Skill Repos This Week (Dec 13, 2026) | GitHub repo roundups | https://www.reddit.com/r/SkillsForAgents/comments/1yk3m74/top_10_skill_repos_this_week_dec_13_2026/ |
| Comment on: If you had 3 hours before work every morning to learn data engineering, how would you spend your time? | Learning & courses | https://www.reddit.com/r/dataengineering/comments/1dye1bt/if_you_had_3_hours_before_work_every_morning_to/lc8b3d6/ |

## Dropped as outdated

AI items the export dropped because something newer replaced them.

- **Open source tool to back up your Claude Code memories, agents, commands, and skills to a private GitHub repo** 6-star backup repo with no commits since Sep 1: unmaintained.
- **Obsidian PARA method + AI skills (opencode/claude)** niamos repo untouched since the Jun 19 post; kepano's obsidian-skills is the maintained route.
- **I made a skill that backtests your CLAUDE.md against your real session history, built on 60+ studies of why a…** No commits since Aug 30; the official claude-md-management plugin (anthropics/claude-plugins-official) now audits CLAUDE.md.
- **I made Claude's web research 18× cheaper with 2 lines of setup** webify-mcp idle since Jul 16; Claude's web search/fetch now does dynamic filtering natively.
- **Just updated SkillForge and I think it's one of the better skill-creator skills out there** SkillForge idle since Jul 29; Anthropic's official skill-creator (anthropics/skills) does this.
- **Reworking CLAUDE.md for Opus 5** About Opus 5 slowness; Opus 5.5 is now the default model.
- **RAG From Scratch: notebooks that build up an understanding of RAG (9.6k stars)** RAG-from-scratch notebooks with no commits since Jun 2025; not your direction (Markdown memory).
- **CLAUDE.md is a super power.** Aug 2025 CLAUDE.md intro; superseded by official docs, /init and claude-md-management.
- **Built a real-time Claude Code token usage monitor — open source and customizable** Claude Code now has built-in /usage with plan bars and status-line limits; repo idle since Jul.
- **How I ship faster with Claude Code** orchestrator-skill idle since its Oct 17 launch; Claude Code agent teams now orchestrate natively.
- **I didn't like CluadeCode's infographics capabilities, so I built a skill that can do that 🥳** EpicInfographics has had no commits since launch day (Aug 27).
- **Claude Code's plugin system might be the most powerful feature nobody talks about.** Dec 2025 'nobody knows about plugins' post; plugins now have an official marketplace and a unified Plugins page (Nov 30, 2026).
- **You should be doing all your work in Claude's free cloud computers included in your subscription. You're prob…** BlitzOS repo is archived.
- **Most Useful Commands Cheat Sheet** Aug Hermes cheat sheet superseded by the Oct 2026 one.
- **One Claude Code skill pushed DeepSeek V4 Flash from 67.42% to 82.02%** Benchmark on DeepSeek V4 Flash, replaced today by V4.1 Flash; repo idle since Oct 4.
- **I got Claude Code talking to Claude Design, so you can get real designs without leaving your repo** Claude Design now hands off to Claude Code natively (Oct 2026), replacing this bridge.
- **DeepSeek and Destroy - Get the best out of Claude while abusing cheap DeepSeek for all the token consuming wo…** Skill tuned for DeepSeek V4 Flash (now V4.1); repo idle since Aug 22.
- **PSA: Anthropic's October 7 update is actually good news — Claude Agent SDK and claude -p still work with subs…** October 7 policy PSA; two months on there's nothing left to act on.
- **Google Cloud just released OKF. Think MCP, but for knowledge instead of tools and 3 ways to use it.** OKF is at v0.3; the June v0.1 news is stale.
- **SkillStash: manage all your skills in one place** SkillStash: Claude's unified Plugins page (Nov 30, 2026) now manages plugins, skills and connectors in one place.
- **Built a paged-memory harness for Claude Code — 81% cheaper on long sessions, MIT, open source** Paged-memory harness repo is deleted (404).
- **I open-sourced a self-hostable backend for AI Skills** ai-skill-engine repo is deleted (404).
- **I turned Anthropic's Academy curriculum into a Claude Code plugin that actually teaches and help** academy-coach plugin idle since Aug 23.
- **I built a Mac app with Claude Code that coaches you to use Claude Code better** Nudge coaching app duplicates the built-in /insights report.
- **I built Notion for Claude skills** Hexis: official Plugins page and org skill provisioning now cover storing and sharing skills.
- **Best model / harness you can use to code locally?** August local-coding model recommendations; local models have moved on.
- **built a plain-markdown memory for everything Claude reads and watches — example library in the repo** magpie (7★) idle since Aug 25; Claude Code auto memory is now built in.
- **Is the "Ralph Wiggum" approach still valid / relevant?** Ralph Wiggum loops are now native: Claude Code ships /goal and /loop (docs updated Dec 10, 2026).
- **Turn Claude Code, Codex, and Hermes sessions into a shareable graph your agent can query** rungraph idle since Aug 24.
- **Port22 — control your terminal AI coding agents (Claude Code, Codex, OpenCode) from your phone** Claude Code Remote Control now controls sessions from your phone natively.
- **Made a hook so Claude Code finds skills for me and asks before installing** Post body is gone, and the official plugin marketplace now handles skill discovery and install.
- **Just dropped a plugin that Claude Code "learns" from mistakes.** mistakes-protocol (2★) idle since launch; auto memory covers it.
- **I got tired of Claude re-reading my whole codebase every session, so I made it write its own docs** Post removed; Claude Code auto memory and /init now cover self-written docs.
- **Introducing Recompose: Use any model in Claude Code with routers** Recompose idle since its Aug 27 launch.
- **Claude Haiku vs Sonnet vs Opus: How to Choose the Right Claude Model for Better AI Results** June 2026 Haiku vs Sonnet vs Opus guide; the lineup is now the 5.5 generation.

## Source

- Type: article
- URL: n/a
- Author: n/a
- Published: 2026-12-30
