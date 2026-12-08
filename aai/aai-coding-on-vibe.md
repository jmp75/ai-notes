# Running aai-coding from Mistral Vibe — runbook distilled from a real setup session

Notation: `<user>` is your Linux username; `<workspace>` is `/home/<user>/aai-ws` (the fastws workspace); `<venv>` is `<workspace>/.venv`. This document captures the learnings of adapting Answer.AI's [aai-coding](https://github.com/AnswerDotAI/aai-coding) shared harness configuration to run under Mistral Vibe (VS Code extension and CLI). It is a distilled runbook, not a transcript: every step below was executed and verified on a fresh machine.

## 1. Background

`aai-coding` is a shared configuration repo for AI coding harnesses (Claude Code, Codex, Antigravity). Its core idea: AI agents do Python work through a **persistent kernel** (a live Python process that keeps state across turns) exposed as MCP tools, plus a toolbelt of Python "pyskills" (packages whose docstrings are their documentation, discovered via `list_pyskills()` and read via `doc()`), hash-verified editing (`exhash`), in-process search (`rgapi`), and dialogs-as-notebooks (`aidialog`). Host-level SKILL.md skills and behavioural rules are symlinked into each harness.

Vibe (VS Code extension, desktop, CLI) all run the same app server against the same `~/.vibe/` config, so one configuration serves every Vibe surface. Vibe has native equivalents for most of aai-coding's machinery: `skill_paths` for skills, AGENTS.md for rules, `[tools.bash]` allowlists for safecmd, `hooks.toml` for guards, and `[[mcp_servers]]` for the kernel server.

## 2. Prerequisites

- `uv`, Git, GitHub SSH access (`git ls-remote git@github.com:AnswerDotAI/aai-coding.git HEAD` must work; fastws clones over SSH)
- Rust toolchain + native build tools (`rustup update`); the workspace builds `exhash` and `rgapi` from source
- Mistral Vibe installed (extension and/or CLI)

## 3. Step 0 — create the fastws workspace and venv

```sh
uvx --from 'fastws-cli>=0.0.14' ws-setup --repo AnswerDotAI/aai-ws --dest /home/<user>/aai-ws
source /home/<user>/aai-ws/.venv/bin/activate
cd /home/<user>/aai-ws && ws-sync
```

Learnings:

- The README's positional form `ws-setup AnswerDotAI/aai-ws ~/aai-ws` errored with "invalid arguments" in one environment; the explicit `--repo` / `--dest` flags are the reliable form. Both are equivalent.
- SETUP.md's `~/coding-ws` is only an example destination. `<this repo>` means `<workspace>/aai-coding` — the workspace's own checkout, kept at the latest version by `ws-sync`. Use that one everywhere (skills, docs, symlinks).
- `clikernel`, `aai-pyskills`, `pyskills` and friends are PyPI packages, not workspace checkouts — `repos.txt` lists only the eight baseline repos (fastws, aai-coding, llmsurgery, ipykernel-helper, exhash, rgapi, safecmd, slopometer). Install the packages from the workspace root so fastws records them in the gitignored root `pyproject.toml` and preserves them across syncs:

  ```sh
  cd <workspace> && uv add clikernel aai-pyskills
  ```

- Verify (activated shell, workspace root):

  ```sh
  command -v python ws-sync aai-hook clikernel-mcp clikernel-hook pyskills-doc safecmd slopometer
  command -v aidialog-summary exhash-cell lnhashview-cell exhash-open rgapi-nbrg
  uv pip check
  pyskills-doc aai_pyskills.coding_patterns | head
  jupyter kernelspec list        # must show `py` (from ipymini, in the venv)
  ```

  All commands must resolve inside `<venv>/bin`. The `py` kernelspec is discoverable from the venv python even without activation (found via `sys.prefix`), which matters for MCP spawning (see step 4).

## 4. Step 1 — register the clikernel MCP server in Vibe

In `~/.vibe/config.toml`:

```toml
[[mcp_servers]]
name = "clikernel"
transport = "stdio"
command = "/home/<user>/aai-ws/.venv/bin/clikernel-mcp"
startup_timeout_sec = 30
# clikernel-mcp spawns `jupygate` by bare name at initialize, so the venv bin must be on its PATH
env = { PATH = "/home/<user>/aai-ws/.venv/bin:/home/<user>/.local/bin:/usr/local/bin:/usr/bin:/bin" }
```

Use the **absolute** venv path for `command` — GUI-launched Vibe does not inherit your shell PATH (this is the same warning SETUP.md gives for GUI-launched harnesses).

