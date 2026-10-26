# What 118 pull requests and 51 issues taught me about open-source maintainers

*User research synthesis, 2026-10-25. Source: every pull request and issue I opened in a repo I don't own, Aug–Oct 2026, and every reply on them from someone other than me or a bot.*

## Why this exists

mcp-doctor's users are MCP server maintainers. I never interviewed them. Instead I sent them fixes for bugs the tool found, and their replies are the closest thing I have to user interviews: people telling me, unprompted and in writing, what they value, what they distrust and what they'd do next. This reads those replies the way I'd read interview notes.

## The data

| | Count |
|---|---|
| Pull requests opened in outside repos | 118 |
| Merged | 64 |
| Closed without merging | 10 |
| Still open | 44 |
| Issues opened in outside repos | 51 (25 got a human reply) |
| Threads with at least one human reply | 83 of 169 |
| Human replies read | 129 |

The 64 merged here counts every merged PR, including two CI-setup PRs and a list entry, so it differs from the "63 fixes" on my profile, which counts fixes only.

Method: I pulled every comment, review and inline review comment with `gh api`, dropped bots and my own messages, then coded each reply by hand into the themes below. A reply can carry more than one theme. Counts are threads, not messages. Script and raw threads: kept locally, not published, since they quote people who didn't sign up for a study.

## Finding 1: maintainers answer fast or never

- Merged PRs: median **33 hours** from open to merge; 30 of 64 merged inside a day.
- Open PRs: **3 of 44** have any reply. 37 are more than a week old.

There is almost no middle. A maintainer who engages usually does it in the first day or two. A PR with no reply after a week is very unlikely to get one.

**Decision:** treat an open PR with no reply after 7 days as a no, not as pending. Nudge once, then move on.

## Finding 2: the bar is "make it cheap for me to verify," and they say so

In **13 threads**, the maintainer singled out the repro or the precision of the report, without being asked:

> "The repro table made the bug obvious at a glance." (palinode)
> "One of the clearest PR write-ups this repo has had. The repro, the root cause with line numbers, and the note on what the PR leaves out made it quick to review." (eval-view)
> "Thanks for putting the reproduction table in the description. That table is what made this review fast." (CONTINUUM)

In **16 PR threads** they then re-ran the check themselves: tests on `main` versus the branch, sometimes full suites (1,029 tests at django-admin-mcp, 3,999 at davinci-resolve-mcp). The phrase "fails on main, passes here" or a near copy appears again and again.

**Read:** maintainers don't trust the contributor; they trust what they can check in five minutes. A PR is a claim, and the test that fails on `main` is the proof that comes with it.

**What I changed:** the fix-upstream agent had to earn the right to open PRs the same way: replayed on 15 fixes maintainers had already merged, it had to make the same edits before it touched a new repo.

## Finding 3: being wrong in public was the most useful feedback

Seven threads pushed back on the finding itself, not the code:

