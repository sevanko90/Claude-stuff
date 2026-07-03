# {{PROJECT_NAME}}

## Development Environment

The dev environment runs inside Docker, so you need no local PHP install. There are two ways to start it, and both use the same `docker-compose.yml`, so the environment is identical either way:

| Method                    | Best for                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------------- |
| **VS Code Dev Container** | Full IDE integration — extensions, settings, and the terminal all run inside the container  |
| **`docker compose up`**   | Any editor, or headless / CI use                                                             |

### Option 1 — VS Code Dev Container

1. Install the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.
2. Open this folder in VS Code.
3. Click **Reopen in Container** when prompted.

### Option 2 — `docker compose up`

```bash
docker compose up
```

## First run: this is environment-only

This scaffold sets up the container, not the app. With no `composer.json` yet, the container starts PHP's built-in server over the empty directory so you can confirm it's alive. Open a shell in it and scaffold your app:

```bash
docker compose exec app sh
composer init                              # plain PHP, or
composer create-project laravel/laravel .  # Laravel, etc.
```

Then set `DEV_COMMAND` in `.env` if your framework needs a different serve command (see `.env.example` for examples — e.g. Laravel's `artisan serve`) and restart with `docker compose up`.

## Port

The dev server listens on port **`${DEV_PORT:-8000}`**. Override it in a `.env` file at the project root (copy `.env.example` to start).

## How the Docker setup works

- **`docker-compose.yml` is the source of truth.** All setup (permissions, install, run) happens in its `command:`, so the devcontainer just points at it — there's no separate `postCreateCommand` to keep in sync.
- **`vendor/` is a named volume**, not part of the bind mount (`.:/workspace`). This keeps compiled/native extensions out of your host OS, avoids slow Windows/WSL2 bind-mount performance for `vendor/`, and persists installed packages across container rebuilds.
- **First-run permission fix**: new Docker volumes are owned by `root`. The startup command detects this via a sentinel file (`.volume_initialized`) and `chown`s it to the `vscode` user once.
- **`user: vscode`**: the base image (`mcr.microsoft.com/devcontainers/php:8.3`) is designed to run as this non-root user.
