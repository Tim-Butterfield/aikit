# End-to-end example

This is one complete aikit run on a small Git repository. Every command shown is real and
every output block is what that command printed, from aikit 0.1.0 on macOS. The
repository's absolute location is shown as `/work/demo`, the MCP messages are laid out over
several lines, and two long outputs are shortened where the text says so; nothing else is
changed. The handoff report in step 5 is the agent's own text, not aikit output.

The run covers the cycle an agent or a person follows for one unit of work:

1. anchor the starting point;
2. make the change;
3. discover what changed, inventory the repository and bundle the change for review;
4. validate the result with a governed script;
5. hand off a report that names exactly what ran and where the evidence is.

It then shows a refusal and its recovery, an ordinary failure for contrast, and the same
validation through the MCP server.

## The repository

`/work/demo` is a fresh Git repository with one commit holding two files:

- `README.md` — `# demo`, a blank line, and `A tiny repository for the aikit walkthrough.`
- `notes.txt` — `unchanged during the batch`

Setup prepares `.aikit/` and adds local ignore coverage:

```sh
aikit init --json
```

```json
{
  "schema_version": 1,
  "kind": "aikit.repo_init",
  "repo_root": "/work/demo",
  "vcs": "git",
  "aikit_dir": ".aikit",
  "temp_dir": ".aikit/temp",
  "created_dirs": [
    ".aikit",
    ".aikit/temp"
  ],
  "aikit_ignored": true,
  "ignore_source": ".git/info/exclude",
  "info_exclude_updated": true,
  "actions": [
    "created .aikit/",
    "created .aikit/temp/",
    "added /.aikit/ to .git/info/exclude"
  ],
  "blocked_state": null
}
```

## 1. Anchor the starting point

```sh
aikit batch start --json
```

```json
{
  "anchor": {
    "aikit_version": "0.1.0",
    "anchor_id": "20261216-194952-cf84125",
    "created_at": "2026-12-16T19:49:52Z",
    "filesystem_anchor_time": "2026-12-16T19:49:52Z",
    "git_branch": "main",
    "git_head": "cf84125e5f115bae945be28689c4e7a8853ae431",
    "kind": "aikit.batch_anchor",
    "repo_root": "/work/demo",
    "schema_version": 1
  },
  "anchor_path": ".aikit/outputs/batches/20261216-194952-cf84125.json"
}
```

The anchor-scoped commands later on (`batch changed`, `review generate`) take `anchor_path`
from this output rather than guessing a file name.

## 2. The unit of work

One tracked file is edited and one new, untracked file is created:

- `README.md` gains the line `See todo.md for release notes.`
- `todo.md` is created containing `- write release notes`

`notes.txt` is not touched.

## 3. Discover, inventory, bundle

### What changed since the anchor

```sh
aikit batch changed --anchor .aikit/outputs/batches/20261216-194952-cf84125.json --hash --json
```

```json
{
  "schema_version": 1,
  "kind": "aikit.batch_changed",
  "anchor": {
    "anchor_id": "20261216-194952-cf84125",
    "path": ".aikit/outputs/batches/20261216-194952-cf84125.json"
  },
  "repo_root": "/work/demo",
  "generated_at": "2026-12-16T19:49:53Z",
  "files": [
    {
      "path": "README.md",
      "status": "modified",
      "source": "anchor_mtime",
      "size_bytes": 85,
      "sha256": "181cb99017d09598687db9d9c0e32388ab121b0678dc8db83c6bc43b62e74c97"
    },
    {
      "path": "todo.md",
      "status": "modified",
      "source": "anchor_mtime",
      "size_bytes": 22,
      "sha256": "d1c9e2b5ef4892a668798252cc3c2f1f004a5c55aac6f0c6c426e0c01675da94"
    }
  ],
  "counts": {
    "total": 2,
    "created": 0,
    "modified": 2,
    "deleted": 0
  },
  "notes": [
    "Anchor-based discovery is timestamp-based: it reports existing files whose filesystem modification time is newer than the anchor file. mtime is a best-effort heuristic and may be imprecise."
  ]
}
```

What this shows:

- The untracked `todo.md` is found. Discovery compares modification times with the anchor,
  not `git status`, so a new file that Git does not yet track is still reported, provided
  no exclusion covers it: Git's ignore rules (`.gitignore`, `.git/info/exclude`), aikit's
  built-in and configured exclusion globs (build and dependency directories such as
  `target/`), and the always-excluded `.git`, `.aikit`, `.scratch` and `.claude`.
- `notes.txt` is absent because it was not modified after the anchor.
- Anchor mode reports every file as `modified`, the new one included: it sees only that a
  file's modification time is later than the anchor, not whether the file existed before.
  `created` stays 0.

### Inventory

```sh
aikit inventory repo --json
```

