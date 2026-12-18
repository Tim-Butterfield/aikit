# Case study: one consent point per command set

This page explains the problem aikit's script runner solves, the agent setup that makes
agents use it, and what four weeks of real use show. The usage figures come from the
author's own machine: one developer, Claude Code agents, and the observation window stated
with each number.

## The problem: approving commands one shape at a time

In its default (manual) permission mode, a coding agent such as Claude Code asks before it
runs a shell command unless an allow rule covers it or the command is one it treats as
built-in read-only. Allow rules match a command prefix, such as `Bash(git status:*)`. So a
variation outside the prefixes you have granted can prompt again:
- `git -C ../repo status` does not match a `git status` rule;
- a pipe or a `cd` prefix adds commands that need their own match.

Agents invent such variations constantly, and an "always allow" answer adds a rule for the
one shape it was asked about.

Two easy fixes are both unsafe:

- **A broad grant** such as `Bash(*)` or `Bash(git *)` stops the prompts by giving away
  the approval altogether, including for pushes and deletions.
- **An installer that adds allow rules silently** grants permissions nobody chose.

What accumulates instead are allow lists full of one-off rules. Across 30 settings files
on the author's machine there are about 900 Bash allow rules. About 375 of them are exact
one-off text, such as:

- 17 near-identical variants of one PDF-rendering command;
- several `echo "<label> exit=$?"` rules;
- fragments such as `fi` and `done`, left behind when a multi-line command was approved
  piece by piece.

A rule in an instruction file does not fix this either. Before the hook described below
was in use, the convention of putting command sets in a script had to be repeated again
and again: about 30 reminders in the month before aikit existed, then about 25
restatements of the aikit rule in the ten days after it was written. Agents forgot it
between sessions, and a freshly started subagent sees its brief, not the reminders typed
earlier in the chat.

## The setup: runner, rule and hook

Three parts work together. Each one alone fell short.

### 1. One executable that runs a whole command set

`aikit script run <file>` runs a script from an ignored local folder (`.aikit/temp/`).
Approving that one call approves the whole set of commands in the file, so the shape the
agent's permission system sees can stay the same. The convention below uses
`aikit script run .aikit/temp/<name>.<ext> --json`, where the extension (`.sh`, `.py`,
...) names the language. The runner also records each run under
`.aikit/outputs/runs/<id>/`: a copy of the script, its stdout and stderr, and `run.json`
with the exit code, timings and Git `HEAD` before and after.

