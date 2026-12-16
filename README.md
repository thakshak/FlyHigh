# FlyHigh

FlyHigh is a computer-use agent and MCP server for Linux desktops, aiming at feature parity with OpenAI's Skydive. You tell it what you want by voice or text, and it watches the screen, clicks and types across apps, and lets you take over or stop at any time.

FlyHigh is a fork of [Freefall](https://github.com/walidboulanouar/freefall) by the Freefall contributors. Freefall's Python brain, MCP server, safety gate and Rust clients come from upstream unchanged unless noted below. FlyHigh's work focuses on Linux: X11 and Wayland capture, input and stop controls, and making drive mode usable there.

## What FlyHigh changes

- **Drive mode on Linux.** Upstream's headless clients refuse drive mode. The Linux client now asks for your consent on its terminal before a drive run, and still refuses drive without a working stop monitor. See [clients/README.md](clients/README.md#linux-client).

The plan is tracked in [the Skydive parity roadmap](https://github.com/thakshak/FlyHigh/issues/7).

## Quick start on Linux

```
make venv                       # the Python brain and MCP server
make test-linux                 # Linux client unit tests
make e2e-linux                  # real X11 backends against Xvfb (needs xvfb, at-spi2-core, GTK)
cargo run --manifest-path clients/Cargo.toml -p freefall-linux -- --fake --text "show me a dry run"
```

The MCP server runs with `freefall mcp` (stdio) or `freefall mcp --http 127.0.0.1:PORT`, which listens on loopback only and needs a bearer token in `FREEFALL_MCP_TOKEN`.

Upstream's full README, covering install, modes, models and safety, is in [FREEFALL.md](FREEFALL.md).

## License

FlyHigh's own changes are under the GNU GPL v3 ([LICENSE](LICENSE)). Code from Freefall stays under its MIT license, kept in [LICENSE-FREEFALL](LICENSE-FREEFALL) with its copyright notice.
