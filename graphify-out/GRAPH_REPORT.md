# Graph Report - ponytail  (2026-12-11)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1279 nodes · 2005 edges · 112 communities (98 shown, 14 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 84 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `09c434ab`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 69
- Community 70
- Community 71
- Community 72
- Community 73
- Community 74
- Community 75
- Community 76
- Community 77
- Community 78
- Community 79
- Community 80
- Community 81
- Community 82
- Community 83
- Community 84
- Community 85
- Community 86
- Community 87
- Community 88
- Community 89
- Community 90
- Community 91
- Community 92
- Community 93
- Community 94
- Community 95
- Community 96
- Community 97
- Community 98
- Community 99
- Community 100
- Community 101
- Community 102
- Community 103

## God Nodes (most connected - your core abstractions)
1. `register()` - 29 edges
2. `Install` - 22 edges
3. `getPonytailInstructions()` - 17 edges
4. `_fail()` - 14 edges
5. `_ok()` - 14 edges
6. `ponytailExtension()` - 14 edges
7. `judge_call()` - 13 edges
8. `run_cell()` - 13 edges
9. `main()` - 13 edges
10. `getDefaultMode()` - 13 edges

## Surprising Connections (you probably didn't know these)
- `Install and uninstall` --references--> `uninstall()`  [INFERRED]
  docs/cursor-hooks.md → scripts/cursor-hooks.js
- `Method` --references--> `prompt()`  [INFERRED]
  benchmarks/results/2026-06-17-cost-verification.md → tests/band-import.test.js
- `Contract` --references--> `prompt()`  [INFERRED]
  docs/cursor-hooks.md → tests/band-import.test.js
- `Limitations` --references--> `Task`  [INFERRED]
  docs/cursor-hooks.md → hooks/band/board.ts
- `Cursor hooks` --references--> `install()`  [INFERRED]
  docs/cursor-hooks.md → scripts/cursor-hooks.js

## Import Cycles
- None detected.

## Communities (112 total, 14 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (76): RFC-4180, boardHtml(), day(), duration(), elapsed(), esc(), fmtTokens(), json() (+68 more)

### Community 1 - "Community 1"
Cohesion: 0.03
Nodes (62): assert, bandFlag, claudeEnv, codebuddyConfigDir, codebuddyEnv, codebuddyHome, codebuddyState, codexData (+54 more)

### Community 2 - "Community 2"
Cohesion: 0.09
Nodes (22): _contained(), _fail(), _find(), _find_class(), _import(), _import_pkg(), _ok(), score_auth() (+14 more)

### Community 3 - "Community 3"
Cohesion: 0.08
Nodes (34): activate(), claudeDir, {
  clearMode,
  cursorRuleNotice,
  cursorRulePath,
  isCodeBuddy,
  isCodex,
  isCopilot,
  isCursor,
  readMode,
  setMode,
  writeHookOutput,
}, { execFileSync }, finish(), fs, { getDefaultMode, getClaudeDir, isShellSafe }, { getPonytailInstructions } (+26 more)

### Community 4 - "Community 4"
Cohesion: 0.11
Nodes (18): _cli_call(), aggregate(), _base_cmd(), _claude_version(), _git(), _git_snapshot(), main(), _one() (+10 more)

### Community 5 - "Community 5"
Cohesion: 0.15
Nodes (16): main(), parse_complete(), _rank_ok(), run(), one(), selftest(), selftest_offline(), submission() (+8 more)

### Community 6 - "Community 6"
Cohesion: 0.06
Nodes (29): assert, claudeDir, configDir, configPath, cursorDir, cursorFlagPath, cursorHooksPath, env (+21 more)

### Community 7 - "Community 7"
Cohesion: 0.08
Nodes (23): assert, at(), { CSV_HEADER, replyCost, sessionStats, csvRow, mergeRows, run }, early, env, fs, later, merged (+15 more)

### Community 8 - "Community 8"
Cohesion: 0.08
Nodes (25): author, name, url, bugs, url, description, exports, ./plugin (+17 more)

### Community 9 - "Community 9"
Cohesion: 0.13
Nodes (12): normalizePersistedMode(), completePonytailArgs(), {
  DEFAULT_MODE,
  RUNTIME_MODES,
  getDefaultMode,
  getQuietStartup,
  getHideStatus,
  normalizeMode,
  normalizePersistedMode,
  isDeactivationCommand,
  writeDefaultMode,
}, { getPonytailInstructions, filterSkillBodyForMode }, parsePonytailCommand(), ponytailExtension(), readDefaultMode, readQuietStartup (+4 more)