**Do not allowlist `aikit script run`.** It runs arbitrary code, so the per-run approval
(or, in an auto-approval mode, the client's per-call decision) is the consent point. The
gain is one decision per command *set* instead of one per command shape, not zero
decisions.

### 2. A rule in the agent's instructions

A global instruction (for Claude Code, `~/.claude/CLAUDE.md`) states the convention:

```markdown
Any set of shell commands (a chain with && || ; | or &, a loop, a heredoc, command or
process substitution, or several lines) MUST be written to a script in .aikit/temp/ with
the extension of its language (.sh, .py, ...) and run as ONE call:
    aikit script run .aikit/temp/<name>.<ext> --json
Only a single call to a single executable may be a direct shell call.
Run plain `git <subcommand>` in the current repository; never `git -C <path>`. To work in
another repository, put the git commands in a script.
Read results from .aikit/outputs/runs/<id>/stdout.txt.
```

### 3. A hook that enforces the rule

A `PreToolUse` hook refuses direct shell calls whose text shows a command set, and its
refusal message tells the agent what to do instead. This is what changes agent behavior by
default, including for subagents that never saw the reminders. A representative
Claude Code configuration:

```json
{
  "permissions": {
    "allow": ["Bash(git status:*)", "Bash(git diff:*)", "Bash(git log:*)"]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "python3 /path/to/command-set-guard.py" }]
      }
    ]
  }
}
```

Prefix rules like these accept any arguments. `git diff --output=<file>` and
`git log --output=<file>` write a file, so the rules above are convenience grants for
commands you trust, not a guarantee of read-only behavior. For strictly read-only rules,
list exact commands.

And a minimal guard. It drops quoted text so that `grep -E 'a|b'` passes, then refuses
chains, pipes, sequences, background jobs, heredocs, loops, command and process
substitution, several lines, and the common forms of `git -C` (which slips past allow
rules written as `git <subcommand>`):

```python
#!/usr/bin/env python3
import json, re, shlex, sys

def structural(cmd):
    """Drop quoted spans and escaped characters; keep only shell structure."""
    out, i, n = [], 0, len(cmd)
    while i < n:
        c = cmd[i]
        if c == "'":                      # single quotes: literal to the next '
            j = cmd.find("'", i + 1)
            i = n if j == -1 else j + 1
        elif c == '"':                    # double quotes: honor \" inside
            i += 1
            while i < n and cmd[i] != '"':
                i += 2 if cmd[i] == "\\" else 1
            i += 1
        elif c == "\\":                   # escaped character outside quotes
            i += 2
        else:
            out.append(c)
            i += 1
    return "".join(out)

# git global options that take their value as the next word
GIT_OPTS_WITH_VALUE = {"-c", "--git-dir", "--work-tree", "--namespace",
                       "--config-env", "--super-prefix", "--exec-path"}

def git_dash_c(cmd):
    """True if a git command passes -C before its subcommand."""
    try:
        words = shlex.split(cmd)          # keeps quoted option values as words
    except ValueError:
        words = cmd.split()
    for i, w in enumerate(words):
        if w.rsplit("/", 1)[-1] != "git":
            continue
        j = i + 1
        while j < len(words):
            arg = words[j]
            redirect = re.match(r"^\d*(>>?|<|>&|&>)(.*)$", arg)
            if redirect:                       # e.g. 2>/dev/null or 2> /dev/null
                j += 1 if redirect.group(2) else 2
                continue
            if not arg.startswith("-"):
                break                          # reached the subcommand
            if arg.startswith("-C"):
                return True
            j += 2 if arg in GIT_OPTS_WITH_VALUE else 1
    return False

try:
    data = json.load(sys.stdin)
except Exception:
    sys.exit(0)  # fail open: a broken guard must not break the shell tool
cmd = (data.get("tool_input") or {}).get("command", "")
s = structural(cmd)
checks = [
    ("chain", s, r"&&|\|\|"),
    ("pipe", s, r"(?<!\|)\|(?!\|)"),
    ("sequence", s, r";"),
    ("background job", s, r"(?<![&>|])&(?![&>])"),
    ("heredoc", s, r"(?<!<)<<(?!<)"),  # not a <<< here-string
    ("loop", s, r"^\s*(for|while|until)\s"),
    ("command substitution", cmd, r"\$\(|`"),  # checked on the raw text: "$(...)" runs
    ("process substitution", s, r"[<>]\("),
]
reasons = [name for name, text, pat in checks if re.search(pat, text)]
if git_dash_c(cmd):
    reasons.append("git -C")
if len([ln for ln in cmd.splitlines() if ln.strip()]) > 1:
    reasons.append("several lines")
if reasons:
    print("BLOCKED: command set (" + ", ".join(reasons) + "). Write it to "
          ".aikit/temp/<name>.<ext> (.sh, .py, ...) and run: "
          "aikit script run .aikit/temp/<name>.<ext> --json", file=sys.stderr)
    sys.exit(2)  # exit 2 refuses the call and shows stderr to the agent
