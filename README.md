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

**The source code is coming soon.** Hybrid OS will be open source under the MIT license; this repository holds only
this README until the code is published here.

| Platform | Status |
|---|---|
| macOS | Developed and tested here |
| Linux | Planned (not validated yet) |
| Windows | Planned (not supported yet) |

## Install (step by step)

These steps apply once the source code is published in this repository.

1. Install the prerequisites: [Rust](https://www.rust-lang.org/tools/install) 1.85 or newer and Git.
2. Get the code:

   ```bash
   git clone https://github.com/coodyapp/hybrid-os.git
   cd hybrid-os
   ```

3. Build the three binaries:

   ```bash
   cargo build --release
   ```

4. Put `target/release/hy`, `target/release/hybridd` and `target/release/hyt` on your `PATH` (keep them in the same
   folder, so `hy` and `hyt` can find `hybridd`).
5. Check your environment and start the daemon:

   ```bash
   hy doctor
   hy daemon start
   ```

6. Open the terminal UI:

   ```bash
   hyt
   ```

To stop the daemon, run `hy daemon stop` (or press `X` on the TUI Dashboard).

## License

MIT (the license file ships with the source code).

---

Powered by [Coody](https://coody.app/?utm_source=hyos&utm_medium=powered_by)
