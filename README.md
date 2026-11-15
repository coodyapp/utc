# Hybrid

A local-first control plane for your projects, experiments and coding agents, written in Rust and living in the
terminal: a daemon (`hybridd`), a command line (`hy`) and a terminal UI (`hyt`).

**Website:** <https://hybrid.coody.app> · **Manual:** <https://hybrid.coody.app/manual/>

> [!WARNING]
> **Experimental Software — Use at Your Own Risk**
>
> This software is in a very early stage of development. Features may be incomplete, unstable, or subject to
> breaking changes. Install only if you understand the risks and want to experiment.

Until 0.41.0 the project was called **Hybrid OS** (this repository was `coodyapp/hybrid-os`; the old address
redirects here).

## Status

**The source code is coming soon.** Hybrid will be open source under the MIT license; until the code is published
here, this repository holds this README and prebuilt binaries in
[Releases](https://github.com/coodyapp/hybrid/releases).

| Platform | Status |
|---|---|
| [Omarchy](https://omarchy.org) (Linux x86_64 and arm64) | Prebuilt binaries, the only supported platform for now |
| Other Linux distributions | Roadmap (the installer stops unless you opt in at your own risk) |
| macOS | Roadmap (the Homebrew tap is frozen at 0.41.0) |
| Windows | Roadmap |
| Desktop app | Roadmap |

## Install (Omarchy)

```bash
curl -fsSL https://hybrid.coody.app/install.sh | sh
```

The script downloads the release for your machine, checks it against its `.sha256` file and puts `hybridd`, `hy`
and `hyt` in `~/.local/bin`. No sudo, no shell profile edits, nothing is started. Read it first if you like: it is
short and it is the whole installer. Then:

```bash
hy doctor          # check your environment
hy daemon start    # start the daemon
hyt                # open the terminal UI
```

To stop the daemon, run `hy daemon stop` (or press `X` on the Dashboard of `hyt`).

Update by running the same command again, then `hy daemon stop && hy daemon start`.

**Coming from Hybrid OS (0.41.0 or older).** Nothing is lost: the first time the new `hy`, `hyt` or `hybridd`
starts, the `hybrid-os` folders (config, data, state, cache) are moved to `hybrid`. If the old daemon is still
running, `hy daemon stop` stops it and moves the folders.

## Roadmap

- Validation on more Omarchy machines, and fixes from it.
- A verified sandbox for supervised agent Runs on Linux (today a Run on Linux needs the explicit unsandboxed
  opt-ins; sessions and tasks over tmux do not depend on it).
- Other platforms: other Linux distributions, macOS, Windows.
- The Desktop app.
- Publishing the source code.

## License

MIT (the license file ships in each release archive and with the source code).

---

Powered by [Coody](https://coody.app/?utm_source=hybrid&utm_medium=powered_by)