```json
{
  "counts": {
    "bytes": 134,
    "files": 3,
    "truncated": false
  },
  "files": [
    {
      "kind_hint": "markdown",
      "path": "README.md",
      "sha256": "181cb99017d09598687db9d9c0e32388ab121b0678dc8db83c6bc43b62e74c97",
      "size_bytes": 85
    },
    {
      "kind_hint": "text",
      "path": "notes.txt",
      "sha256": "8575d4815274e91b71e30f673671541831065d241daf171e54366db9ea58c501",
      "size_bytes": 27
    },
    {
      "kind_hint": "markdown",
      "path": "todo.md",
      "sha256": "d1c9e2b5ef4892a668798252cc3c2f1f004a5c55aac6f0c6c426e0c01675da94",
      "size_bytes": 22
    }
  ],
  "generated_at": "2026-12-16T19:49:53Z",
  "git_head": "cf84125e5f115bae945be28689c4e7a8853ae431",
  "inventory_id": "20261216-194953-cf84125",
  "kind": "aikit.repo_inventory",
  "repo_root": "/work/demo",
  "schema_version": 1,
  "written": [
    ".aikit/outputs/inventory/20261216-194953-cf84125/inventory.json",
    ".aikit/outputs/inventory/20261216-194953-cf84125/inventory.txt"
  ]
}
```

The hashes for `README.md` and `todo.md` match the ones `batch changed` reported, so the two
records describe the same file contents.

### Review bundle

```sh
aikit review generate --anchor .aikit/outputs/batches/20261216-194952-cf84125.json --json
```

The command writes a bundle and a manifest next to it:

```json
{
  "written": [
    ".aikit/outputs/reviews/20261216-194953-cf84125/review_bundle.txt",
    ".aikit/outputs/reviews/20261216-194953-cf84125/manifest.json"
  ]
}
```

That is an excerpt; the command's full JSON output repeats the manifest below.

`manifest.json`:

```json
{
  "schema_version": 1,
  "kind": "aikit.review_bundle",
  "review_id": "20261216-194953-cf84125",
  "repo_root": "/work/demo",
  "git_head": "cf84125e5f115bae945be28689c4e7a8853ae431",
  "aikit_version": "0.1.0",
  "generated_at": "2026-12-16T19:49:53Z",
  "inputs": {
    "mode": "changed_since_anchor",
    "anchor_path": ".aikit/outputs/batches/20261216-194952-cf84125.json",
    "anchor_id": "20261216-194952-cf84125",
    "enhanced_discovery": false,
    "files": [
      "README.md",
      "todo.md"
    ]
  },
  "limits": {
    "max_file_bytes": null,
    "max_total_bytes": null,
    "max_file_lines": null
  },
  "files": [
    {
      "path": "README.md",
      "size_bytes": 85,
      "sha256": "181cb99017d09598687db9d9c0e32388ab121b0678dc8db83c6bc43b62e74c97",
      "included": true,
      "truncated": false,
      "lines_included": 5,
      "bytes_included": 85,
      "omitted_reason": null,
      "cap_hit": null,
      "source": "anchor_mtime"
    },
    {
      "path": "todo.md",
      "size_bytes": 22,
      "sha256": "d1c9e2b5ef4892a668798252cc3c2f1f004a5c55aac6f0c6c426e0c01675da94",
      "included": true,
      "truncated": false,
      "lines_included": 1,
      "bytes_included": 22,
      "omitted_reason": null,
      "cap_hit": null,
      "source": "anchor_mtime"
    }
  ],
  "bundle_path": "review_bundle.txt",
  "embedded_manifest": false,
  "sidecar_manifest": true,
  "totals": {
    "files_total": 2,
    "files_included": 2,
    "files_omitted": 0,
    "bytes_included": 107
  }
}
```

`review_bundle.txt`:

````text
# aikit Review Bundle

Repo: /work/demo
HEAD: cf84125e5f115bae945be28689c4e7a8853ae431
Generated: 2026-12-16T19:49:53Z

## Files

### README.md
SHA-256: 181cb99017d09598687db9d9c0e32388ab121b0678dc8db83c6bc43b62e74c97
Size: 85
Truncated: false

```text
# demo

A tiny repository for the aikit walkthrough.

See todo.md for release notes.
```

### todo.md
SHA-256: d1c9e2b5ef4892a668798252cc3c2f1f004a5c55aac6f0c6c426e0c01675da94
Size: 22
Truncated: false

```text
- write release notes
```
````

The bundle is what a reviewer reads. The manifest is what a program checks: which files were
included, whether any cap truncated or omitted one, and the hash of each.

## 4. Validate with a governed script

The validation script is `.aikit/temp/check.sh`, inside the allowed script location:

