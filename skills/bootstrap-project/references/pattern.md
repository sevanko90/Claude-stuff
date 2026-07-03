# Adapting the pattern to a language without a preset

The four bundled presets (`assets/nextjs`, `assets/python`, `assets/dotnet`, `assets/php`) are all instances of one underlying pattern. If the user asks for a language that isn't one of the four (Go, Ruby, Rust, Java, etc.), don't refuse — build a fifth instance of the same pattern by answering these questions, then copy the structural skeleton of the closest existing preset (see "Which preset to crib from" below) and adjust.

## 1. Base image

Prefer an official Microsoft `mcr.microsoft.com/devcontainers/<language>` image where one exists — they come with a sane non-root user already configured and are well-maintained. Check what that user is called; it's usually `vscode`, except the Node-based image which uses `node`. If no Microsoft image exists for the language, use the language's official Docker image and add a non-root user in the Dockerfile.

## 2. The non-root user

Never run the container as root. Whatever user the base image sets up, use it for both `user:` in the compose file and `remoteUser` in devcontainer.json. This is why `sudo chown` works in the startup command — the base images grant the default user passwordless sudo.

## 3. Find "the node_modules" for this language

Every language ecosystem has some directory where downloaded packages or build tooling accumulate after a fresh install. That directory is the one that must NOT live on the bind-mounted host filesystem — it goes in a named volume instead. Examples already covered:

| Language | Directory | Why it matters |
|---|---|---|
| Node | `node_modules` | native binaries, huge file count kills Windows/WSL2 bind-mount perf |
| Python | `.venv` | compiled wheels |
| .NET | `~/.nuget/packages` | restored package cache (note: this one is outside the project dir, under the user's home) |
| PHP | `vendor` | compiled extensions |

For a new language, ask: where does the package manager put downloaded/compiled artifacts? (Go: `$GOPATH/pkg/mod` or a local module cache; Rust: `target/` and `~/.cargo/registry`; Ruby: `vendor/bundle` or gem home; Java/Maven: `~/.m2/repository`.) That path becomes the named volume mount target, exactly like `node_modules` is mounted at `/workspace/node_modules` in the reference template.

## 4. The startup command: three responsibilities, in order

The `command:` block in docker-compose.yml is the single source of truth for the whole environment — the devcontainer.json never adds its own `postCreateCommand`, it just points at the compose service. Every preset's command does the same three things in the same order:

1. **Fix the named volume's ownership on first run.** New Docker volumes are created owned by `root`. Check a sentinel file inside the volume (`.volume_initialized`); if absent, `chown -R <user>:<user> <volume-path>` and touch the sentinel. This runs once, ever, per volume.
2. **Install dependencies if a manifest exists.** Check for the language's manifest file (`package.json`, `requirements.txt`/`pyproject.toml`, `*.csproj`/`*.sln`, `composer.json`, `go.mod`, `Cargo.toml`, ...). If present, run the install/restore command and fail loudly (`exit 1`) if it errors.
3. **Exec into the dev command.** Use `exec` (not just running the command) so the dev server becomes PID 1 and receives signals correctly. Make it overridable via a `DEV_COMMAND` environment variable read from `.env`, so the user can swap in their framework's actual run command without editing docker-compose.yml.

## 5. Decide: idle-with-instructions, or zero-config default?

Since this skill only scaffolds the environment (never app code), the manifest won't exist yet on the very first run. Two ways to handle that gap in step 3 above:

- **If the language has a zero-dependency command that always works** (Python's `python -m http.server`, PHP's `php -S ... -t .`), use that as the `DEV_COMMAND` default. The container comes up successfully even before any app code exists, which lets the user verify the environment works before writing a line of code.
- **If it doesn't** (Node's `npm run dev` needs a `package.json` with a `dev` script; .NET's `dotnet watch run` needs a project file), detect the missing manifest explicitly, print instructions for scaffolding the app from a shell inside the container, and `exec sleep infinity` so the container stays up without crash-looping.

Don't invent a "smart" auto-detection across multiple frameworks (e.g. trying to guess Flask vs. Django vs. FastAPI) — that's exactly the kind of fragile generalization this pattern avoids. Pick the simplest default that's honest about what it does, and let `DEV_COMMAND` in `.env` be the escape hatch.

## 6. Which preset to crib from

- Language has a zero-config fallback command → structure like `assets/php` or `assets/python`.
- Language has no zero-config fallback → structure like `assets/nextjs` or `assets/dotnet`.
- Package cache lives outside the project directory (like NuGet) → structure like `assets/dotnet` for the volume path.

## 7. Naming conventions

Substitute the sanitized project name (see SKILL.md) everywhere `{{PROJECT_NAME}}` appears in the presets: image name, container name, named volume name, and the `name` field in devcontainer.json.
