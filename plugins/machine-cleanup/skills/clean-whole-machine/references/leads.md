# Machine Cleanup Leads (macOS & Linux)

Use these as investigative trails during discovery, not a closed boundary. Follow whatever else shows up large on the target machine.

## 1. Coding Agents & AI Workflows
- **Agent git worktrees:** `.claude/worktrees/`, temporary review/fix worktrees, and detached-HEAD worktrees in *every* repo (not just the main one). Each silently duplicates multi-GB `target/`, `node_modules/`, `.build/`, and `.tools/`. Check `git worktree list`, merge/dirty status, and recent file mtimes.
- **Agent temp scratchpads:** `/tmp`, `/private/tmp`, `$TMPDIR`, and per-user temp dirs (e.g. `/tmp/claude-*`). Agents write full debug app builds, Python venvs, engines, test fixtures, screenshots, and `pids.txt` here; a single active run can dump 10-30 GB.
- **Session transcripts, attachments & SQLite state (check ALL profiles):**
  - Claude Code (`~/.claude*`): `projects/*.jsonl`, `file-history/`, `shell-snapshots/`, `paste-cache/`. Single transcripts often exceed 200-400 MB.
  - Copilot CLI (`~/.copilot`): `session-state/` (`events.jsonl` up to 800 MB+, `files/`, `images/`), `session-store.db`, `restart/`, `logs/`, and OS cache dir (`Caches/copilot`, `github-copilot-sdk`).
  - Codex (`~/.codex*`): `sessions/`, `archived_sessions/`, `thread_history*.sqlite`, `logs*.sqlite`, `computer-use/`, `dictation-history/`, `generated_images/`, `cache/`.
  - Antigravity / Gemini (`~/.gemini/antigravity-cli/brain/`): old conversation recordings, screenshots, media artifacts, and logs.
  - Other agents (Cursor, Windsurf, Zed, Aider, Cline, Roo, OpenCode, Hermes): global storage SQLite state, shadow-git checkpoints, browser recordings, tool caches.
- **Stacked old CLI/runtime binaries:** Claude `versions/`, Copilot `pkg/`, Codex `packages/` & `codex-runtimes/`. Check running binaries before deleting older versions.
- **Desktop AI apps & embedded sandbox VMs:**
  - Separate **regenerable Electron caches** (`Cache`, `Code Cache`, `GPUCache`, `GraphiteDawnCache`, `Partitions/*/Cache`, `Service Worker/CacheStorage`) from **user logins/profiles** (Local Storage, Cookies, IndexedDB, settings).
  - Watch for **embedded Linux VM bundles** (e.g., Claude Desktop `vm_bundles/claudevm.bundle` with 10 GB `rootfs.img` + 1.5 GB `.zst` archive, frequently **duplicated** across multiple desktop profiles!).
  - Check profile-switcher backup directories (e.g., `CC Switch Backups`, upgrade snapshots).
- **Agent verification artifacts:** Playwright traces (`trace.zip`), browser recordings (`.webm`/`.mp4`), screenshot capture caches (`~/.peekaboo`, `~/.agent-browser`, repo `test-results/`, `playwright-report/`).
- **Long-lived agent processes & orphans:** Multi-day CLI sessions holding multi-GB RAM, orphaned MCP servers, language servers (`tsserver`, `pyright-langserver`, `sourcekit-lsp`, `rust-analyzer`, `clangd`), headless browsers, and forgotten local dev servers listening on localhost ports.

## 2. Repos, Build Artifacts & Compiler Daemons
- **Gitignored / regenerable outputs in inactive repos** (check last commit date and `git check-ignore`):
  - **Rust:** `target/` (`cargo clean`).
  - **JS/TS:** `node_modules/`, `.next/`, `.nuxt/`, `dist/`, `build/`, `.turbo/`, `.parcel-cache/`, `.vite/`.
  - **Python:** `.venv/`, `venv/`, `__pycache__/`, `.ruff_cache/`, `.pytest_cache/`, `.mypy_cache/`.
  - **Mobile / Apple / Android:** `.build/`, `DerivedData/`, `Pods/`, `android/app/build/`, `ios/build*`, `.gradle/`, `.expo/`.
  - **.NET / JVM / C++ / Infra:** `bin/`, `obj/`, `out/`, CMake build dirs, `.terraform/` provider plugins (100-400 MB each).
  - **Repo-local toolchains & caches:** `.tools/`, `.toolchain/`, `.deps/`, `managed_components/`, `.cache/`.
- **Git bloat & non-code payloads inside repos:**
  - Oversized `.git/` dirs (check `git count-objects -vH` for loose objects/unreachable packs) and **Git LFS caches** (`.git/lfs/objects`, `git lfs prune`).
  - Duplicate repo folders (`repo-old`, `repo-backup`, `*-seo-pass`, non-git copies).
  - Unexpected non-code payloads (local Whisper/NLLB/LLM weights, datasets, rendered videos/audio). Better offloaded to archive/NAS than deleted.
- **Build daemons parked in RAM/swap:**
  - **Gradle + Kotlin daemons:** Kotlin often inherits Gradle's `-Xmx` and defaults to `--daemon-autoshutdownIdleSeconds=7200` (2h), while Gradle defaults to 3h, leaving 4-6 GB parked in RAM/swap long after a build ends. Watch for custom `GRADLE_USER_HOME` inside repos.
  - **IDE/compiler daemons:** `SourceKitService`, `VBCSCompiler` (.NET), `rust-analyzer`, TypeScript servers.