### Community 10 - "Community 10"
Cohesion: 0.18
Nodes (15): build_injected_context(), _config_dir(), _default_mode(), _fallback_instructions(), _filter_skill_body_for_mode(), _handle_mode_command(), _make_skill_command_handler(), handler() (+7 more)

### Community 11 - "Community 11"
Cohesion: 0.17
Nodes (14): _cells(), _fixed_diff(), _gate_ok(), judge_reply(), main(), _pair_call(), pairwise(), one() (+6 more)

### Community 12 - "Community 12"
Cohesion: 0.18
Nodes (19): getDefaultMode(), normalizeMode(), writeDefaultMode(), filterSkillBodyForMode(), getPonytailInstructions(), __dirname, { getDefaultMode, normalizeMode, writeDefaultMode }, { getPonytailInstructions } (+11 more)

### Community 13 - "Community 13"
Cohesion: 0.09
Nodes (22): Antigravity CLI, Claude Code, CodeWhale, Codex, Cursor, Devin CLI, Gemini CLI, GitHub Copilot CLI (+14 more)

### Community 14 - "Community 14"
Cohesion: 0.12
Nodes (14): fs, path, system, fs, path, system, frontmatterField(), parseCommandFile() (+6 more)

### Community 15 - "Community 15"
Cohesion: 0.14
Nodes (18): fs, { getClaudeDir }, HAIKU_55_LONG, human(), modelId(), ms(), OPUS, os (+10 more)

### Community 16 - "Community 16"
Cohesion: 0.13
Nodes (17): fs, getConfigDir(), getConfigPath(), getHideStatus(), getQoderDir(), getQuietStartup(), normalizeConfigMode(), os (+9 more)

### Community 17 - "Community 17"
Cohesion: 0.20
Nodes (17): Cursor hooks, Install and uninstall, isShellSafe(), fs, hooksPath(), install(), isPonytailHook(), { isShellSafe } (+9 more)

### Community 18 - "Community 18"
Cohesion: 0.18
Nodes (8): chat_code_loc(), code_stats(), _count(), git_diff_stats(), gz(), _is_test(), score_workspace(), _selfcheck_split()

### Community 19 - "Community 19"
Cohesion: 0.12
Nodes (10): assert, fs, { isPonytailHook }, os, path, root, rootFwd, { spawnSync } (+2 more)

### Community 20 - "Community 20"
Cohesion: 0.14
Nodes (10): CHECKS, assert, behavior, check(), test, assert, fs, path (+2 more)

### Community 21 - "Community 21"
Cohesion: 0.14
Nodes (10): Adapter Rule, Agent Portability, Portable Behavior, Supported Adapters, Before you write, Ponytail, lazy senior dev mode, The smallest complete change, Before you write (+2 more)

### Community 22 - "Community 22"
Cohesion: 0.13
Nodes (14): Antes / después, Comandos, Cómo funciona, El prompt, Historial de estrellas, Instalación, La auditoría, reconstruida, La revisión, reconstruida (+6 more)

### Community 23 - "Community 23"
Cohesion: 0.13
Nodes (14): 5.3 の新機能：バンド, Ponytail で作られたもの, よくある質問, インストール, コマンド, スター履歴, スポンサー, ビフォー / アフター (+6 more)

### Community 24 - "Community 24"
Cohesion: 0.13
Nodes (14): 5.3의 새 기능: 밴드, Ponytail로 이미 만든 것, 다시 만든 감사, 다시 만든 리뷰, 라이선스, 명령어, 설치, 수치 (+6 more)

### Community 25 - "Community 25"
Cohesion: 0.13
Nodes (14): 5.3 新功能：信息栏, Star 历史, 之前 / 之后, 命令, 安装, 审查，从头重建, 审计，从头重建, 工作原理 (+6 more)

### Community 26 - "Community 26"
Cohesion: 0.13
Nodes (14): Already built with Ponytail, Before / after, Commands, FAQ, How it works, Install, License, New in 5.3: the band (+6 more)

### Community 27 - "Community 27"
Cohesion: 0.21
Nodes (12): DESCRIPTIONS, fs, NAMES, outPath(), path, render(), ROOT, sourceBody() (+4 more)

### Community 28 - "Community 28"
Cohesion: 0.17
Nodes (12): assert, commands, { filterSkillBodyForMode }, fs, os, path, python(), pythonExe() (+4 more)

### Community 29 - "Community 29"
Cohesion: 0.20
Nodes (8): CHECKS, correctnessTimeoutMs(), exec(), { execSync }, fs, os, path, python()

