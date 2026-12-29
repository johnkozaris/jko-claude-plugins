# Machine Cleanup

A discovery-first audit of a macOS or Linux developer machine when the disk is
full, RAM and swap are maxed, or something is eating the CPU. It investigates
first and cleans only what you approve.

It knows where coding agents hide the weight: Claude Code, Copilot CLI, Codex,
Antigravity and Cursor transcripts, agent scratch builds in `/tmp`, duplicated
VM bundles, build caches, toolchains, containers, emulators and local AI
models. It checks `git status`, open file locks and running processes before it
proposes deleting anything, and it never deletes tracked source or unpushed work.

## Use

Claude Code exposes the skill as `/machine-cleanup:clean-whole-machine`. In Copilot
CLI, ask Copilot to use the `clean-whole-machine` skill. Or just tell the agent your
disk is full.

## License

MIT