## 3. Package Managers, Toolchains & Dev Caches
- **JS/TS:** Bun (`~/.bun/install/cache`, OS cache dir, old `bun-*.backup` binaries; preserve `bin/bun`), pnpm store & cache (`pnpm store prune`), npm (`~/.npm/_cacache`, `_npx`), Yarn, Node compile cache (`node-compile-cache`).
- **Python:** `uv` (`~/.cache/uv`, watch for active `.lock` from a running LSP/MCP!), `pip`, `poetry`, Conda/Mamba/Micromamba (`conda clean --all`), `pyenv` unused Python versions, `pre-commit`, `vpython`, `pyright`.
- **Rust:** Old unused `rustup` toolchains (`rustup toolchain list`), `~/.rustup/{downloads,tmp}`, Cargo `registry/cache` & `registry/src` & `git/checkouts` (never wipe `registry/src` during active `rustc`; keep `~/.cargo/bin`).
- **JVM / .NET / Go / Swift / Zig / C++ / Embedded / Build Caches:**
  - Gradle (`~/.gradle/{caches,daemon,wrapper/dists}`), Maven (`~/.m2`), NuGet (`dotnet nuget locals all --clear`), Go (`go-build`, `GOMODCACHE`), SwiftPM, Zig, Clang/Metal/shader caches, Espressif/IDF, `sccache`, `ccache`, Bazel (`~/.cache/bazel`), Turborepo/Nx caches, Terraform plugin cache, Nix store (`nix-collect-garbage -d`), `mise`/`asdf` unused runtimes.
- **Browser automation & OS package managers:** Playwright/Puppeteer browser binaries; Homebrew (`brew cleanup -s`, `brew autoremove --dry-run`), `apt`/`dnf`/`pacman` package caches, Flatpak unused runtimes (`flatpak uninstall --unused`), Snap disabled old revisions (`snap list --all`).

## 4. Containers, VMs, Emulators & Mobile SDKs
- **Docker / Podman / OrbStack / Colima / Lima:**
  - Stopped containers, dangling AND digest-pinned `<none>` images, unused build cache, anonymous vs. named volumes (keep active containers & named build-cache volumes unless asked).
  - Runaway container JSON logs (`/var/lib/docker/containers/*/*-json.log` on Linux).
  - Sparse VM disk files (`Docker.raw`, qcow2): verify if host space shrinks after pruning or needs VM compaction/reset.
- **Android & iOS:**
  - Running or stale Android AVDs (`~/.android/avd/*.avd`), Android SDK/NDK/old system images.
  - Mobile simulators (`xcrun simctl list`): delete unused devices, `simctl erase` the single kept device to reclaim gigabytes of stale app data, check unused simulator runtime disk images.
  - Offline SDK / developer documentation (e.g., Apple Developer Documentation MobileAsset, often SIP-protected, removed via IDE Components UI).

## 5. Local AI Models, Browsers, IDEs & OS Bloat
- **Local AI models & ML caches:** LM Studio, Ollama, llama.cpp, vLLM, HuggingFace, PyTorch, Whisper/audio/search tools (`FluidAudio`, `qmd`, `context-search`). Report last-used timestamps and offer to archive weights to NAS/external storage even if uninstalling the runner app.
- **Browsers & Electron apps (Chrome, Brave, Firefox, Discord, Slack, etc.):**
  - Check for **hidden browser on-device AI models** (e.g., Chrome's `OptGuideOnDeviceModel`, often 4 GB+ inside the browser profile!).
  - Check `Chrome-headless`, `Chrome for Testing`, old browser updaters (`GoogleUpdater`), and regenerable caches (`Cache`, `Code Cache`, `GPUCache`, `Service Worker/CacheStorage`, `File System`). Preserve bookmarks, passwords, cookies, history, and extensions.
- **IDEs (Xcode, VS Code, JetBrains, etc.):**
  - `DerivedData` / module caches (spare active/shared caches if a build is running).
  - VS Code: `WebStorage`, `workspaceStorage`, `History`, `CachedData`, `CachedExtensionVSIXs`, `logs`, `Crashpad`, and **duplicate older extension versions** in `~/.vscode/extensions/`.
- **Local dev databases:** Orphaned Postgres/MySQL/Mongo/Redis/ClickHouse/Qdrant/Chroma data dirs and uncheckpointed SQLite `-wal` files.
- **OS, Logs, Crash Dumps & Personal Leftovers:**
  - **Trash / Recycle Bin** (verify permissions so it isn't silently reported as `0 B`).
  - **Downloads:** Old `.iso`, `.dmg`, `.AppImage`, `.deb`, `.rpm`, `.pkg`, archives, and installers.
  - **Crash dumps & logs:** Core dumps (`/var/lib/systemd/coredump`, `/cores`, `DiagnosticReports`, Crashpad), Linux `systemd` journal (`/var/log/journal`, `journalctl --disk-usage`), `/var/log`, macOS `/private/var/db/{diagnostics,uuidtext}` (explain OS-managed vs. trimmable).
  - **OS temp & app clone trees:** Per-user OS temp/cache folders (e.g., macOS `/private/var/folders/.../X/*.code_sign_clone`: Chromium/Electron dev rebuilds can leak dozens of GB of real unshared blocks until deleted or rebooted).
  - **Personal / Dormant heavy items (always confirm before touching):** Steam games + manifests, mobile device backups (`MobileSync/Backup`), messaging attachments, screen recordings, large archives, unused desktop apps.
  - **Post-uninstall hygiene:** Check `.zshrc`/`.bashrc`/`.profile` for dead `PATH` entries, and user/system launch agents, `systemd --user` units, or `crontab` for orphaned updaters/watchers.
