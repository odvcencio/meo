# Mèo

Mèo is a native Linux browser written in [Kuda](https://github.com/odvcencio/kuda). You and an agent can work in the same tab. Type a message, let an agent press the button, and watch the result appear in the window. The agent can read that change as Markdown, inspect the accessibility tree, or request the page pixels.

![Mèo running on Linux with two tabs and a live accessibility tree beside the start page](assets/meo.png)

The cat is part of the demo. Mèo lays it out as inline SVG, sends drawing commands across a process boundary, and paints it with the same software renderer it uses for fetched pages.

## Run Mèo

Use Linux on amd64 with user and network namespaces, Landlock ABI 3 or newer, and a native Kuda compiler with `std.cell`, `std.window`, `std.textlayout` and `std.tls`. The tested compiler reports Kuda 0.24.2. For the desktop window, use X11 and install DejaVu Sans regular and bold. If the fonts are missing, Mèo uses a bitmap font.

```sh
git clone https://github.com/odvcencio/meo.git
cd meo
export KUDA_BIN="$(command -v kuda)"
"$KUDA_BIN" run build.kd -- build
./dist/meo --window
```

If Kuda is outside your PATH, set `KUDA_BIN` to its absolute path. Keep the three workers next to `dist/meo`. The supervisor exits with code 71 if it cannot start the renderer in isolation.

### Take a tour offline

1. On `about:meo`, press Tab, type `Kuda`, press Tab again and hit Enter. The page displays **Signal received from Kuda**.
2. Press **Ctrl+F**, type `button` and press Enter. The Elements panel finds the control and outlines it on the page. Select Reader to see the Markdown an agent reads.
3. Press **Ctrl+T** and open the agent playground. Pick Mars, then press **Ctrl+1** to return to your first tab. Your message is still there.
4. Press **Ctrl+L** to open `about:guide`, `about:keys` or a URL. A bare host uses HTTPS. Use **Alt+Left** and **Alt+Right** for history, **Ctrl+D** to save a page for this session, and **Ctrl+B** to see saved pages.

For a terminal-only tour, run these commands from the checkout.

```sh
./dist/meo --text about:meo
./dist/meo --a11y about:lab
./dist/meo --dump about:guide
./dist/meo --shot dist/home.png about:meo
"$KUDA_BIN" run build.kd -- test-demo
```

## Share a tab with an agent

Start the window and both listeners in one process. Both follow the active tab, including when you switch tabs. These listeners have no authentication. Use loopback only on a trusted machine.

```sh
./dist/meo --window --mcp 127.0.0.1:9222 --plan9 127.0.0.1:5640 \
  --allow-mutate about:meo
```

From a second terminal, read the live accessibility tree.

```sh
curl -sS http://127.0.0.1:9222/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":"tree","method":"tools/call","params":{"name":"get_a11y_tree"}}'
```

Use the `ref` fields in `result.structuredContent.a11y` for `type_text` and `click`. A reference stays with its node through edits. Fetch a fresh tree after navigation. Changes appear in the window and on subsequent 9P reads. Close the window or POST to `/shutdown` to stop the process.

| Interface | Supported operations |
| --- | --- |
| MCP over HTTP | POST a single JSON-RPC request with Content-Length. Supports `initialize`, `ping`, `tools/list`, `tools/call` and the original direct tool objects. |
| `--mcp-stdio` | Use this mode alone. Send one JSON object per line. Notifications have no response. |
| Tools | `list_tabs`, `get_policy`, `get_a11y_tree`, `get_page_text`, `extract_tables`, `navigate`, `type_text`, `click`, `eval_script`. |
| 9P2000.L | Walk to `/tabs/0/` over TCP. This path always points to the active tab. Read `url`, `markdown`, `a11y`, `policy`, `console` or `shot.png`. Start each PNG at offset zero. Write a single direct `click` or `type_text` object to `act` at offset zero. |

The default policy lets agents read the page and request navigation. `--allow-mutate` enables clicks and typing. Clicking a button can run its inline handler. `--allow-script` separately enables direct script evaluation. `--allow-local` permits local HTTP fixtures. Repeat `--allow-origin HOST` to restrict requests and redirects to specific host names.

## How it works

- Each tab has a separate renderer process. It parses HTML and CSS, lays out the document, runs a limited set of scripts, and produces a display list and accessibility tree. Its Kuda seal grants only standard input and output.
- The supervisor draws the browser controls separately from the page. It reads TrueType outlines and passes glyph widths to the renderer. The window and PNG encoder use the same 960 × 640 page buffer.
- A network worker handles HTTP and HTTPS, checks redirects, and connects to the IPv4 address it checked against policy. The supervisor supplies resolver settings and the PEM trust bundle from `/etc/ssl/certs/ca-certificates.crt`. Use `--ca-file FILE` to replace that bundle.
- The build also produces a prototype vault. The supervisor verifies its seal at startup. Browsing does not use the vault or persist cookies.

## Current limits

Mèo is experimental. Use it with test content and keep sensitive accounts out of it. It supports a subset of HTML, CSS, SVG and JavaScript. Many modern sites need features it lacks. Navigation is synchronous, history reloads documents, and each listener handles one connection at a time. The 9P interface supports the file operations above.

The X11 window is fixed at 1264 × 768. It supports four tabs, 24 history entries per tab and 24 saved pages per session. Keyboard input uses a US layout. Scroll with the arrow keys, Page Up, Page Down, Home, End or the scrollbar.

## Verify the build

```sh
"$KUDA_BIN" run build.kd -- test-isolation
"$KUDA_BIN" run build.kd -- test-demo
"$KUDA_BIN" test --require-tests ./...
"$KUDA_BIN" verify protocol
```

The isolation check exchanges real messages with a renderer and checks that the supervisor rejects a modified binary. The demo finds the input and button by role, checks that the default policy denies typing, and repeats the interaction with mutation enabled. The verifier checks the invariants declared in the protocol package. The build driver compiles the four command packages separately from the library tests.