### The critical gotcha: `env.PATH`

Symptom: `/mcp` shows `clikernel: unavailable`; headless runs print `MCP server 'clikernel' failed to connect: mcp_transport_failed`.

Cause chain: Vibe spawns stdio MCP servers with a sanitized environment — the MCP SDK passes only "safe to inherit" variables (essentially `HOME`, `PATH`, `SHELL`, `TERM`, `USER` from Vibe's own process). On `initialize`, `clikernel-mcp` tries to start a local gateway via `subprocess.Popen(("jupygate", ...))` — a bare command name — which is not on that PATH, so the handshake dies with `FileNotFoundError: 'jupygate'` and Vibe reports a generic transport failure.

Fix: the `env = { PATH = ... }` entry above. The SDK **merges** config `env` over its default environment, so you only need to override `PATH` (venv `bin` first, then system dirs); `HOME` etc. are still inherited. Diagnose this class of failure by reproducing the SDK spawn directly (a small Python script using the `mcp` client with `StdioServerParameters(command=..., env=None)`) — the real exception surfaces there, while Vibe's log only shows the generic code.

Verification after a full Vibe restart (see step 8):

- `vibe -p 'OK'` from any directory prints no MCP warnings
- `/mcp` lists `clikernel` with tools: `list_kernels, create, use_kernel, delete_kernel, exec, restart, interrupt, docs` (Vibe prefixes them `mcp_clikernel_*`)
- Smoke test through the server: `create(kernel="py")`, then `exec(code="setup_check = 1")`, then `exec(code="setup_check + 1")` must return `2`; finally `delete_kernel`

## 5. Skills wiring

In `~/.vibe/config.toml`:

```toml
skill_paths = [
    "/home/<user>/src/<project>/.vibe/skills",   # your existing project skills, if any
    "/home/<user>/aai-ws/aai-coding/skills",      # point at the workspace checkout
]
```

Learnings:

- `skill_paths` (and `enabled_skills` / `disabled_skills`) are **top-level** keys. Putting them under a `[skills]` table makes Vibe ignore them with the warning `` `skills` is not a Vibe setting `` — this was silently in effect before.
- TOML ordering gotcha: bare keys must appear **before the first `[[...]]` array-of-tables** in the file, otherwise they attach to the previous array element (Vibe then warns e.g. `` `mcp_servers[0].skill_paths` is not a Vibe setting ``).
- `enabled_skills` is an **allowlist**: once it actually applies, it hides every skill not listed (including built-ins). Unless you want that, omit it — all discovered skills stay enabled.
- The aai-coding skills use frontmatter names that differ from directory names (`clikernel/` → `kernel-notebook-editing`, `notebook-dialog-editing/` → `cli-notebook-editing`); Vibe resolves by frontmatter `name`.
- `better_swarm` is Antigravity-specific and its underscore name fails Vibe's skill-name validation (`^[a-z0-9]+(-[a-z0-9]+)*$`), producing one harmless startup warning per session. Leave it; nothing to fix without editing the upstream repo.

## 6. Behavioural rules (prompts/core.md)

- Symlink or copy `<workspace>/aai-coding/prompts/core.md` to `~/.vibe/AGENTS.md`. Vibe loads `~/.vibe/AGENTS.md` at startup in every session, on every surface.
- Do **not** replace Vibe's system prompt with `prompts/sysp.md` / `codex-sysp.md`: they are written for Claude's/Codex's channel model. Vibe supports custom `system_prompt_id` from `~/.vibe/prompts/*.md`, but replacing the built-in prompt risks Vibe's own tool-use conventions; AGENTS.md is the right vehicle.
- One rule in `core.md` mandates `file:///abs/path` links in replies; in the VS Code renderer, portable `[name](/abs/path)` markdown reads better. Adjust that line to taste.
- The always-on kernel rules (`prompts/kernel.md`) have no Vibe equivalent file type, but AGENTS.md is always in context, so merging them there works.

## 7. Permissions, hooks, and what does not port

- **safecmd** → Vibe native: `[tools.bash] allowlist` / `allowlist_extra` in `config.toml` (plus `outside_workdir`, denylists, per-tool `permission`). No plugin needed; Vibe's foreign-plugin adapter only imports skills/MCP from Claude plugins anyway.
- **aai-hook subcommands are not portable verbatim**: they parse Claude/Codex/Antigravity hook JSON payloads, not Vibe's `hooks.toml` wire protocol. Options: skip them, or write small adapters. The one guard worth porting is "no native file edits, use exhash in the kernel":

  ```toml
  [[hooks]]
  name = "exhash-only-edits"
  type = "pre_tool"
  match = "re:edit|write_file"
  strict = true
  command = "printf '%s' '{\"decision\":\"deny\",\"reason\":\"use mcp_clikernel_* file_exhash/cell_exhash instead of native edit\"}'"
  ```

  Only enable this after the kernel workflow is verified working.
- Skip the telemetry/quality hooks (`claude-air`, `claude-slop`, slopometer): team-internal, and slopometer downloads a spaCy model on first use.
- `clikernel-hook` (per-subagent kernel isolation on a shared MCP connection) is not needed the same way: Vibe subagents share the session's MCP connections and hooks.

## 8. Surfaces, trust, and restart semantics

- One `~/.vibe/` serves VS Code extension, desktop, and CLI. Project-local `.vibe/` loads only in trusted folders (`/trusted-folders`; headless `vibe -p` is untrusted unless `--trust`).
- MCP servers, hooks, and agents load **at app startup**. After changing `config.toml`/`hooks.toml`, fully restart the app (reload the VS Code window); `/reload` is not enough for hooks/agents.
- From Vibe's bash, workspace tools (`ws-sync`, `pyskills-doc`, …) need the venv on PATH: `source <venv>/bin/activate` or absolute paths. The MCP server does not (absolute command + `env.PATH`).

## 9. Extra kernel docs (SETUP step 2)

```sh
mkdir -p ~/.config/clikernel/extra-docs
ln -sf <venv>/lib/python3.13/site-packages/aai_pyskills/coding_patterns.py \
       ~/.config/clikernel/extra-docs/coding_patterns.py
```

SETUP.md says `<workspace>/aai-pyskills/...`, but aai-pyskills is installed as a package, so the target is in the venv's site-packages (adjust the python version dir if needed). If you edit aai-pyskills yourself, `ws-add AnswerDotAI/aai-pyskills` gives an editable checkout at `<workspace>/aai-pyskills` and the original path works.

## 10. Verification checklist (SETUP step 7 equivalent)

After a full Vibe restart, in a fresh session in any folder:

1. `/mcp` shows `clikernel` available, 8 tools (`mcp_clikernel_*`)
2. `mcp_clikernel_create(kernel="py")` prints the bootstrap banner (unless `--quiet`); run the banner's `doc()`/`list_pyskills()` calls
3. `exec("setup_check = 1")` then `exec("setup_check + 1")` → `2` (state persists); `delete_kernel` afterwards
4. `list_pyskills()` shows `aai_pyskills.*` and `aai_coding.harness_docs` rows
5. The aai-coding skills (`persistent-python`, `pyskills`, `kernel-notebook-editing`) are discoverable via the `skill` tool

## 11. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `/mcp`: `clikernel: unavailable`; `mcp_transport_failed` in logs/headless stderr | server spawned without venv on PATH; `jupygate` not found at initialize | `env = { PATH = "<venv>/bin:..." }` on the `[[mcp_servers]]` entry |
| `` `skills` is not a Vibe setting `` | skill keys under `[skills]` table | move to top level, before any `[[...]]` |
| `` `mcp_servers[0].skill_paths` is not a Vibe setting `` | top-level key placed after an array-of-tables | reorder TOML: scalar keys first |
| aai-coding skills not listed | `skill_paths` ignored (above) or wrong checkout | point at `<workspace>/aai-coding/skills` |
| `better_swarm/SKILL.md: Failed to load` validation error | underscore in skill name fails Vibe pattern; Antigravity-only | cosmetic; ignore |
| server slow to appear | first spawn imports + gateway start | `startup_timeout_sec = 30` |
| hooks/agents/MCP not picked up after editing config | they load at app startup only | full restart / window reload, not `/reload` |
| `vibe -p` in a project ignores project `.vibe/` | headless runs are untrusted | `--trust` flag |

## 12. Day-to-day

- `source <venv>/bin/activate && cd <workspace> && ws-status && ws-sync` to update; afterwards restart Vibe sessions and kernels so they load changed code/skills.
- Keep personal instructions in `~/.vibe/AGENTS.md` and personal settings in `~/.vibe/config.toml`; project-specific bits in a trusted project's `.vibe/`.
- The workspace root `pyproject.toml` / `uv.lock` are gitignored local state; `uv add <pkg>` from the workspace root records personal packages and survives `ws-sync`.