```sh
set -eu
test -f todo.md
grep -q 'release notes' README.md
echo 'check passed: todo.md present, README links it'
```

Check the policy without running anything:

```sh
aikit script check .aikit/temp/check.sh --json
```

```json
{
  "schema_version": 1,
  "kind": "aikit.script_check",
  "repo_root": "/work/demo",
  "script_path": ".aikit/temp/check.sh",
  "resolved_script_path": ".aikit/temp/check.sh",
  "interpreter": "/bin/sh",
  "detected_runner": "sh",
  "detection_source": "extension_map",
  "used_shebang": false,
  "used_extension_map": true,
  "argv": [
    "/bin/sh",
    ".aikit/temp/check.sh"
  ],
  "require_clean": false,
  "allow_dirty": true,
  "executed": false,
  "output_created": false,
  "accepted": true,
  "blocked_state": null,
  "detail": null
}
```

Then run it:

```sh
aikit script run .aikit/temp/check.sh --json
```

```json
{
  "allow_dirty": true,
  "argv": [
    "/bin/sh",
    ".aikit/temp/check.sh"
  ],
  "blocked_state": null,
  "cwd": "/work/demo",
  "detected_runner": "sh",
  "detection_source": "extension_map",
  "duration_ms": 6,
  "executed": true,
  "exit_code": 0,
  "exit_code_source": "interpreter",
  "finished_at": "2026-12-16T19:49:53Z",
  "git_head_after": "cf84125e5f115bae945be28689c4e7a8853ae431",
  "git_head_before": "cf84125e5f115bae945be28689c4e7a8853ae431",
  "interpreter": "/bin/sh",
  "kind": "aikit.script_run",
  "repo_root": "/work/demo",
  "require_clean": false,
  "run_id": "20261216-194953-cf84125",
  "schema_version": 1,
  "script_copy_path": "script.sh",
  "script_path": ".aikit/temp/check.sh",
  "script_sha256": "c9c1045668df4670a8c9f9a316b27be1926f5f5cf28c957015c27d542b665f48",
  "started_at": "2026-12-16T19:49:53Z",
  "stderr_path": "stderr.txt",
  "stdout_path": "stdout.txt",
  "used_extension_map": true,
  "used_shebang": false,
  "vcs": "git",
  "written": [
    ".aikit/outputs/runs/20261216-194953-cf84125/script.sh",
    ".aikit/outputs/runs/20261216-194953-cf84125/stdout.txt",
    ".aikit/outputs/runs/20261216-194953-cf84125/stderr.txt",
    ".aikit/outputs/runs/20261216-194953-cf84125/run.json"
  ]
}
```

`stdout.txt` in the run directory holds `check passed: todo.md present, README links it`.

- `exit_code_source` is `interpreter`, so `exit_code: 0` means the script succeeded, not
  only that it ran.
- `git_head_before` and `git_head_after` are equal, so the script made no commit.
- The run directory keeps a copy of the exact script that ran, with its SHA-256.

## 5. Hand off

aikit does not write this step. The agent composes the report for the next person or agent
from the outputs above, naming what ran, the result and the evidence, and nothing more:

```text
Unit of work: anchor 20261216-194952-cf84125 at HEAD cf84125 (main).
Changed since anchor: README.md, todo.md (todo.md is new and untracked).
Review bundle: .aikit/outputs/reviews/20261216-194953-cf84125/review_bundle.txt
  manifest.json: 2 of 2 files included, none truncated or omitted.
Validation: aikit script run .aikit/temp/check.sh → exit 0 (exit_code_source: interpreter).
  Run record: .aikit/outputs/runs/20261216-194953-cf84125/
Not covered: no build or test suite exists in this repository; no commit was made.
```

## Refusal and recovery

A blocked state is a deliberate, named refusal. This one comes from passing an anchor path
that does not exist:

```sh
aikit batch changed --anchor .aikit/outputs/batches/does-not-exist.json --json
```

Exit code 3:

```json
{
  "blocked_state": "blocked_missing_anchor",
  "exit_code": 3,
  "kind": "aikit.error",
  "message": "anchor file not found or unreadable: .aikit/outputs/batches/does-not-exist.json",
  "ok": false,
  "schema_version": 1
}
```

The named state says what to fix: supply an anchor that exists. List the anchors instead of
guessing one:

```sh
aikit batch list --json
```

```json
{
  "schema_version": 1,
  "kind": "aikit.batch_list",
  "repo_root": "/work/demo",
  "output_root": ".aikit/outputs",
  "generated_at": "2026-12-16T19:49:53Z",
  "anchors": [
    {
      "schema_version": 1,
      "kind": "aikit.batch_anchor",
      "anchor_id": "20261216-194952-cf84125",
      "path": ".aikit/outputs/batches/20261216-194952-cf84125.json",
      "created_at": "2026-12-16T19:49:52Z",
      "repo_root": "/work/demo",
      "git_branch": "main",
      "git_head": "cf84125e5f115bae945be28689c4e7a8853ae431",
      "filesystem_anchor_time": "2026-12-16T19:49:52Z",
      "aikit_version": "0.1.0"
    }
  ],
  "skipped": [],
  "counts": {
    "total": 1,
    "skipped": 0
  },
  "blocked_state": null
}
```

