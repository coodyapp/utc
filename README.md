# Hybrid OS

A local-first, federated **Personal AI Control Plane** written in Rust. It coordinates projects, workspaces, agents
and integrations on your own machine: a daemon (`hybridd`), a command line (`hy`) and a terminal UI (`hyt`).

**Website:** <https://hyos.coody.app>

> [!WARNING]
> **Experimental Software — Use at Your Own Risk**
>
> This software is in a very early stage of development. Features may be incomplete, unstable, or subject to
> breaking changes. Install only if you understand the risks and want to experiment.

## Status

**The source code is coming soon.** Hybrid OS will be open source under the MIT license; until the code is
published here, this repository holds this README and prebuilt binaries in
[Releases](https://github.com/coodyapp/hybrid-os/releases).

| Platform | Status |
|---|---|
| macOS (Apple Silicon) | Prebuilt binaries via Homebrew |
| macOS (Intel) | Planned |
| Linux | Planned (not validated yet) |
| Windows | Planned (not supported yet) |

## Install with Homebrew (macOS, Apple Silicon)

```bash
brew install coodyapp/tap/hybrid-os
```

That installs the three binaries: the daemon `hybridd`, the command line `hy` and the terminal UI `hyt`. Then:

```bash
hy doctor          # check your environment
hy daemon start    # start the daemon
hyt                # open the terminal UI
```

To stop the daemon, run `hy daemon stop` (or press `X` on the TUI Dashboard).

Update with `brew upgrade hybrid-os`; remove with `brew uninstall hybrid-os`.

## Build from source (once the code is published)

1. Install the prerequisites: [Rust](https://www.rust-lang.org/tools/install) 1.85 or newer and Git.
2. Get the code and build the three binaries:

   ```bash
   git clone https://github.com/coodyapp/hybrid-os.git
   cd hybrid-os
   cargo build --release
   ```

3. Put `target/release/hy`, `target/release/hybridd` and `target/release/hyt` on your `PATH` (keep them in the same
   folder, so `hy` and `hyt` can find `hybridd`).

## License

MIT (the license file ships in each release archive and with the source code).

---

Powered by [Coody](https://coody.app/?utm_source=hyos&utm_medium=powered_by)