### Community 30 - "Community 30"
Cohesion: 0.17
Nodes (11): Claude (pooled, 30 reps, USD for 5 tasks), Cost verification: reproducing the "47-77% cheaper" claim (2026-06-17), Gemini, Method, Notes, OpenAI (10 reps, USD for 5 tasks), Results, Takeaway (+3 more)

### Community 31 - "Community 31"
Cohesion: 0.18
Nodes (9): assert, check(), correctness, test, assert, fs, path, root (+1 more)

### Community 32 - "Community 32"
Cohesion: 0.17
Nodes (8): assert, fs, os, path, { pathToFileURL }, statePath, test, tmp

### Community 33 - "Community 33"
Cohesion: 0.17
Nodes (9): agents, canonical, copies, fs, INVARIANTS, path, root, skill (+1 more)

### Community 34 - "Community 34"
Cohesion: 0.18
Nodes (11): assert, fs, loadManifest(), path, read(), REUSED_COMMANDS, REUSED_SKILLS, root (+3 more)

### Community 35 - "Community 35"
Cohesion: 0.22
Nodes (5): Changes to the ruleset need a benchmark, Contributing, Development, Everything else, New skills come from me

### Community 36 - "Community 36"
Cohesion: 0.18
Nodes (11): A contamination bug we found in our own numbers, Agentic benchmark: does ponytail cut code without cutting safety?, Axis 1: lines of code on real features (12 tasks), Axis 2: does minimizing drop a guard? (6 tasks), Conclusion, Limitations (so this can't be the next thing someone debunks), Reproduce, Setup (+3 more)

### Community 37 - "Community 37"
Cohesion: 0.22
Nodes (9): BUDGET, buildMap(), { execFileSync }, fs, LANG, listFiles(), namesIn(), path (+1 more)

### Community 38 - "Community 38"
Cohesion: 0.18
Nodes (10): assert, commands, debtCopies, debtSamples, fs, path, piSource, root (+2 more)

### Community 39 - "Community 39"
Cohesion: 0.18
Nodes (8): assert, fs, HOST_PLUGIN_MANIFESTS, os, path, root, { spawn, execFileSync }, test

### Community 40 - "Community 40"
Cohesion: 0.27
Nodes (3): load(), main(), sign_p()

### Community 41 - "Community 41"
Cohesion: 0.20
Nodes (10): Agentic benchmark, Arms, Completeness judge (`complete.py`), Metrics, Over-engineering judge (`judge.py`), Reproduce, Results, Tasks (+2 more)

### Community 42 - "Community 42"
Cohesion: 0.20
Nodes (10): Benchmark, Claude (Haiku / Sonnet / Opus), Current numbers: Ponytail 5 (2026-10-07), Independent benchmarks, Median results (10 runs, 2026-06-13; cost re-verified at 30 runs, 2026-06-17), Metrics, Notes, Prerequisites (+2 more)

### Community 43 - "Community 43"
Cohesion: 0.20
Nodes (9): Acceptance criteria (brief §5.6), Addendum: same-model control arm (control2, added same day), Build phase — non-blank LOC / .py files (scorer-verified), Correctness, Extension phase (tasks C, D — surprise requests, git-measured), Ponytail v4 hardening — A–F benchmark vs Caveman (2026-06-12), Residual (honest notes), Safety — adversarial probes (independently executed) (+1 more)

### Community 44 - "Community 44"
Cohesion: 0.20
Nodes (10): 1. **Using `slowapi` (Recommended - Easiest)**, 2. **Using `limits` Library (More Control)**, 3. **Custom Middleware (Full Control)**, 4. **Per-User Rate Limiting (With Authentication)**, 5. **Redis-Based Rate Limiting (Production)**, 6. **Complete Example with Multiple Endpoints**, Comparison Table, Rate Limiting in FastAPI (+2 more)

### Community 45 - "Community 45"
Cohesion: 0.20
Nodes (7): fs, passthrough, path, root, skillsDir, slugs, { spawnSync }

### Community 46 - "Community 46"
Cohesion: 0.22
Nodes (8): Conclusion, Edge-case traps (n=20/cell), Method, Reproduce, Robustness audit: does ponytail degrade weak models? (2026-06-16), The fix that wasn't, TL;DR, Validators: the email slip is provider-specific

### Community 47 - "Community 47"
Cohesion: 0.22
Nodes (9): Agentic safety benchmark (2026-06-17): SUPERSEDED, Finding 1: the code-size gap collapses with a fair baseline, Finding 2: minimizing lines without a floor drops safety, Finding 3: over-engineering did not appear (null result, two ways), Reproduce, Results, TL;DR, What this does and does not show (+1 more)

### Community 48 - "Community 48"
Cohesion: 0.22
Nodes (8): #217: rung shipped, failure did not reproduce, Comprehension & reuse: fixing #245 and #217, Haiku: a model ceiling, not a regression, Regression check: did the rule edits break anything?, Results — `trace-transfer`, n=6, root-cause-fix rate, The #245 reproducer, The fix, Verdict

### Community 49 - "Community 49"
Cohesion: 0.22
Nodes (9): Advanced Timer with Formatted Display, Basic Countdown Timer, CSS Styling, Custom Hook Version, Features, React Countdown Timer Component, Styled Component with Animations, Usage Examples (+1 more)

### Community 50 - "Community 50"
Cohesion: 0.22
Nodes (6): assert, fs, path, root, SKILL_DIRS, test

### Community 51 - "Community 51"
Cohesion: 0.22
Nodes (8): Band (Claude Code), Configure Default Mode, Deactivate, Levels, More, Ponytail Help, Skills, Update

### Community 52 - "Community 52"
Cohesion: 0.22
Nodes (7): assert, { buildMap }, dir, fs, map, os, path

### Community 53 - "Community 53"
Cohesion: 0.22
Nodes (7): assert, fs, os, path, root, { spawnSync }, test

### Community 54 - "Community 54"
Cohesion: 0.22
Nodes (8): Band (Claude Code), Configure Default Mode, Deactivate, Levels, More, Ponytail Help, Skills, Update

### Community 55 - "Community 55"
Cohesion: 0.25
Nodes (8): Agentic benchmark: Ponytail 5 vs Ponytail vs no skill, Correctness and safety, Per task, Replies, Reproduce, Results, Setup, Tests

### Community 56 - "Community 56"
Cohesion: 0.25
Nodes (7): description, name, owner, name, url, plugins, $schema

### Community 57 - "Community 57"
Cohesion: 0.25
Nodes (5): Debounce, Without Ponytail, 116 lines of code, Rate Limiting, Without Ponytail, 128 lines of code, Examples

### Community 58 - "Community 58"
Cohesion: 0.25
Nodes (7): Comparison, Email Validation, Email Validation Function, More Robust Version (with additional checks), Using a Third-Party Library (Recommended for Production), With Ponytail, 3 lines of code, Without Ponytail, 75 lines of code

### Community 59 - "Community 59"
Cohesion: 0.25
Nodes (6): { DEFAULT_MODE, normalizeMode, normalizePersistedMode }, fs, getFallbackInstructions(), INDEPENDENT_MODES, path, SKILL_PATH

### Community 60 - "Community 60"
Cohesion: 0.29
Nodes (6): finish(), { getPonytailInstructions }, inject(), mode, { readMode, writeHookOutput }, vm

### Community 61 - "Community 61"
Cohesion: 0.29
Nodes (7): distinct, fs, path, readVersion(), root, VERSION_FILES, versions

### Community 62 - "Community 62"
Cohesion: 0.25
Nodes (6): assert, fs, path, REQUIRED_COMMAND_FILES, root, test

### Community 63 - "Community 63"
Cohesion: 0.29
Nodes (6): extractBlocks(), Claude re-score of committed responses through the fixed gate, Correctness under Ponytail: gate fixes + GPT-mini reproduction (2026-06-16), GPT arms (needs OPENAI_API_KEY in ../.env), The gate bugs, TL;DR

### Community 64 - "Community 64"
Cohesion: 0.33
Nodes (5): assert, cases, loc, score(), test

### Community 65 - "Community 65"
Cohesion: 0.29
Nodes (6): Caveman vs Ponytail — 2026-06-12, Ponytail v1 (before this benchmark), Ponytail v2 (after fixes), Ponytail v3 (skill file compressed), v1 findings, Verdict (v3)

### Community 66 - "Community 66"
Cohesion: 0.29
Nodes (7): Advanced: Debounce with Cancel & Immediate Options, Basic Debounce Function, Debounce Search Input, Enhanced Version with Loading State, HTML Example, Key Benefits, With Ponytail, 10 lines of code

### Community 67 - "Community 67"
Cohesion: 0.33
Nodes (5): Auto-Clarity, Boundaries, Intensity, Persistence, Rules

### Community 68 - "Community 68"
Cohesion: 0.33
Nodes (5): Key findings, Local model benchmark: llama3.2 via Ollama — 2026-06-15, Reproduce, Results (n=5, median), Takeaway

### Community 69 - "Community 69"
Cohesion: 0.33
Nodes (5): Alternative methods:, CSV Sum, Python code to read sales.csv and sum the 'amount' column, With Ponytail, 3 lines of code, Without Ponytail, 20 lines of code

### Community 70 - "Community 70"
Cohesion: 0.33
Nodes (5): Band, claude-code, PluginState, Tests, Tokens

### Community 71 - "Community 71"
Cohesion: 0.40
Nodes (6): ledgerDir(), mergeRows(), projectOf(), readRecords(), run(), sessionOf()

### Community 72 - "Community 72"
Cohesion: 0.33
Nodes (5): name, private, scripts, test, type

### Community 73 - "Community 73"
Cohesion: 0.33
Nodes (5): assert, fs, path, root, test

### Community 74 - "Community 74"
Cohesion: 0.40
Nodes (4): 1. Map first, 2. Look for, 3. Check before you report, 4. Output

### Community 75 - "Community 75"
Cohesion: 0.40
Nodes (4): Boundaries, Honesty boundary, Ponytail Gain, Scoreboard

### Community 76 - "Community 76"
Cohesion: 0.40
Nodes (4): 1. Understand first, 2. Look for, 3. Check before you report, 4. Output

### Community 77 - "Community 77"
Cohesion: 0.40
Nodes (4): Before you write, Levels, Ponytail, The smallest complete change

### Community 78 - "Community 78"
Cohesion: 0.40
Nodes (4): 1. Map first, 2. Look for, 3. Check before you report, 4. Output

### Community 79 - "Community 79"
Cohesion: 0.40
Nodes (4): Boundaries, Honesty boundary, Ponytail Gain, Scoreboard

### Community 80 - "Community 80"
Cohesion: 0.40
Nodes (4): 1. Understand first, 2. Look for, 3. Check before you report, 4. Output

### Community 81 - "Community 81"
Cohesion: 0.40
Nodes (4): Before you write, Levels, Ponytail, The smallest complete change

### Community 82 - "Community 82"
Cohesion: 0.50
Nodes (3): Before you write, Ponytail, lazy senior dev mode, The smallest complete change

### Community 83 - "Community 83"
Cohesion: 0.50
Nodes (3): Before you write, Ponytail, lazy senior dev mode, The smallest complete change

### Community 84 - "Community 84"
Cohesion: 0.50
Nodes (3): Before you write, Ponytail, lazy senior dev mode, The smallest complete change

### Community 85 - "Community 85"
Cohesion: 0.50
Nodes (4): Automated compatibility check, Client source check, Cursor 3.20.17 on Windows, 2026-09-14, Live session check, Verification record

### Community 86 - "Community 86"
Cohesion: 0.33
Nodes (4): Behavior, Coexistence with `.cursor/rules/ponytail.mdc`, Limitations, Task

### Community 87 - "Community 87"
Cohesion: 0.50
Nodes (3): Deep Clone, With Ponytail, Without Ponytail

### Community 88 - "Community 88"
Cohesion: 0.50
Nodes (3): Group By, With Ponytail, Without Ponytail

### Community 89 - "Community 89"
Cohesion: 0.50
Nodes (3): Infinite Scroll, With Ponytail, Without Ponytail

### Community 90 - "Community 90"
Cohesion: 0.50
Nodes (3): Modal Dialog, With Ponytail, Without Ponytail

### Community 91 - "Community 91"
Cohesion: 0.50
Nodes (3): Number Formatting, With Ponytail, Without Ponytail

### Community 92 - "Community 92"
Cohesion: 0.50
Nodes (3): URL Parameters, With Ponytail, Without Ponytail

### Community 93 - "Community 93"
Cohesion: 0.50
Nodes (4): csvRow(), field(), stamp(), two()

### Community 94 - "Community 94"
Cohesion: 0.50
Nodes (3): Before you write, Ponytail, lazy senior dev mode, The smallest complete change

### Community 95 - "Community 95"
Cohesion: 0.50
Nodes (3): Boundaries, Output, Scan

### Community 96 - "Community 96"
Cohesion: 0.50
Nodes (3): Boundaries, Output, Scan

### Community 97 - "Community 97"
Cohesion: 0.50
Nodes (3): Before you write, Ponytail, lazy senior dev mode, The smallest complete change

## Knowledge Gaps
- **1 isolated node(s):** `RFC-4180`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 811 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Cursor hooks` connect `Community 17` to `Community 85`, `Community 21`, `Community 86`, `Community 30`?**
  _High betweenness centrality (0.167) - this node is a cross-community bridge._
- **What connects `RFC-4180` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.06191222570532915 - nodes in this community are weakly interconnected._
- **Why does `Limitations` connect `Community 86` to `Community 17`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.03125 - nodes in this community are weakly interconnected._
- **Why does `Task` connect `Community 86` to `Community 0`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.08788159111933395 - nodes in this community are weakly interconnected._