| Repo | What they said | What it meant for the product |
|---|---|---|
| ha-mcp (#2324) | The "88 tools missing `Args:`" finding doesn't survive contact with the code: parameters are documented in the JSON Schema, where the MCP spec puts them | mcp-doctor was checking docstrings, not what the model actually sees. Fixed. |
| ha-mcp (#2327) | Changes requested: some new descriptions stated contracts the code doesn't implement | When descriptions are the deliverable, they get reviewed like code |
| open-ontologies (#317) | Half the fix turned a loud error into a silently wrong diff | "Fixed the error" isn't the same as "fixed the behavior" |
| Qiskit (#225) | The allowlist advice was too strong: hosts prefix tool names, so a bare-name rule never matches | Tool names differ between `tools/list` and what users see in the client |
| chrome-devtools-mcp (#3090) | They don't keep semver for tool names on purpose: LLM clients fetch definitions fresh every time | Some vendors don't treat tool names as an API contract at all |
| exa-mcp-server (#443) | Undocumented on purpose: the tool is deprecated | Not every gap is a bug |
| mcp-server-chart (#323) | "What is the input?", then closed | My report didn't carry enough to reproduce it |

**Read:** the people closest to the code measure findings against the spec and their own clients, not against my tool's opinion. Each of these made the checker more accurate or narrowed what it claims.

## Finding 4: adopting the tool was a security review, not a feature decision

The one outside CI user, jupyter-mcp-server, didn't ask what mcp-doctor finds. Across five review comments the maintainer asked how it runs on forks without `pull_request_target`, whether the version pin actually pins the code that runs, and whether a planted file could hijack the Python interpreter. Their repo had just added `zizmor`, which requires every third-party action to be pinned by commit hash.

> "That is the careful version of a pattern that is usually the dangerous one."

**What I changed:** mcp-doctor v1.20.0 added fork-safe PR comments via `workflow_run` for this adoption, and v1.20.1 (install from the pinned action path, `-I` on every interpreter call) came straight out of the review.

**Read:** for a CI tool, the adoption gate is supply-chain trust. Features got the maintainer interested; hardening got the PR merged.

## Finding 5: I was racing the maintainers, and often lost

In **8 threads** the fix landed some other way: already on `main` (jupyter-mcp-server, codebase-memory-mcp), fixed in parallel (n98-magerun2, reaper-mcp, the MCP reference servers), or re-done to fit a refactor (mcp-for-blender, excel-mcp-server's v1.0 rewrite, a langflow backport). Of the 10 closed PRs, 9 got a reason and none of those 9 turned the fix down on its merits.

**Read:** active maintainers are already fixing these bugs. The value I add is speed and a clean repro, not discovery alone. Checking `main` and open PRs before writing anything saves both sides time.

## Finding 6: first-time-contributor CI is a wall nobody designed

In **6 threads**, GitHub held CI for my first PR until a maintainer approved it, and the maintainer ran the suite locally instead (zennotes, django-admin-mcp, davinci-resolve-mcp, phone-mcp, MCP-PostgreSQL-Ops, memorix). One repo kept an approved PR open because CI couldn't produce the required status.

**Read:** any check meant to run on outside PRs (mcp-doctor's Action included) silently doesn't run for the people most likely to need it. That's a product constraint, not an edge case.

## Finding 7: agents are already on the other side of the review

In **6 threads** the maintainer's side used an agent: an automated Claude Code review on srclight, a review bot at desplega-ai, a fix PR "Generated by Claude Code" at meraki-magic-mcp, an AI triage brief at 1mcp, `@codex review` at ha-mcp, and a third-party auditor posting on git-mcp.

**Read:** PRs are increasingly read by agents first. The same things that make review cheap for a person (a repro table, a test that fails on `main`, a tight scope) are what an agent reviewer can check mechanically.

## Finding 8: a good first PR turns into an invitation

In **8 threads**, a merge or a confirmed issue came with an invitation for more: "take other open issues" (predictive-maintenance-mcp), an issue assigned to me (TCalc), "please send a draft PR" (agents-can-communicate, headroom, people-context), "looking forward to #139 and #140" (django-orm-lens), "a documentation PR would be welcome" (MCP-PostgreSQL-Ops), and "having mcp-doctor in the CI will be super helpful" (jupyter-mcp-server, which became the first outside CI user).

Credit came the same way: changelog and release-note credit (jdocmunch-mcp, excel-mcp-server), commit authorship kept on a re-done change (palinode, bsl-ai-toolkit), and named releases (docmd v0.9.8, davinci-resolve-mcp v4.8.29, MCP-PostgreSQL-Ops v3.4.0).

**Read:** trust compounds per maintainer. The first outside CI user came after two merged fixes in the same repo, not from a cold pitch.

## What this changes

| Finding | Decision |
|---|---|
| Fast or never (1) | Count no reply after 7 days as a no. Nudge once, then stop. |
| Cheap to verify (2) | Before/after table and a test that fails on `main` are required in every PR, human or agent-written |
| Wrong in public (3) | Check findings against the spec and real clients before filing. A maintainer rejection is a bug report on the checker. |
| Security is the gate (4) | Lead an Action pitch with how it's pinned and fork-safe, not with what it finds |
| Racing maintainers (5) | Search `main` and open PRs before writing a fix |
| First-timer CI wall (6) | Open question: how does a PR check reach first-time contributors? Not solved. |
| Per-maintainer trust (8) | Go deeper with maintainers who replied, rather than wider with cold PRs. The next Action adopter is most likely a repo that already merged a fix. |

## Limits

- **Selection bias.** These are maintainers who got a fix from me, not a sample of MCP maintainers. The 44 who never replied are the biggest unknown, and silence can't be coded.
- **One coder.** I coded every theme myself; nobody checked the coding. Counts are what I found, not a measured agreement.
- **Not interviews.** Nobody was asked a question. Replies are about the specific PR, so they say more about how maintainers review than about what they need from a tool like mcp-doctor.
- **The ask is skewed.** Most PRs fix one bug class (optional arguments that reject `null`), so the code under review was similar across repos.
