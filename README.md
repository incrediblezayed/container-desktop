<div align="center">

<img src="ContainerDesktop/Assets.xcassets/AppIcon.appiconset/icon_128x128@2x.png" width="128" height="128" alt="Container Desktop icon">

# Container Desktop

**A native macOS desktop for Apple's open-source container runtime.**

Run, inspect and manage Linux containers on Apple silicon, with each container in its own lightweight VM.
SwiftUI, no Electron, and no always-on Linux VM.

[![CI](https://github.com/incrediblezayed/container-desktop/actions/workflows/ci.yml/badge.svg)](https://github.com/incrediblezayed/container-desktop/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-macOS%20·%20Apple%20silicon-lightgrey)
![Swift](https://img.shields.io/badge/Swift-6-orange)

</div>

---

## Why

Apple's [`container`](https://github.com/apple/container) runs every Linux container in its own micro-VM using macOS's Virtualization framework. You get sub-second starts, VM-level isolation, a dedicated IP for each container, and **nothing running when nothing is running**. It ships only as a command-line tool, though.

Container Desktop adds the missing desktop experience. The plan is for it to become for Apple's runtime what Docker Desktop is for Docker, including the Docker-compatible socket that `docker`, `docker compose`, VS Code Dev Containers and Testcontainers expect.

## Features

| | |
|---|---|
| **Containers** | Start, stop, restart, kill and delete. Live CPU and memory in every row. Open a shell in Terminal, or a published port in the browser. |
| **Compose projects** | Containers from `docker compose` are grouped by project, with totals for CPU, memory and ports. Start a whole project in `depends_on` order, waiting for health checks and one-shot jobs, or stop and restart it in one click. Deleting a project keeps its volumes unless you choose to remove them too, like `docker compose rm` versus `down -v`. Socktainer's DNS and BuildKit helpers are hidden unless you ask for them. |
| **Details** | Ports, mounts, environment, labels and IP. Live CPU and memory charts, and raw `inspect`. |
| **Logs** | ANSI colours, highlighted errors and warnings with counts, level and text filters, and merged logs for a whole project with a coloured prefix per service, like `docker compose logs`. Following pauses when you scroll up. The VM boot log is one click away. Copy or save to a file. |
| **Run** | Image, name, command, ports, volumes (with a folder picker), environment, CPU and memory limits, network, `--rm` and Rosetta, all validated before anything runs. |
| **Images** | Pull with live progress, run from an image, delete and prune. Runtime-internal images are hidden by default. |
| **Volumes and networks** | Create and delete, and see which containers use each one. |
| **AI agents** | A built-in MCP server lets Claude Code and other agents list projects, read logs filtered to errors, diagnose a broken stack, and start, stop, restart or exec, with the same dependency ordering as the buttons. One click adds it to Claude Code; a switch makes it read-only. |
| **System** | Start and stop the runtime, versions and usage. Checks for new `container` and Socktainer releases, and updates the runtime in place with Apple's update script, keeping images, volumes and containers. A first-run guide appears when the CLI is missing. |
| **Menu bar** | Running containers with one-click start and stop. |

## Getting started

### Requirements

- A Mac with Apple silicon
- macOS 26 or later (required by the runtime)
- Apple's `container` CLI. Install the signed package from its [releases page](https://github.com/apple/container/releases), then run `container system start`.

### Download

Get `Container-Desktop-<version>.zip` from the [latest release](https://github.com/incrediblezayed/container-desktop/releases/latest), unzip it and move **Container Desktop.app** to `/Applications`.

Releases are signed with a Developer ID and notarized by Apple, so the app opens normally.

Each release lists the zip's SHA-256 so you can check the download with `shasum -a 256`.

### Build and run

```sh
git clone https://github.com/incrediblezayed/container-desktop.git
cd container-desktop
open ContainerDesktop.xcodeproj   # then ⌘R
```

Run the tests:

```sh
swift test --package-path Packages/ContainerKit
```

### Working without the runtime

`Scripts/fake-container` stands in for the CLI and replays the JSON test fixtures, so you can work on the UI on any Mac. Enable the `CONTAINER_DESKTOP_CLI` environment variable in the scheme (*Product → Scheme → Edit Scheme → Run → Environment*), or run:

```sh
open -n --env CONTAINER_DESKTOP_CLI="$PWD/Scripts/fake-container" "path/to/Container Desktop.app"
```

### Troubleshooting

- **A published port (`-p 8080:80`) hangs or resets, but the container's own IP works.** macOS is blocking the runtime's port forwarder. Turn on `container-runtime-linux` under *System Settings → Privacy & Security → Local Network*, then restart the container. See [apple/container#2029](https://github.com/apple/container/issues/2029).
- **`container system start` sits silently for minutes the first time.** It's downloading the Linux kernel (about 680 MB) without showing progress. Let it finish. If it was interrupted, run `container system kernel set --recommended`.

## AI agents (MCP)

The app's own binary is an [MCP](https://modelcontextprotocol.io) server when launched with `--mcp`, so there's nothing extra to install. Open **AI Agents** in the sidebar and click **Add to Claude Code**, or run:

```sh
claude mcp add --scope user container-desktop -- '/Applications/Container Desktop.app/Contents/MacOS/Container Desktop' --mcp
```

Other clients (Claude Desktop, Cursor, VS Code) take the same command and `--mcp` argument in their `mcpServers` settings; the AI Agents page has a copyable snippet. Add `--read-only` to offer only the tools that look.

| Tool | What it does |
|---|---|
| `container_status` | Runtime and Socktainer state, versions, container counts |
| `list_containers` | Compose projects with services, standalone containers, state, ports, dependencies |
| `get_logs` | Recent lines for a container or a whole project, filtered by level or text, colours removed |
| `diagnose` | Checks the runtime, Socktainer, stale DNS, stopped services, health checks and recent errors, and suggests fixes |
| `inspect_container` | Full configuration as JSON |
| `start`, `stop`, `restart` | A container, or a project in `depends_on` order with health checks |
| `exec` | Runs a command in a running container, returning exit code and output |

## Docker compatibility with Socktainer

[Socktainer](https://github.com/socktainer/socktainer) serves a Docker Engine API (v1.51) socket on top of Apple's runtime. With it, `docker run`, `docker compose`, interactive `exec`, `cp`, builds and events work against Apple containers.

Container Desktop will **manage Socktainer for you**, much as Docker Desktop manages `dockerd`, rather than building a competing daemon:

- [ ] Detect or install Socktainer (via Homebrew) and run it as a background service
- [ ] One-click `docker context` setup, plus `DOCKER_HOST` instructions
- [ ] Health and status of the socket in the app and the menu bar
- [ ] A version check, because Socktainer pins an exact `container` release
- [x] Group containers by Compose project using `com.docker.compose.*` labels

### Running a Compose stack: what differs from Docker

These come from running real stacks on Apple's runtime 1.7.1 with Socktainer 1.6.1:

- **Run Socktainer with `--volume-sync=fsync`.** The default, `nosync`, can lose writes, and corrupt a database volume, when a container VM is killed ([socktainer#550](https://github.com/socktainer/socktainer/issues/550)). Back up before repairing a volume: Socktainer 1.6.1 reformats a Postgres volume that contains `/lost+found` ([socktainer#551](https://github.com/socktainer/socktainer/pull/551)).
- **Every service is its own VM, with 1 GiB by default.** Set `mem_limit` per service. BuildKit runs in its own 1 GiB VM too, which is too small for large Node builds. Create a bigger builder with `docker buildx create --name big --driver docker-container --driver-opt memory=4g --bootstrap` and build with `BUILDX_BUILDER=big`.
- **Bind mounts keep host ownership and modes.** A host file with mode `0600` is unreadable to a container user other than its owner (Docker Desktop's file sharing hides this). Use a `0644` copy, or run the service as your uid.
- **A container gets a new IP every time it starts.** Anything that derives its identity from the IP (Erlang node names, for example) needs its state on a `tmpfs`. Compose `tmpfs:` works on Socktainer's main branch; release 1.6.1 drops it silently.
- **Stop crash-looping services quickly, and keep few networks.** Two NAT networks can end up sharing a kernel bridge, and then one network's teardown breaks the other ([apple/container#2051](https://github.com/apple/container/issues/2051), fixed in macOS 27.3). Once that happens, orphaned `vmenet` interfaces pile up (`ifconfig | grep -c ^vmenet`). Past about a hundred the network stops working, and only a reboot clears it.
- **A missing image fails as `401 Unauthorized ... no credentials found`**, not as Docker's "repository does not exist". Check that the image still exists before suspecting credentials.
- `host.docker.internal` (with `extra_hosts: host-gateway`) reaches services on the Mac, as with Docker.

When something should be fixed in Socktainer itself, we fix it upstream, following [its contribution guidelines](https://github.com/socktainer/socktainer#contributing-).

## Architecture

```
ContainerDesktop/            SwiftUI app
  App/AppModel.swift         Observable state, polling, actions
  App/Main.swift             entry point; `--mcp` runs the MCP server instead of the UI
  Views/                     Containers, Images, Volumes, Networks, System, AI Agents, Menu bar
Packages/ContainerKit/       Runtime access, no UI, unit tested
  CLIRunner                  async Process wrapper: timeouts, cancellation, line streaming
  ContainerEngine            the protocol the UI talks to
  CLIContainerEngine         implementation over `container … --format json`
  Models                     version-tolerant decoders for the CLI's JSON
  RunSpec                    form → validated `container run` arguments
  ProjectController          Compose-aware start/stop/delete, shared by the UI and MCP
  MCP/                       stdio JSON-RPC server and the container tools
Scripts/fake-container       fixture-backed CLI for UI development
```

### Design decisions

**The CLI, not Apple's Swift client library.** People install and upgrade the runtime independently of this app. Linking `ContainerAPIClient` would build one XPC protocol version into the binary, so any runtime upgrade could break the app. The CLI's JSON output is the most stable contract Apple ships. ContainerKit decodes only the fields it needs, tolerates type changes, and skips entries it can't read instead of failing the whole list. `ContainerEngine` leaves room for a native backend later.

**Not sandboxed.** The app launches the `container` binary, which talks to launchd services, and the App Sandbox doesn't allow that. Releases will be Developer ID signed, built with the hardened runtime, notarized, and distributed outside the Mac App Store.

**Light by default.** Polling slows from 3 to 15 seconds when the app is in the background. Stats are sampled only while containers are running, and logs are batched and capped so a noisy container can't freeze the UI.

### Apple's runtime compared with Docker Desktop

Apple's runtime wins on idle footprint, isolation, startup time and per-container IPs. Docker Desktop is still ahead on bind-mount-heavy workloads (big `node_modules` trees, live-reloaded source) and on stacks with many small containers, because all of its containers share one VM and kernel.

## Roadmap

- [x] Containers, images, volumes, networks, system, menu bar
- [ ] Socktainer integration (see above)
- [x] Compose projects view
- [x] MCP server for AI agents
- [ ] `container build` from a Dockerfile
- [ ] Registry sign-in
- [ ] Embedded terminal
- [x] Notarized releases
- [ ] Auto-updates for the app itself

## Contributing

Issues and pull requests are welcome.

- Use [Conventional Commits](https://www.conventionalcommits.org/), for example `feat(images): show pull progress`.
- Add or update tests in `Packages/ContainerKit/Tests` for any change to runtime access or parsing. If the CLI's JSON changed, add a fixture captured from the real CLI.
- Keep pull requests small and focused.

## License

[Apache License 2.0](LICENSE), the same as Apple's `container` and Socktainer.

Container Desktop is an independent project and isn't affiliated with or endorsed by Apple Inc. or Docker, Inc.
