---
name: bootstrap-project
description: Scaffolds a new project's Docker Compose + VS Code Dev Container development environment (not the app code itself) so it runs identically on Windows, macOS, and Linux with zero local language installs. If this is invoked implicitly, confirm with the user before using it since a "new project" request doesn't by itself mean they want this Docker setup. Consider it whenever the user says "bootstrap" or "new project", asks to set up a dev container / docker compose dev environment for a fresh project, or wants a cross-platform Docker-based development environment even if they don't name Docker or dev containers explicitly. If the user confirms they want it, it is a prerequisite, not a follow-up step; invoke it before scaffolding, generating, or writing any app code — the framework CLI (create-next-app, django-admin, etc.) must run from inside the environment this skill creates, not before it exists. When planning a new project, ask this question as part of the planning process and if accepted, this skill's invocation is the next step in the plan ahead of any code-generation step.
---

# Bootstrap Project

Scaffolds the Docker Compose + Dev Container development environment for a new project. This is deliberately **environment-only** — it never generates app code (no `create-next-app`, no `django-admin startproject`). The user scaffolds their actual app from a shell inside the running container, which guarantees the framework CLI runs against the exact same toolchain versions the app will run on later.

> **This skill is optional, but if chosen it runs first.** Ask the user up front whether they want this Docker/dev-container environment at all. If they decline, only add the coding principles (workflow step 6), skip the rest of this skill, and let app scaffolding proceed on the host as normal. If they accept, it must run before any app code is scaffolded — because the app's own scaffolding command has to execute *inside* the container this skill creates, there's no valid order where app code comes first once this path is chosen. If this skill is chosen during project planning, it's invocation is the first step, before any step that creates, generates, or scaffolds app code.

## Why this pattern exists

Docker Compose already gives you a reproducible environment. Layering a Dev Container on top just gets you IDE integration for free — extensions, settings, and a terminal that all run inside the same container VS Code drives. The trap to avoid is having two sources of truth (a `postCreateCommand` in `devcontainer.json` that duplicates or drifts from `docker-compose.yml`'s own setup logic). Every preset here keeps `docker-compose.yml` as the single source of truth: all first-run setup lives in its `command:`, and `devcontainer.json` does nothing but point at the compose service. That means `docker compose up` and "Reopen in Container" always behave identically, and anyone without VS Code (CI, a different editor) gets the exact same environment.

The other recurring problem this solves is host-filesystem performance and pollution. Every language ecosystem has a directory where the package manager dumps downloaded or compiled artifacts (`node_modules`, `.venv`, NuGet's cache, `vendor`, ...). If that directory sits on the bind-mounted host filesystem, Windows/WSL2 users get crippling I/O latency, and compiled native binaries built inside Linux containers can behave oddly if inspected from the host. The fix, used consistently across every preset, is a **named Docker volume** mounted at exactly that path — the packages live inside Docker, never touch the host disk, and survive container rebuilds.

## Coding principles

`assets/CLAUDE.md` holds the user's default coding principles for every project, whatever the stack: feature-based folders, names that say what things do, idiomatic code, abstractions for testability, and reuse over duplication. This skill is only loaded while bootstrapping, so the principles are written into the project's own `CLAUDE.md`, where later sessions will see them. They apply even if the user declines the Docker setup. Follow them in any app code written in this session too.

## Workflow

1. **Confirm the user wants this.** This skill is optional — being asked to start a "new project" doesn't by itself mean the user wants a Docker/dev-container environment. Before doing anything else, ask (e.g. via a yes/no question) whether they want this Docker Compose + Dev Container setup, or want to skip straight to scaffolding the app directly on the host. If they decline, do step 6 (coding principles) and then stop, skipping every other step of this skill — but if any later step in the overall plan would generate app code, that step must still wait until this question has been answered, since this skill (if accepted) has to run before app code exists.

2. **Determine the project name.** Use the current directory's name as the default, sanitized to something valid for Docker resource names: lowercase, non-alphanumeric characters replaced with `-`, no leading/trailing `-`. Confirm this with the user if the directory name is generic (e.g. `src`, `project`, `test`) or looks accidental.

3. **Check for collisions.** If `docker-compose.yml` or `.devcontainer/` already exist in the current directory, stop and ask the user before overwriting — this may be someone else's in-progress setup.

4. **Ask which language/stack**, if not already stated: React (Next.js), Python, .NET, or PHP — or something else entirely.

5. **Copy the matching preset.**
   - React/Next.js → `assets/nextjs/`
   - Python → `assets/python/`
   - .NET → `assets/dotnet/`
   - PHP → `assets/php/`

   Copy the entire directory tree (including the hidden `.devcontainer/` and `.env.example`/`.gitignore`) into the project root, then replace every `{{PROJECT_NAME}}` placeholder across all copied files with the sanitized project name from step 2.

   If the requested language isn't one of the four, read `references/pattern.md` and build an equivalent set of files by hand, following that pattern exactly (base image, non-root user, named volume for the language's package/tooling directory, the three-step startup command). Use the closest existing preset as a structural template rather than starting from a blank page.

6. **Add the coding principles.** Copy `assets/CLAUDE.md` to `CLAUDE.md` in the project root. If a `CLAUDE.md` already exists, append the section instead of overwriting the file, and skip this step if it already has a "Coding principles" section. If a framework CLI later replaces `CLAUDE.md`, add the section back.

7. **Rename `.env.example` is not needed** — leave it as `.env.example` (don't create a `.env`); the user copies it themselves, and it shouldn't be committed.

8. **Summarize what was created** and give the next steps: how to open in a VS Code Dev Container or run `docker compose up`, and a reminder that this is environment-only — the first `docker compose up` will print instructions for scaffolding the actual app from a shell inside the container (each preset's README spells out the exact command for that language).

9. **Don't run `docker compose up` or `docker compose build` yourself without asking first** — building the base image downloads a multi-hundred-MB image and can take a while; let the user kick that off when they're ready.

10. **Save a project memory** noting that this repo's environment is Docker-only: all commands (install, test, build, run, migrate, package-manager invocations, etc.) must be run inside the container (`docker compose exec ...` or a Dev Container terminal), not with host-native equivalents (no local `npm`/`python`/`dotnet`/`php`/etc.), since the whole point of this setup is that nothing depends on what's installed on the host. See the memory system instructions for the file format.

## Presets reference

| Stack | Base image | User | Named volume | Zero-config default command? |
|---|---|---|---|---|
| React/Next.js | `mcr.microsoft.com/devcontainers/typescript-node:22` | `node` | `node_modules` | No — idles with instructions until `package.json` exists |
| Python | `mcr.microsoft.com/devcontainers/python:3.12` | `vscode` | `.venv` | Yes — `python -m http.server` |
| .NET | `mcr.microsoft.com/devcontainers/dotnet:8.0` | `vscode` | `~/.nuget/packages` | No — idles with instructions until a `.csproj`/`.sln` exists |
| PHP | `mcr.microsoft.com/devcontainers/php:8.3` | `vscode` | `vendor` | Yes — `php -S 0.0.0.0:8000 -t .` |

See `references/pattern.md` for the reasoning behind each of these choices and how to extend the pattern to a fifth language.