```

This is a text heuristic, not a shell parser. It sees only the structure of the outer
command text:

- A command set passed as a quoted string, such as `bash -c 'a; b'`, passes, because the
  quoted program is dropped before the checks.
- It refuses a literal `$(` or backtick even inside single quotes, and an arithmetic
  expansion such as `$((1<<2))` as if it were a substitution or a heredoc.
- It also refuses `git -C` appearing as a plain argument, as in `echo git -C path`, and
  it misses `git` reached through a shell alias or a variable, as in `$GIT -C path`.
- Unreadable JSON input exits 0 and allows the call. An uncaught error later in the
  script exits 1, which does not block: the normal permission flow applies. A wrong
  pattern can still refuse a valid command.

That is a deliberate trade: it is a convention enforcer, not a security control.

## Before and after

These are composites of refusals seen in the transcripts, described rather than quoted.

| The agent tried | The hook said | The agent then |
|---|---|---|
| A multi-line inline Python snippet to rewrite a data file | Several lines | Wrote the snippet to `.aikit/temp/`, ran it with `aikit script run`, and read `stdout.txt`. About 7 seconds later the work was done, recorded, and approved as one call. |
| `git -C <other-repo> merge --ff-only <branch>` | `git -C` | Put the merge in a script with its checks, so the merge and the checks ran and were recorded together. |
| `aikit script run .aikit/temp/x.sh --json > /dev/null; cat <run>/stdout.txt` | Sequence | Ran `aikit script run` alone, then read `stdout.txt` with the file-read tool. |
| `grep -rn pattern src \| head -20` | Pipe | Used the built-in search tool instead. No script was needed. |
| A `for` loop that waits for a CI output file | Loop | Wrote a short wait script with a time limit, run through aikit. |

## Evidence from real use

**Window:** 2026-11-20 to 2026-12-18, every Claude Code transcript on the author's
machine. That is 1,145 main sessions plus 1,022 subagent transcripts. The approval
setting for these sessions was an auto-approval mode: a classifier, not a person,
approved most calls. These numbers therefore show what agents did under the hook. They do
not count prompts saved.

| Measure | Count |
|---|---|
| Shell (Bash) calls | 59,407 |
| aikit calls | 14,613 (14,294 of them `script run`, 24% of all shell calls) |
| aikit calls not within the 4 tool calls after a refusal | 13,842 (94.7%) |
| Hook refusals | 1,969 (about 1 per 30 shell calls): 1,628 command sets, 341 `git -C` |

What the agent did right after a refusal:

| Next step | Count |
|---|---|
| Rewrote it as a single command | 933 |
| Switched to a built-in tool (read, search, edit) | 534 |
| Wrote an aikit script | 409 |
| Called aikit | 70 |
| Used another tool (a monitor, tool search, a subagent handback, notifications, stopping a task, a web fetch) | 13 |
| Gave up or the session ended | 6 |
| Stopped and waited for the user | 4 |

Two findings stand out:

- **Agents use the runner without being pushed.** About 95% of aikit calls came outside
  the 4 tool calls that followed a refusal. A refusal earlier in a session can still have
  shaped later habits, so this is consistent with the convention being adopted, not
  proof of a motive.
- **Subagents do most of the work.** Delegated subagent transcripts hold about 85% of the
  aikit calls and about 89% of the refusals. Counting main sessions alone would show about
  a seventh of the aikit calls and a tenth of the refusals. In the busiest repository,
  subagents were refused somewhat more often than main sessions (about 1 per 28 shell
  calls, against 1 per 41), but followed the convention without anyone repeating the
  rule to them.

### A repository observed from its first day

One product repository (a mobile and desktop app) and its companion website were both
started inside the window. So the transcripts cover their whole history, not a slice:

| | App repository | Website repository |
|---|---|---|
| Prompts typed by the developer | 638 | 184 |
| Prompts that mention aikit, permissions or hooks | 0 | 0 |
| Main sessions / subagent transcripts | 26 / 574 | 3 / 47 |
| Shell calls | 50,473 | 1,275 |
| aikit calls | 12,784 | 397 |
| Hook refusals | 1,746 | 35 |

Across both repositories:

- There were 13,181 aikit calls, 94.6% of them outside the 4 tool calls after a refusal.
- There was about 1 refusal per 29 shell calls.
- In more than 800 prompts the developer never had to repeat the convention.
- In the app repository, delegated subagents made 96% of the aikit calls.

The scripts show what the runner was used for, beyond avoiding prompts:

- **Multi-step repository operations as one unit:**
  - merge a reviewed branch into an integration branch, then check and test;
  - commit one language's policy text per commit, with the full test suite on each exact
    tree, stopping at the first failure;
  - build a site draft, verify every file, then deploy the draft.

  `run.json` records `HEAD` before and after, so a run that committed is visible as one.
- **Long builds and test suites.** Local full-CI runs took up to 25 minutes, and
  multi-round review loops took up to about 7 minutes each. Each produced one record with
  its exit code and output.
- **Reviews by other AI tools.** About 330 scripts called other AI reviewers' helpers.
  Several ran review rounds in parallel.
- **Platform builds and device tests,** with their evidence files kept beside the run
  records.
- **Bounded waits.** About 100 short scripts wait for CI or reviewer output with a time
  limit, because the hook refuses shell loops in direct calls.
- **Secrets kept off the command line.** A script read an API key from the system
  keychain into memory, so the key never appeared in a command the transcript recorded.
- **Deterministic data transforms.** About 1,180 small Python scripts handle localization
  tables, hashing and batch text processing.

### An unrestricted baseline

8 runs (Claude Code and Codex, on small sandboxed fixture repositories) were made with no
hook and no rule. Every run completed every task. This is a baseline only:
- there was no matching run with the guard, so it does not measure what the convention
  costs or gains in capability or quality;
- the fixtures were too easy to show quality differences anyway.

The case for the convention rests on consent and the record, not on better outcomes.

## What it costs, and the limits

- **One extra step per refusal,** about once per 30 shell calls.
- **Single commands that run a temp file directly** (for example `python3
  .aikit/temp/x.py`) pass the hook, because they are one command. They leave no run
  record.
- **Script clutter.** The app repository accumulated about 5,800 files in `.aikit/temp/`
  in four weeks, mostly with terse names. Nothing cleans that folder automatically; add a
  cleanup step to your routine.
- **Run records are pruned.** By default `script run` keeps the newest 100 run directories
  and deletes older ones. Only `runs/` is pruned, and `output.retain_runs` changes the
  number (`0` keeps everything).
  - The app repository made about 12,800 aikit calls in four weeks, nearly all of them
    script runs.
  - Its newest 100 records reached back only two weeks, so none survives from its busiest
    week.
  - In a busy repository, raise the setting in `.aikit/config.json`, or treat the scripts
    themselves as the long-term record:

  ```json
  { "output": { "retain_runs": 2000 } }
  ```

- **The CLI runner has no timeout.** `aikit script run` waits for the script to finish.
  Put time limits inside the script, or rely on the agent tool's own limit. The MCP `run`
  tool is different: it always applies a timeout (default 120 s, at most 1 h).
- **A record holds the status the interpreter reported, not proof of success.** For
  PowerShell and `cmd` script files you write, `exit_code_source` is `unpropagated`, and 0
  can follow a failed command. A script supplied on stdin gets an appended status epilogue
  (`epilogue`). That is reliable for native commands, but a failing cmdlet or an early
  `exit` bypasses it. Check `exit_code_source` and read `stdout.txt` and `stderr.txt`, which
  also say why a run failed.
- **Not a sandbox.** The runner and the hook reduce accidental and unapproved execution.
  They do not make a script safe. See [SECURITY.md](../SECURITY.md).

## The contracts in brief

- **CLI, `aikit script run <file>`.**
  - **Location.** The script must sit under an allowed input location: `.aikit/temp/`,
    `.scratch/work/temp/` or `.scratch/work/outputs/`.
  - **Runner.** It is detected from `--runner`, config, the shebang or the extension.
  - **Forbidden-pattern scan.** An accident guard, not a boundary.
  - **JSON output.** With `--json`, a command that runs emits exactly one JSON document on
    stdout, on success and on failure. A malformed command line (exit 2) usually emits
    none, because the argument parser stops first. A `--cwd` directory aikit cannot enter
    is the exception, and does emit a record.
  - **Exit codes.** An executed script's own exit code is passed through, including 3. A
    policy refusal exits 3 with a named `blocked_state`. So tell them apart by the JSON
    record: a refusal is `kind: aikit.error` with `blocked_state` set.
  - Full contract: [CLI spec](aikit-cli-spec.md) and the README's script section.
- **MCP, `aikit mcp`.**
  - The `run` tool takes the script in the call itself, so nothing is written into the
    repository and no run record is kept.
  - The runner is required on every call, and the timeout and output limits always apply.
  - Approval is the MCP client's job: aikit adds no prompt.
  - Full contract: [AGENTS.md](../AGENTS.md) and the README's MCP section.

## Reproduce the setup

1. Install aikit and check readiness in a repository: `aikit doctor`, then `aikit init`
   if doctor reports a gap.
2. Add the rule to your agent's global instruction file, and the hook to its settings, as
   above.
   - Allowlist the commands you trust with any arguments, or exact read-only commands.
   - Do not allowlist `aikit script run`.
3. Give the agent a task that needs several commands, and watch for one call of the form
   `aikit script run .aikit/temp/<name>.<ext> --json` instead of a chain.
4. For a verify-only step on a committed tree, use `--require-clean`, which refuses to run
   when the tracked tree is dirty (modified, staged or deleted tracked files; untracked
   files do not count).
5. To see the full workflow with real output, including a refusal and its recovery, follow
   [the end-to-end example](end-to-end-example.md).
