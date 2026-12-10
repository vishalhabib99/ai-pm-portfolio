# Memo: what I decided not to build, part 2

**Author:** Vishal Habib · **Date:** 2026-12-10 · **Period:** 2026-10-12 to 2026-12-06 · **Method:** [`/build-or-not`](https://github.com/vishalhabib99/ai-pm-skills), with the bar written down before any evidence was gathered · **Part 1:** [six ideas, 2026-09-26 to 09-28](2026-10-what-i-decided-not-to-build.md)

## The short version

In eight weeks I checked 24 ideas for [`mcp-doctor`](https://github.com/vishalhabib99/mcp-doctor). **3 got built. 1 changed what the product reports. 20 were stopped.** Each check had a pre-set bar, and I didn't move a bar after seeing the result.

One pattern decided most of them: **the pain was real, but a static check couldn't see it, or someone already covered it.** The ideas that passed were the opposite: real breakage today, in code mcp-doctor can already read, with nobody else checking for it.

| Date | Idea | Deciding number | Decision |
|---|---|---|---|
| 10-12 | Breaking-change diff as a PR Action, plus TypeScript | 1 of 8 maintainers wanted it by intent; two Actions already do it, for every language | Don't build |
| 10-12 | Tool-selection regression tests | Demand passed (4 of 8), but an open-source skill already does the $0 version | Don't build |
| 10-14 | Auto-merge gate for agent-written PRs | 0 of 8 by intent; 0 outside repos ran the Action; `fail-under` already works as a required check | Don't build |
| 10-14 | Train a model to score tool docs | Docs helped agents by +2.4 points (p ≈ 0.18); bar was 5 | Don't train |
| 10-15 | LLM-drafted parameter docs in `--fix` | Demand 5 of 8; 18 of 20 drafts correct | **Built**, [v1.32.0](https://github.com/vishalhabib99/mcp-doctor/releases/tag/v1.32.0) |
| 10-18 | Check a server at install time, in the client | 2 of 8 (bar 5); Snyk's agent-scan already ships an install hook | Don't build |
| 10-18 | Lint for schemas model APIs reject | 0.6–1.2% of servers (bar 3%) | Don't build |
| 10-18 | Keep the letter grade as a quality signal | Repos with a confirmed defect still got an A about 80% of the time | **Stop leading with grades**; report specific flags |
| 10-18 | Rust support | Rust is now as common as Go in new MCP servers (3.98% vs 3.99%) and growing; 14 of 20 readable | **Built**, [v1.30.0](https://github.com/vishalhabib99/mcp-doctor/releases/tag/v1.30.0) |
| 10-18 | Warn before the mcp 2.x upgrade breaks a server | 63% of 121 repos use a removed or deprecated pattern (bar 15%); 8 of 8 real crash reports matched | **Built**, [v1.31.0](https://github.com/vishalhabib99/mcp-doctor/releases/tag/v1.31.0) |
| 10-18 | Remote OAuth discovery check | 17 of 100 failing servers (bar 20); crowded | Don't build |
| 10-18 | Context-cost check | Common (21% of servers over 10k tokens), but 0 of 8 in the user-report check | Don't build |
| 10-19 | Java, C# and Kotlin support | 0.83%, 1.36% and 0.19% of new servers (bar 3%) | Don't build |
| 10-22 | Readiness for the 2026-07-28 protocol version | 11.6% affected (bar 15%); 0 real breakages, since clients fall back | Don't build |
| 10-23 | Missing-timeout check | 0 of 8 recent cases would have been caught; the real cause was slow work, not a missing timeout | Don't build |
| 10-23 | Oversized-result check | 0 of 8: results grow with user data, so only live calls show it | Don't build |
| 10-23 | Replay a server after an upgrade | Crowded (MCPJam, promptfoo and 13 smaller tools) | Don't build |
| 10-23 | Long call with no progress updates | 4 of 8 caught (bar 5); too many false alarms | Don't build |
| 10-24 | Cut tokens spent on tool results | Results were the main cost in 1% of sessions (bar 20%); system prompt, tools and history dominate | Don't build |
| 10-24 | Catch repeated identical calls | 0 of 290 calls were real repeats (my own sessions only, one harness) | Don't build |
| 10-24 | Explain prompt-cache misses | Anthropic and OpenAI already report the cause of a cache miss | Don't build |
| 10-24 | Check that a server lists its tools in a stable order | 0 of 61 live servers were unstable (bar 5%); an official conformance test already covers it | Don't build |
| 11-12 | Auto-migrate servers to mcp 2.x | 2 of 23 maintainers wanted a migration over a version cap; 1 broken output in the replay hit the kill rule | Don't build; caps stay the default fix |
| 12-06 | Fix factory lane: missing null defaults in agent-framework tools | 1 real hit in 10 flagged repos (bar 60%) | Stop the lane |

## Three calls worth explaining

**Training a model, declined (10-14).** The idea: if better tool docs make agents pick tools more accurately, train a small model to score docs. I ran 254 tasks across 30 servers with a local agent before training anything. Docs helped by 2.4 points, not significant (p ≈ 0.18), and below the 5-point bar. The run also deviated from its pre-registration five times, and I listed each one. What it did show: docs matter for parameters with a fixed format (enums, IDs, query syntax). That fed the build that passed the next day, LLM-drafted docs for exactly those parameters.

**Killing my own headline metric (10-18).** mcp-doctor gave every server a letter grade, and the grade was on the leaderboard. I tested it against 45 real defects from fixes maintainers had merged, scanning each repo as it was before the fix. Servers with a confirmed bug got an A about 80% of the time. A reweighted grade failed its own bar too. So the product stopped leading with the grade: the release verdict now blocks on specific "will break an agent" findings instead.

**A build that passed, then a kill rule (11-12).** After mcp 2.x broke many servers, auto-migration looked like the obvious feature. Demand failed first: of 23 maintainers who reviewed a fix, 2 wanted a migration over a one-line version cap. The replay also produced one broken output in 27, which triggered the pre-set kill rule. The prototype stays as a hand tool for when a maintainer asks.

## What it added up to

- **The build rate was low on purpose.** 3 of 24 got built. Each shipped within days of passing, because the check had already scoped it.
- **Distribution was still the gap.** Part 1 ended with a bet: 10 outside scan requests by 10-27. [The readout](https://github.com/vishalhabib99/mcp-doctor/blob/main/docs/experiments/2026-09-scan-by-issue.md#readout-filled-in-on-2026-10-27) was **4, a miss**, all from maintainers I'd invited. I dropped the stop rule on 10-15, before the readout, and the experiment doc says so.
- **What worked instead:** taking the fix to the maintainer rather than waiting for them to come to the tool. That became the [fix factory](https://vishalhabib99.github.io/agentic-product-playbook/fix-factory/): merged fixes in outside repos, including at OpenAI, Apple, Microsoft, Google and Meta.

## What I'd do differently

- **Size the market before the demand check.** Four ideas (Java/C#/Kotlin, schema lint, protocol readiness, result tokens) died on a share number that took under an hour to get. Run that first.
- **Ask whether the pain is visible to a static check, before checking demand.** Five ideas in a row had real demand and still failed, because the failure only appears at runtime with real user data.
- **Write down the reopen condition with the decision.** Every "don't build" here has one, for example "re-check if C# reaches 3% of new servers." That turns "no" into "not yet, and here's the trigger."

*The pre-registrations and decision records sit in a private working folder. The numbers above are copied from them; the releases and the experiment readout are linked.*
