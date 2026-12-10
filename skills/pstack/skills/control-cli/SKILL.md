---
name: control-cli
description: "Drive a CLI or TUI to prove behavior: run the command, feed input, assert exit codes and output. Use when the change lives on the command line."
disable-model-invocation: true
---

# control-cli

Prove the command-line surface with exit codes and output, not with a guess.

## Procedure

1. Find the invocation: a package script, a bin path, or a binary. Record the exact command line.
2. Run it with `pwsh` and capture the exit code, stdout, and stderr separately. In PowerShell: `$out = & cmd @args 2>&1; $LASTEXITCODE`.
3. Feed interactive prompts through stdin (`echo ... | cmd`) or a scripted expect loop. For a full TUI or a PTY-dependent program, use the REA `capture_process_scenario` tool when it is mounted.
4. Assert on the exit code plus a specific string or absence of an error line. "It ran" is not a result.
5. Bound every run: a timeout, no unbounded daemon, and kill any background job you started.
6. Report: command, exit code, the key output lines, artifact paths, and anything that stayed unverified.