Retry with the listed `path`:

```sh
aikit batch changed --anchor .aikit/outputs/batches/20261216-194952-cf84125.json --json
```

The retry exits 0 and reports the same two files as in step 3, without hashes this time
because `--hash` was not passed.

When more than one anchor exists, choosing among them is the caller's decision. aikit lists
them and never picks one on the caller's behalf.

## An ordinary failure, for contrast

Here a regular file named `blocker` stands where an output directory must be created:

```sh
aikit batch start --output blocker/sub --json
```

Exit code 1:

```json
{
  "blocked_state": null,
  "exit_code": 1,
  "kind": "aikit.error",
  "message": "failed to create output dir /work/demo/blocker/sub/batches: Not a directory (os error 20)",
  "ok": false,
  "schema_version": 1
}
```

`blocked_state` is `null`, so this is an ordinary failure (here an I/O error), not one of
aikit's named refusals. A caller branches on that field and never has to parse `message`.

## The same validation over MCP

`aikit mcp` serves the same script runner to an MCP client over stdio. These are the
JSON-RPC messages exchanged, one per line on the wire, shown formatted. After `initialize`
the client sends the `notifications/initialized` notification, which has no response.

`initialize`:

```json
{"jsonrpc": "2.0", "id": 1, "method": "initialize",
 "params": {"protocolVersion": "2025-11-25", "capabilities": {},
            "clientInfo": {"name": "walkthrough", "version": "1"}}}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": { "tools": {} },
    "serverInfo": { "name": "aikit", "version": "0.1.0" },
    "instructions": "aikit runs shell scripts locally. Call `list_runners` first and pass an exact runner name to `run` — the runner is required and never inferred. `cwd` must be an absolute existing directory. A non-zero exit code is a successful call. Cancelling a run does not stop the script; only its timeout does. Call `agents_md` for the full agent guide, including the `aikit` CLI reachable from inside a `run` call."
  }
}
```

`tools/call` for `run`, with the same script as step 4:

```json
{"jsonrpc": "2.0", "id": 2, "method": "tools/call",
 "params": {"name": "run", "arguments": {
   "runner": "sh",
   "script": "set -eu\ntest -f todo.md\ngrep -q 'release notes' README.md\necho 'check passed: todo.md present, README links it'\n",
   "cwd": "/work/demo"}}}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      { "type": "text", "text": "<the structuredContent object below, as a JSON string>" }
    ],
    "structuredContent": {
      "argv_flags": [],
      "containment": "process_group",
      "duration_ms": 10,
      "exit_code": 0,
      "exit_code_epilogue": null,
      "exit_code_source": "interpreter",
      "program": "/bin/sh",
      "runner": "sh",
      "stderr": "",
      "stderr_truncated": false,
      "stdout": "check passed: todo.md present, README links it\n",
      "stdout_truncated": false,
      "stop_reason": "exited"
    },
    "isError": false
  }
}
```

The `text` content block carries the same object as `structuredContent`, serialized, for
clients that read only text. It is abbreviated above.

### CLI and MCP side by side

| | `aikit script run` | MCP `run` |
| --- | --- | --- |
| Script source | A file under `.aikit/temp/`, `.scratch/work/temp/` or `.scratch/work/outputs/`, or `-` for stdin | The `script` argument of the call |
| Runner | `--runner`, else the configured extension map, then the shebang, then the built-in extension map (`--runner` required for stdin) | Required on every call; never inferred |
| Root | Required: a `.git`, `.hg` or `.aikit` root | Not required; `cwd` is any absolute directory |
| Record | Run directory under `.aikit/outputs/runs/` | None; the result is the tool response |
| Exit status | `exit_code` plus `exit_code_source` | `exit_code` plus `exit_code_source` and `stop_reason` |
| Bounds | No timeout; runs until the script exits | Timeout (default 120 s) and output cap (default 32 MiB) |

Both report `exit_code_source: interpreter` here, so `exit_code: 0` is trustworthy in both.
A non-zero exit over MCP is still a successful tool call (`isError: false`). Only a call
that could not run, such as an unknown runner, is a tool error.

Any MCP client from any vendor sends these same messages, and aikit has no knowledge of
which client is on the other end. The batch, inventory and review commands are not MCP
tools. A client reaches them by calling the `aikit` CLI from inside a `run` script, and
they then write their usual records under `.aikit/outputs/`.
