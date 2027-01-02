# Mèo

Mèo is a browser for agents on macOS, Windows and Linux. [Start an MCP session](#share-a-tab-with-an-agent) to search [docs.rs](https://docs.rs/) for `serde`, follow a result and read the documentation. The agent can use the page’s links, controls and text without writing JavaScript. Page scripts run inside isolated [Kuda](https://github.com/odvcencio/kuda) cells.

You can also share a visible tab. Open **Page lens** to see the controls and text available to the agent. Use [review mode](#compare-choices-before-applying-one) to let an agent compare alternatives offline and bring a recommendation back to you. You can also [replay a page yourself](#try-an-edit-offline) in a disposable tab.

![Mèo displaying the Serde documentation on macOS with Page lens closed](assets/browsing.png)

## Run Mèo

[Download the archive for your computer](https://github.com/odvcencio/meo/releases/tag/v0.1.0-alpha.3). Check its SHA-256 against `SHA256SUMS`, then extract the executables together in a directory only you can change. Open a terminal in the extracted folder. Start with the built-in pages, which work offline.

| Archive | Launch | Graphics |
| --- | --- | --- |
| `meo-darwin-arm64.tar` | `./meo --window` | Metal on Apple silicon |
| `meo-windows-amd64.tar` | `.\meo.exe --window` | OpenGL on 64-bit Windows |
| `meo-linux-amd64.tar` | `./meo --window` | Direct Vulkan on an x86-64 virtual console |

Mèo draws the page and browser controls with the native graphics API. Interactive windows require that API. To compare a capture against the software renderer, run `./meo --renderer software --window-shot reference.png` without `--window`.

On **Linux**, run `./meo --window` from a foreground virtual console with the keyboard connected to standard input. Press **Ctrl+Q** to quit. Mèo uses Vulkan directly, without X11 or Wayland. The driver must expose a usable `VK_KHR_display` plane and a mode at least 1264 × 768. For a display-free test, run `./meo --window --headless --smoke-frames 3` with a driver that supports `VK_EXT_headless_surface`.

To use a mouse, replace `event7` with a readable evdev node for your relative mouse. Run this from the foreground console.

```sh
KUDA_MOUSE_DEVICE=/dev/input/event7 ./meo --window
```

Page lens starts closed. Click **Page lens** or press **Ctrl+O** to toggle it. The page reflows in place. Click **×** to dismiss the lens, or press Escape after clearing any active search or edit. Use `--panel reader` to start with Reader open.

Left-click to activate a control or tab. Drag the scrollbar or use the wheel over the page or side panel. Mèo draws the pointer in the window. Page captures sent to agents omit it. An invalid mouse device prevents startup. Leave the variable unset for keyboard-only input. Headless mode never opens the device.

Install the Vulkan loader, a Vulkan driver and DejaVu Sans regular and bold. Set `KUDA_VULKAN_DEVICE=gpu` to require a hardware device. Linux cells require user and network namespaces and Landlock ABI 3 or newer. Mèo exits with code 71 if it cannot start an isolated renderer.

On **Windows**, including when launching from WSL, extract the Windows archive onto a local Windows drive. The worker cells need access to the executables there. On **macOS**, the launcher requires the system `sandbox-exec` utility.

On **macOS and Windows**, enable web navigation with `--agent`, `--web-resources` or `--desktop-web`. Use trusted test content. Supply `--dns IPv4` and `--ca-file FILE` for a DNS server and a PEM trust bundle on Windows or when system files are unavailable.

### Build from source

Use a Linux x86-64 build host with a native Kuda compiler on your PATH. Build [this Kuda revision](https://github.com/odvcencio/kuda/commit/2169529e4be11109eede7788c39aa70b75b0bef7) for TrueType collections, direct display, desktop cells, Windows supervisor pipes, DNS in outbound-only Mac cells and isolated engine tests. The build driver passes `--direct-display` when compiling the Linux browser.

```sh
git clone https://github.com/odvcencio/kuda.git
cd kuda
git checkout 2169529e4be11109eede7788c39aa70b75b0bef7
mkdir -p dist
kuda build --bundle kudac/standalone/native.libs -o dist/kuda kudac/standalone
export KUDA_BIN="$PWD/dist/kuda"
cd ..
git clone https://github.com/odvcencio/meo.git
cd meo
"$KUDA_BIN" get github.com/odvcencio/deltadb@v0.9.0
"$KUDA_BIN" get
"$KUDA_BIN" lock --verify
"$KUDA_BIN" run build.kd -- build
./dist/meo --window
```

Run `"$KUDA_BIN" run build.kd -- desktops` to cross-compile and package the macOS and Windows apps. Copy the corresponding tar archive from `dist/` to the target computer.

### Browse public pages

Build from source for the latest browsing features, optional Page lens and macOS DNS fix. Run the matching command in the extracted browser directory. These examples limit requests and redirects to IANA.

```sh
# Linux
./meo --window --allow-origin www.iana.org https://www.iana.org/
# macOS
./meo --window --desktop-web --allow-origin www.iana.org https://www.iana.org/
```

On Windows, use a trusted PEM bundle of public roots and your network's IPv4 DNS server. Replace the example resolver and file path as needed.

```powershell
.\meo.exe --window --desktop-web --dns 1.1.1.1 --ca-file .\roots.pem --allow-origin www.iana.org https://www.iana.org/
```

Select **Root Zone Management** and open Reader. Press **Alt+Left** to return. Repeat `--allow-origin` for any other hosts you want to visit. On macOS, the outbound network cell needs a resolver that accepts DNS over TCP. Use `--dns` if the resolver in `/etc/resolv.conf` cannot do that.

### Take a tour offline

On macOS you can use Command for Ctrl shortcuts.

1. On `about:meo`, press Tab, type `Kuda`, press Tab again and hit Enter. The page displays **Signal received from Kuda**.
2. Press **Ctrl+F**, type `button` and press Enter. The Elements panel finds the control and outlines it on the page. Select Reader to see the Markdown an agent reads.
3. Press **Ctrl+T** and open the agent playground. Pick Mars, then press **Ctrl+P** to return to your first tab. **Ctrl+N** cycles forward. Your message is still there.
4. Press **Ctrl+L** to open `about:guide`, `about:keys` or a URL. A bare host uses HTTPS. Use **Alt+Left** and **Alt+Right** for history, **Ctrl+D** to save a page for this session, and **Ctrl+B** to see saved pages.

For a terminal-only tour, run these commands from the checkout.

```sh
./dist/meo --text about:meo
./dist/meo --a11y about:lab
./dist/meo --dump about:guide
./dist/meo --shot dist/home.png about:meo
./dist/meo --window-shot dist/reader.png --panel reader about:guide
"$KUDA_BIN" run build.kd -- test-workspace
```

## Share a tab with an agent

For a local agent, [build from source](#build-from-source). The alpha.3 download predates `--agent`. To try the browser in a terminal, run the following command from the checkout.

```sh
./dist/meo --agent https://docs.rs/
```

`--agent` starts MCP on standard input and output, enables typing, clicks, keyboard input and tabs, and lets sites load public HTTPS dependencies. It also enables desktop networking on macOS and Windows. On Windows, add `--ca-file .\roots.pem --dns 1.1.1.1` or your preferred trust bundle and resolver. No listening port is needed.

For clients that use `mcpServers`, replace the example path with the absolute path to your executable. Omit the URL to start on the built-in home page and let the agent choose where to navigate.

```json
{
  "mcpServers": {
    "meo": {
      "command": "/path/to/meo",
      "args": ["--agent", "https://docs.rs/"]
    }
  }
}
```

Find a field, enter a query and follow a result. For a quick terminal session, send one JSON object per line. Replace `e42` with the reference from the first reply.

```jsonl
{"name":"find_elements","arguments":{"role":"textbox","name":"find crate"}}
{"name":"type_text","arguments":{"ref":"e42","text":"serde"}}
{"name":"press_key","arguments":{"key":"Enter"}}
{"name":"find_elements","arguments":{"role":"link","name":"serde-1."}}
```

`find_elements` returns up to 24 matches. It matches roles exactly and searches accessible names by substring, ignoring ASCII case. Pass `"offset":24` for the next page. With no filters, it lists focusable controls. The results omit form values. Use `press_key` for Tab, Enter or Backspace, and `type_text` to replace a text field, textarea or editable region.

### Compare choices before applying one

Let an agent try three text colors on [WebAIM’s contrast checker](https://webaim.org/resources/contrastchecker/) while you keep the original page open. [Build from source](#build-from-source) and start a window with a loopback listener. Only use the listener on a trusted computer. It has no authentication.

```sh
./dist/meo --window --review --mcp 127.0.0.1:9222 --web-resources \
  https://webaim.org/resources/contrastchecker/
```

Send each object as a separate POST to `http://127.0.0.1:9222/mcp`. Replace `e97` and `e120` with the first and last matching textbox references. Use the active tab ID from `list_tabs`. The requests below assume a new session.

```jsonl
{"name":"find_elements","arguments":{"role":"textbox","name":"Hex Value"}}
{"name":"try_actions","arguments":{"if_tab":0,"steps":[{"name":"type_text","ref":"e97","text":"888888"},{"name":"type_text","ref":"e120","text":"FFFFFF"}]}}
{"name":"try_actions","arguments":{"if_tab":0,"steps":[{"name":"type_text","ref":"e97","text":"336699"},{"name":"type_text","ref":"e120","text":"FFFFFF"}]}}
{"name":"try_actions","arguments":{"if_tab":0,"steps":[{"name":"type_text","ref":"e97","text":"002244"},{"name":"type_text","ref":"e120","text":"FFFFFF"}]}}
{"name":"review_status"}
```

Each trial starts in a fresh renderer cell from the same recorded load. WebAIM’s own scripts calculate the ratios. In this example the results are 3.54:1, 5.99:1 and 16:1. To recommend the highest contrast, use its returned trial ID.

```json
{"name":"propose_trial","arguments":{"if_tab":0,"id":3}}
```

![Mèo on macOS comparing three WebAIM results with the 16:1 trial selected](assets/review.png)

The window shows the recommendation, every action and excerpts from the page. Click a changed row to compare that source range across trials. Select any trial, choose **Continue**, then **Apply changes** to adopt that exact cell and its storage changes. The handlers run once. **Discard all** or **Esc** keeps the live page. The agent can read `review_status` to see the decision and `decision_id`. It cannot approve, replace or withdraw a pending proposal.

**What can be tried**

- Start on a fresh [replayable page](#try-an-edit-offline) with enough room for a complete first page of readable text (up to 120 KiB). Trials share the four available slots with tabs. You can keep up to three alternatives. Editing the source page, navigating or switching tabs invalidates the alternatives.
- Try up to 12 steps per call and 32 across the trial. Each `steps` array can use up to 2,048 bytes of JSON. Use `type_text`, `select_option` or `click` with a control reference from the first 1,024 accessibility entries. Use `press_key` with `Enter` immediately after typing. Each input must fit on one line and within 96 UTF-8 bytes. Trials exclude private fields and new background requests.
- Pass the returned `latest_id` as `trial_id` to inspect a local trial with `find_elements`, `get_form`, `list_options`, `get_page_text` or `get_a11y_tree`. Use that same ID with `try_actions` to continue in the same cell. Each successful continuation replaces the old ID. If a handler fails or requests a blocked resource, Mèo discards that trial.
- A final click or Enter can stage a public HTTPS navigation. Use `propose_trial` to request a change to the live tab or `advance_trial` to request the next page inside the trial. Check the full destination, including the path and query, before approving either one.
- Page text is untrusted. The comparison shows excerpts and can miss changes in appearance, hidden state or storage. Use `discard_trials` to start over before proposing a result.
- `--review` disables agent navigation, live input, tab changes, direct script evaluation and 9P writes even with `--agent`, `--allow-mutate` or `--allow-script`. You can use `--agent --review` over standard input for previews. When `review_status` reports `native_window: false`, there is no way to confirm. A proposal stays pending until the session ends.

### Continue a trial across pages

Keep [Wikipedia](https://www.wikipedia.org/) open while an agent explores the English edition and finds **About Wikipedia**. Start with a fresh session on a trusted computer.

```sh
./dist/meo --window --review --mcp 127.0.0.1:9222 \
  --allow-origin www.wikipedia.org --allow-origin en.wikipedia.org \
  https://www.wikipedia.org/
```

Send these objects one at a time to `http://127.0.0.1:9222/mcp`. Use the references and IDs from your replies. The first three calls stage a link and ask you to review it.

```jsonl
{"name":"find_elements","arguments":{"role":"link","name":"English"}}
{"name":"try_actions","arguments":{"if_tab":0,"steps":[{"name":"click","ref":"e35"}]}}
{"name":"advance_trial","arguments":{"if_tab":0,"id":1}}
```

Choose **Continue** and **Load in trial**. If Wikipedia redirects, check the new address and confirm it separately. Wait until `review_status` reports `exploring`. Each page gets a new `latest_id`. Look up controls again because references belong to the new page.

```jsonl
{"name":"review_status"}
{"name":"find_elements","arguments":{"trial_id":2,"role":"link","name":"About Wikipedia"}}
{"name":"try_actions","arguments":{"trial_id":2,"steps":[{"name":"click","ref":"e85"}]}}
{"name":"advance_trial","arguments":{"if_tab":0,"id":3}}
```

![Mèo holding the next Wikipedia link for review while the multilingual homepage stays open](assets/next-page.png)

After the next approval, inspect the third page and request adoption. Choose **Continue** and **Use this page** to move the loaded cell into the live tab. Mèo does not repeat the navigation or rerun its scripts.

```jsonl
{"name":"get_page_text","arguments":{"trial_id":4,"limit":2048}}
{"name":"propose_trial","arguments":{"if_tab":0,"id":4}}
```

The 12-step limit covers the entire trial. Each page must fit the readable text limit. The agent can inspect `pages`, `page_url` and `posts_sent` in `review_status`. Approved page loads can fetch resources under the browsing policy. Each page uses a fresh cell and inherits trial storage only from an immediately preceding page on the same origin. Adoption stops if it would overwrite saved data for the destination.

### Review a POST before sending it

Try [DuckDuckGo’s HTML search](https://html.duckduckgo.com/html/) in a new window. The agent can fill out the form and recommend a search. Only a person at the visible browser window can send it.

```sh
./dist/meo --window --review --mcp 127.0.0.1:9222 --web-resources \
  https://html.duckduckgo.com/html/
```

Send each object to the same loopback endpoint as above. Use the control references and `latest_id` from your replies. This example assumes tab 0 and trial IDs 1 and 2.

```jsonl
{"name":"find_elements","arguments":{"role":"textbox"}}
{"name":"try_actions","arguments":{"if_tab":0,"steps":[{"name":"type_text","ref":"e27","text":"Kuda programming language"}]}}
{"name":"find_elements","arguments":{"trial_id":1,"role":"button","name":"Search"}}
{"name":"try_actions","arguments":{"if_tab":0,"trial_id":1,"steps":[{"name":"click","ref":"e28"}]}}
{"name":"propose_trial","arguments":{"if_tab":0,"id":2}}
```

The pending POST reports the URL, field count and `sent: false`. Earlier trial text can include what you typed. In the window, read the steps and choose **Review form**. Mèo shows the fields decoded from the exact bytes it will send. Use **Next steps** or **Next fields** when there is more than one page. Choose **Discard all** or press **Esc** to cancel. Choose **Send POST** to submit once.

![Windows preview of the DuckDuckGo form with its destination and two fields before submission](assets/submission.png)

Reviewed forms can send URL-encoded or text-only multipart data to public HTTPS destinations, including another origin. Mèo checks the allowed hosts and shows the source and recipient. It omits passwords, fields marked for sensitive autofill, disabled controls and file uploads. The agent cannot grant itself approval with `--allow-post-origin`.

**Check the fields marked Site.** The server can include hidden inputs to carry state between pages. Mèo includes them only in a reviewed POST from the original form back to the same HTTPS origin. The native window shows their names and values. The trial reports their count in `site_fields`. Mèo omits them from GETs, direct submissions and cross-origin forms. A 307 or 308 cannot forward a body containing these fields to another origin.

**Upgrading an existing launcher?** Remove `--review-default URL K=V` from the command and keep the page URL as the final argument. Mèo now reads these fields from the page. Check the values in the review window before each submission because the server can change them between pages.

Each reviewed POST can contain up to 32 fields in 8 KiB of encoded data. Field names must fit on one line and use at most 64 bytes. A hidden value can use up to 4 KiB. Longer values wrap across rows. Read through the last row before sending. Mèo blocks submissions that exceed 256 rows or contain text it cannot display in full. The URL can wrap onto a second line if the entire host and port fit on the first.

**Sending in a trial is a real submission.** Use `advance_trial` and **Send in trial** to receive the response inside the trial. Discarding it later cannot undo an approved POST. Each top-level redirect pauses for a separate native decision, up to five redirects per navigation. The agent can read `redirect_status` and `redirect_from` while the status is `redirect`.

| Response to a reviewed POST | What the next approval sends |
|---|---|
| 301, 302 or 303 | A GET to the new URL with no form body |
| 307 or 308 | The same POST bytes after another field review and **Resend POST** |

Mèo expects a final 200 HTML response and never automatically retries a reviewed POST. `approved_posts` counts approvals even if the response fails or you stop at a later redirect. If `review_status` reports `unconfirmed`, the site may have received the request. Check the site before trying again.

### Correct a form and use its answer on the next page

Try multiplying 2/3 by 3/5 on [CalculatorSoup](https://www.calculatorsoup.com/calculators/math/fractions.php), then add 1/10 to the answer. Mèo reads the form from the page. Use the same launch options for any public HTTPS site.

```sh
./dist/meo --window --review --desktop-web --mcp 127.0.0.1:9222 \
  https://www.calculatorsoup.com/calculators/math/fractions.php
```

1. Find the **Calculate** button with `find_elements`. Pass its reference to `get_form` to find the four textboxes and the **Operator** list in that form. The first numerator is required and accepts up to eight characters.
2. Try clearing the numerator and clicking **Calculate** in one `try_actions` call. Mèo stops the batch at the invalid submission. The trial reports `blocked_submission` with the field's `ref` and `reason` of `valueMissing`. A nine-digit numerator gives `tooLong`. Neither request leaves the trial.
3. Use `latest_id` as `trial_id` to correct the same form. Enter the four numbers, select **×** and click **Calculate**. Inspect the unsent destination before asking for `advance_trial`. Mèo keeps the failed attempts in the review history. Only a successfully staged navigation clears the block on approval.
4. Review the six fields in the window and choose **Send in trial**. Read the result with `get_page_text`. Find fresh references on that page and use the returned 2/5 in the next calculation. Approve the second POST separately. Check that the final answer is 1/2 before proposing that page.

![Mèo shows both invalid attempts and the corrected form awaiting review on Linux](assets/form-validation.png)

![Mèo on Windows shows the second calculation with the hidden action field marked Site](assets/site-fields.png)

Try the same sequence on [GIGAcalculator](https://www.gigacalculator.com/calculators/percentage-calculator.php). Check which radio button is selected. With **percent change from X to Y** selected, enter 80 and 100. Use the resulting 25 as the first number on the next page and enter 30 as the second. The answer should be 20%.

### Take a real form through a redirect

Find the text forecast for ZIP 10001 from the [Storm Prediction Center](https://www.spc.noaa.gov/). The ZIP form submits to another origin. The lookup, the redirect, and the link to the text version each need a separate decision. Use a fresh [source build](#build-from-source) and keep the original tab open.

```sh
./dist/meo --window --review --desktop-web --mcp 127.0.0.1:9222 \
  https://www.spc.noaa.gov/
```

Send one request at a time to `http://127.0.0.1:9222/mcp`. Substitute the references and trial IDs from your own replies. Check that the field belongs to a POST form with origin `https://forecast.weather.gov` before entering the ZIP.

```jsonl
{"name":"find_elements","arguments":{"if_tab":0,"role":"textbox","name":"ZIP"}}
{"name":"get_form","arguments":{"if_tab":0,"ref":"e54"}}
{"name":"try_actions","arguments":{"if_tab":0,"steps":[{"name":"type_text","ref":"e54","text":"10001"},{"name":"press_key","key":"Enter"}]}}
{"name":"advance_trial","arguments":{"if_tab":0,"id":1}}
```

Choose **Review form**. Check that the destination is `https://forecast.weather.gov/zipcity.php` and the only field is `inputstring` with value `10001`. **Send in trial** sends the ZIP. Review the 302 destination separately. Choose **Continue** and **Load in trial** to follow it with a GET.

![Mèo showing the full redirect address and the change from POST to GET on Linux](assets/forecast-redirect.png)

Wait for `review_status` to return `exploring`. Use its new `latest_id` to find the result link on page two. The original tab still shows the Storm Prediction Center.

```jsonl
{"name":"review_status"}
{"name":"find_elements","arguments":{"if_tab":0,"trial_id":2,"role":"link","name":"Text Only Forecast"}}
{"name":"try_actions","arguments":{"if_tab":0,"trial_id":2,"steps":[{"name":"click","ref":"e560"}]}}
{"name":"advance_trial","arguments":{"if_tab":0,"id":3}}
```

After you approve the link, check the new trial for the New York forecast. If it matches, propose that page and choose **Continue** and **Use this page**. Mèo keeps the loaded result without repeating the POST.

```jsonl
{"name":"review_status"}
{"name":"get_page_text","arguments":{"if_tab":0,"trial_id":4}}
{"name":"propose_trial","arguments":{"if_tab":0,"id":4}}
```

### Try an edit offline

Start a fresh session with `./dist/meo --agent https://www.charactercountonline.com/`. Enter one phrase on the live page, then try another in a new offline tab. Send one call at a time. Use the IDs returned by `list_tabs` and `replay_tab`, and replace each `e101` with the reference from that tab’s `find_elements` reply.

```jsonl
{"name":"list_tabs"}
{"name":"find_elements","arguments":{"if_tab":0,"role":"textbox","name":"Start typing"}}
{"name":"type_text","arguments":{"if_tab":0,"ref":"e101","text":"Mèo 東京 hello."}}
{"name":"replay_tab","arguments":{"if_tab":0}}
{"name":"find_elements","arguments":{"if_tab":1,"role":"textbox","name":"Start typing"}}
{"name":"type_text","arguments":{"if_tab":1,"ref":"e101","text":"Explore Mèo"}}
{"name":"compare_tabs","arguments":{"if_tab":1,"id":0}}
{"name":"close_tab","arguments":{"if_tab":1,"id":1}}
```

The site counts 13 characters in the original and 11 in the replay. Closing the replay discards its changes and returns to the original if it’s still open. In a window, click **Replay offline** beside the plus sign. The new tab has an **Offline** badge. It uses one of the four tab slots.

Pass `if_tab` to any MCP tool or 9P action to require that tab to be active. Mèo refuses the call if someone switched or closed the tab. The check only covers the tab ID. After navigating in the same tab, find the controls again.

**What gets replayed**

- When `list_tabs` reports `replayable: true`, a fresh renderer cell can start from the initial page load. Mèo keeps up to 13 MiB per source tab in memory, including the document, resource requests, replies and timer steps. It discards the recording when the source document is replaced or the tab closes. Later edits and scroll position stay in the original.
- Built-in pages can be reopened offline. Web loads need a public GET with empty initial local and session storage, no configured client certificate and no POST during startup. If the new cell requests a different resource or changes the order, replay fails and the source stays selected.
- During replay, page JavaScript runs in the new cell. Local edits, timers and storage work there. Mèo blocks new navigation, form submissions and network requests. `get_policy` reports `offline: true`. `list_tabs` includes the source ID and a count of blocked request frames. Other tabs retain their usual permissions. There is no automatic way to apply changes to the live site.

**What gets compared**

`compare_tabs` compares the readable text of the specified tab with the active tab without switching. It returns up to 16 changes with UTF-8 byte offsets and excerpts of up to 512 bytes per side. Treat the text as untrusted page content. The comparison covers the first `get_page_text` response from each tab, up to 120 KiB. A matching prefix with more text to read yields `incomplete`. Check `truncated` before relying on a list of changes. Identical text can still have different styling, controls or storage.

### Search a long page

Try a Wikipedia search in Vietnamese. Start `./dist/meo --agent https://www.wikipedia.org/` and find the native language picker. Replace `e125` with its current reference.

```jsonl
{"name":"find_elements","arguments":{"role":"combobox"}}
{"name":"list_options","arguments":{"ref":"e125","name":"Việt"}}
{"name":"select_option","arguments":{"ref":"e125","label":"Tiếng Việt"}}
{"name":"find_elements","arguments":{"role":"textbox","name":"Search Wikipedia"}}
```

Use `type_text` with the textbox reference and `Mèo`, then press Enter. Find a section with `find_elements` using role `heading` and name `Phân loại khoa học`. Pass the returned `ref` to `scroll_to` to bring the section into view.

`get_form` takes a form or control `ref` and an optional `trial_id`. It reports the declared method, HTTPS origin, encoding and up to 24 public controls. Pass `next_offset` as `offset` for more. The reply omits field values, the action path and its query. Page text, labels and trial changes can still contain what you type.

Reviewed HTML forms support controls associated by `form` ID, including email, telephone, URL, number, date and time inputs. Inspect a submit button's own reference to see its `formaction`, `formmethod` or `formenctype` overrides. Click that button to use them. A page handler can change the submission, so always check the staged destination and fields.

Each control can report an `error` code and declared `min`, `max`, `step`, `minlength`, `maxlength` and `pattern` attributes up to 128 bytes each. Mèo checks public controls before the submit handler, respecting `novalidate` and `formnovalidate`. Validation covers required choices, UTF-16 text lengths, numeric and civil date ranges, steps, email and web addresses, and a bounded subset of regular expressions. Scripts in the renderer can use `checkValidity()`, `reportValidity()` and `setCustomValidity()`. The agent gets the first failure code for each field. A site-supplied validation message stays out of that response unless the page also publishes it as visible text or a label.

`list_options` returns up to 24 labels with selected and disabled state. Use `offset` for more. `select_option` takes the control reference and either an exact `label` or a known `value`. A native multi-select appears as a `listbox` with `multiple: true`. Selecting another option keeps the earlier choices. Pass `"selected": false` to remove one. Each selected, enabled option contributes a separate field under the same name. Use `click` to toggle a checkbox or pick a radio button and check `checked` in the next `get_form` reply.

Both `get_page_text` and `get_a11y_tree` accept `limit` and `offset`. If a reply contains `next_offset`, send it back as `offset` to continue. Text ranges use UTF-8 bytes and keep characters intact. Tree ranges count accessible nodes. Start again after navigation or a change to the page.

Use `--mcp-stdio` alone for inspection and navigation. Add `--allow-origin HOST` for each host you want to permit, including API and asset hosts in agent mode. The default agent session keeps direct script evaluation, private networks and profile persistence off. Agent submission of POST forms still requires `--allow-post-origin`.

### Connect to a visible window

Start the window and both listeners in one process. Both follow the active tab, including when you switch tabs. These listeners have no authentication. Use loopback only on a trusted machine.

```sh
./dist/meo --window --mcp 127.0.0.1:9222 --plan9 127.0.0.1:5640 \
  --allow-mutate about:meo
```

Press **Ctrl+J** to open Activity. It shows the last 64 MCP tool calls and 9P writes across tabs, newest first. Each entry records the action, tab ID, transport and outcome. Arguments, form values and scripts stay out of the log.

Send this JSON to `http://127.0.0.1:9222/mcp` with POST to read the accessibility tree.

```json
{"jsonrpc":"2.0","id":"tree","method":"tools/call","params":{"name":"get_a11y_tree"}}
```

Use the `ref` fields in `result.structuredContent.a11y` for `type_text` and `click`. A reference stays with its node through edits. Fetch a fresh tree after navigation. Changes appear in the window and on subsequent 9P reads. Close the window or POST to `/shutdown` to stop the process.

| Interface | Supported operations |
| --- | --- |
| MCP over HTTP | Up to 4 concurrent clients. POST a JSON-RPC request with Content-Length (supports `initialize`, `ping`, `tools/list`, `tools/call` and direct tool objects), or subscribe with `GET /events` for live Server-Sent Events (`text/event-stream`). |
| `--mcp-stdio` | Send one JSON object per line. Notifications have no response. With `--shot` or `--window-shot`, Mèo captures the final state when input closes. |
| Inspection | `find_elements`, `get_form`, `list_options`, `list_tabs`, `get_policy`, `get_a11y_tree`, `get_page_text`, `extract_tables`, `get_metadata`, `get_canvas_scene`, `get_viewport`, `get_screenshot` (`trial_id`, `annotate`), `get_net_log`, `get_console`, `list_page_tools`, `wait_for`, `get_receipt`, `get_trace`. The screenshot is an MCP image block containing the page only. |
| Scoped leases | `mint_lease`, `list_leases` and `revoke_lease` (root controller only). Delegated agents authenticate with `X-Meo-Lease` or `Authorization: Bearer` tokens, pinned to one tab with optional read-only and budget attenuation. |
| Tabs | `new_tab` selects a new start page. `switch_tab` and `close_tab` take an integer `id` from `list_tabs`. IDs survive closing earlier tabs. The agent cannot close the last tab. |
| Review mode | With `--review`, use `try_actions`, `fork_trial`, `advance_trial`, `review_status`, `discard_trials` and `propose_trial`. Only a person at the window can approve a navigation or apply a trial. |
| Offline tabs | `replay_tab` opens the initial load in a fresh cell. `compare_tabs` takes another tab’s `id` or `trial_id` / `other_trial_id` as its baseline. Both tools require `--agent` or `--allow-mutate` with review mode off. |
| Navigation and input | `navigate`, `go_back`, `go_forward`, `reload`, `scroll_to`, `type_text`, `select_option`, `press_key`, `click`, `eval_script`, `eval_module`. Pass an element `ref` or an absolute document coordinate in pixels as `y` to `scroll_to`. |
| 9P2000.L | Supports `TGETATTR` and `TREADDIR` over TCP. Walk `/tabs/0/` (active tab), `/tabs/<id>/`, `/trials/<id>/`, `/events`, `/receipt` or `/trace`. Tab files include `url`, `a11y`, `markdown`, `policy`, `console`, `net`, `tables`, `forms`, `tools`, `meta`, `canvas`, `shot.png` and writable `act`. Trial files include `url`, `a11y`, `markdown`, `console`, `tables`, `diff`, `status`, `meta`, `canvas` and `shot.png`. Start each PNG at offset zero. |

The default policy lets agents inspect the page and call `navigate`. Use `--allow-mutate` to enable clicks, typing, tab changes, history, reload and scrolling. Use `--max-actions N` and `--max-mutations N` to enforce formally verified per-session action and mutation budgets (`0` = unlimited). Page scripts run automatically inside the renderer cell on fetched pages. `--allow-script` separately enables direct evaluation by an agent. `--allow-local` permits local HTTP fixtures. Repeat `--allow-origin HOST` to restrict requests and redirects to specific host names.

### Return data from a page module

Start Mèo with `--agent --allow-script https://example.com/` to let a trusted caller evaluate code in the current page. This grants access to the page DOM and site storage. Both evaluation tools execute inside the origin cell. The browser returns the JSON value of a module’s default export after top-level await settles. A module with no default export returns `null`.

```json
{
  "name": "eval_module",
  "arguments": {
    "imports": {"clsx": "https://cdn.jsdelivr.net/npm/clsx@2.1.1/dist/clsx.mjs"},
    "code": "import cx from 'clsx'; export default {title: document.title, classes: cx('result', {active:true})}"
  }
}
```

On the line-based transport, send this object on one line. The optional `imports` object maps package names to browser ES modules for this call. The module cache belongs to the page. Code, import map and four bytes of framing must fit in 2,048 bytes. The browser runs no npm installation or lifecycle scripts.

## Load styles, images and scripts

Open an HTML page normally. Mèo resolves linked stylesheets, images, external scripts and script fetches against the final document URL. By default each request must match the page’s scheme, host and port and pass the navigation policy. Use `--web-resources` or `--agent` for public HTTPS pages that need third-party scripts, stylesheets, images and API responses. The broker sends an anonymous request with the page origin and requires a matching `Access-Control-Allow-Origin` header or `*` even for images and classic scripts. It enforces the host allowlist and blocks private addresses. You can also grant a page access to [one JSON API](#search-across-origins) separately. Mèo accepts identity, gzip and deflate (RFC 1950 zlib with Adler-32 check and raw deflate) responses and limits decoded documents to 4 MiB. The renderer holds up to 16,384 DOM nodes, 32,768 attributes and 8,192 accessibility entries. Page lens shows the first 1,024 entries. A link to a fragment on the current page scrolls to the matching ID or named anchor without reloading. The network worker requires a 200 response with the matching media type for subresources. It rejects redirects for these resources. Each page load or input action can start 16 network requests, or 32 with `--web-resources` or `--agent`. The response budget is 8 MiB. Mèo stops starting requests after 15 seconds. Timers have a separate limit of 128 callbacks.

- Linked stylesheets can use up to 256 KiB each and 512 KiB total. The cascade processes up to 2,048 selectors across embedded and linked sheets. Combine tags, classes, IDs and simple attribute tests with descendant and child selectors. Mèo handles `!important`, inherited custom properties, `var()` fallbacks, `calc()`, `min()`, `max()`, `clamp()`, screen width media queries, percentage widths, `flex-wrap`, `position: sticky`, `aspect-ratio`, `border-radius`, `opacity`, `overflow: hidden`, `box-shadow`, `linear-gradient()`, `visibility: hidden`, edge-specific borders (`border-top/right/bottom/left`) and `text-transform`. It uses the page viewport for media queries. CSS grids support up to eight columns with fixed or fractional widths, simple `minmax()` and `repeat()` tracks, `row-gap`/`column-gap` and up to twelve rows of named areas.
- Zero-capability 2D `<canvas>` rasterizer & semantic scene graph: `<canvas>` elements expose `getContext('2d')` (transforms, rects, paths, arcs, Bézier/quadratic curves, text, `measureText`) and PNG `toDataURL()` inside `meo-origin`. Mèo extracts bounded semantic scene graphs (primitive counts, hex palette, shapes and sanitized text labels) via MCP `get_canvas_scene` and 9P `/tabs/<id>/canvas` or `/trials/<id>/canvas`. Native HTML5 `<details>`/`<summary>` toggle without JS and `<dialog>` supports `showModal()`, `show()`, `close()`, `open` and `returnValue`.
- Use same-origin SVG files in images and CSS backgrounds. Mèo resolves background URLs relative to their stylesheet and fetches only matching backgrounds. Its static SVG decoder handles `<defs>`, `<use href="#id">`, filled and stroked paths (`stroke`, `stroke-width`) with lines, quadratic and cubic curves, elliptical arcs (`A`/`a`), basic shapes (`rect`, `circle`, `ellipse`, `line`, `polyline`, `polygon`), chained `translate()`/`scale()`/`matrix()` transforms and simple styles. It uses the first color stop for gradients. SVG scripts and external references never run. Filters remain unsupported.
- Images can be non-interlaced PNGs, baseline grayscale or YCbCr JPEGs, or still WebP images (lossy and lossless, including alpha). Use images up to 1024 × 1024. The renderer keeps up to 16,384 samples per image and 32,768 per document. Larger images lose detail. Supply `alt` text for missing images or unsupported formats such as progressive JPEG and animated WebP.
- Mèo runs page JavaScript in the renderer cell. External classic scripts and modules can each be up to 6 MiB. For scripts over 4 KiB the interpreter compiles function bodies on first call. Each load or input action has a budget of 150,000 steps, or 10 million once the page loads a script over 128 KiB. The renderer reserves 16 MiB for source and strings, 262,143 syntax nodes, 131,071 objects including scopes, 524,287 properties and 64 pending jobs.
- Start a module with `<script type="module" src="./main.js"></script>`. Put static named, default, namespace or side-effect imports first. Imported URLs resolve relative to their importer. Each URL runs once. Use up to 24 modules per page. Place an inline `<script type="importmap">` before the first module to map exact names or slash-terminated prefixes under `imports`. Map targets resolve relative to the document. Mèo uses the first map and supports up to 16 KiB of entries. Use `await import(name)` to load a module on demand. Dynamic imports share the page’s URL cache, import map, live bindings and network policy. A module can read its own URL with `import.meta.url`. Cyclic dependencies remain unsupported.

### Read and enter multilingual text

Try entering `Mèo 東京 한글 العربية שלום 42` in [URL Encoder](https://www.urlencoder.org/) with live mode on. The page receives the text in logical order. Mèo applies bidirectional ordering and Arabic joining when it paints each text run. Wrapping keeps grapheme clusters together and respects common East Asian punctuation. JavaScript indexes strings by UTF-16 code unit and iterates by code point.

JavaScript regular expressions in Unicode mode can match general categories such as `\p{Letter}` and emoji properties such as `\p{Emoji_Presentation}`. The [Kuda generator](tools/ucd/main.kd) builds the lookup table from the [Unicode 17.0 data files](https://www.unicode.org/Public/17.0.0/ucd/). Each archive includes the [Unicode license](LICENSE-UNICODE).

The supervisor looks up missing glyphs in installed TrueType fonts and collections. Cells receive widths only. On Linux, install DejaVu Sans and WenQuanYi Zen Hei or Droid Sans Fallback for East Asian coverage. The Mac and Windows builds use system fonts. Support depends on available outlines. Color emoji, full Indic shaping and bidirectional ordering across separate inline elements remain limited.

CSS supports inline formatting elements, inline blocks, absolute children of positioned containers, percentage insets and logical padding and margin edges. Use `dir="rtl"` on a container to reverse the inline start and end edges.

### Search across origins

Run `./meo --agent https://hn.algolia.com/` and use the search field without configuring an API host. For a narrower grant, open [HN Search](https://hn.algolia.com/) in a window, type `SQLite` and look for links to matching stories. The React app sends the query to its Algolia index. The second origin is the API used by the hosted bundle.

```sh
./meo --window --desktop-web --allow-origin hn.algolia.com \
  --allow-cors https://hn.algolia.com https://uj5wyc0l7x-dsn.algolia.net \
  https://hn.algolia.com/
```

On Windows use `.\meo.exe` and add `--dns 1.1.1.1 --ca-file .\roots.pem` before the URL. On Linux you can omit `--desktop-web`.

`--allow-cors FROM TO` grants one pair of HTTPS origins, in that direction only. Use lowercase origins without a trailing slash. Any script on the source origin can send data to the destination. The grant does not authorize navigation, scripts or other resources. The broker sends the source origin and accepts JSON up to 256 KiB when a single `Access-Control-Allow-Origin` header matches the source or `*`.

Both `fetch` and asynchronous `XMLHttpRequest` support cross-origin GETs and plain text, URL-encoded or JSON POSTs with bodies up to 2 KiB. For `application/json`, the broker first sends an anonymous `OPTIONS` request. It sends the body only if the server allows the origin and content type. Both requests count against the page budget. Mèo omits cookies and client certificates. It rejects redirects, credentialed cross-origin requests and arbitrary request headers. Public web mode also accepts text, HTML, CSV and JSON-based media types from APIs, up to 256 KiB. An HTTP error response carries its status and `ok: false`. A network denial rejects the fetch promise.

### Fetch data after a click

This handler accepts clicks on a button or its children. The response is a JSON array of objects with `open` and `deck` fields.

```js
document.addEventListener("click", async event => {
    if (!event.target.closest("button#join")) return
    const response = await fetch("/availability.json")
    const seats = await response.json()
    const free = seats.filter(s => s.open).map(s => s.deck)
    document.querySelector("#notice").textContent = free.join(" and ")
})
```

Use `readystatechange`, `DOMContentLoaded`, `load`, `click` and `input` listeners, bubbling, `preventDefault()`, `classList`, `dataset`, `style.display`, `history.{pushState,replaceState,back,forward,go}` with `popstate`, `Headers` (`Response.headers` / `Response.statusText`), `AbortController`/`AbortSignal` (including `fetch` `signal`), `MutationObserver` (`childList`, `characterData`, `attributes`), `ResizeObserver`, `IntersectionObserver`, `performance.now()`, `Event`/`CustomEvent` + `dispatchEvent`, `structuredClone` and privacy-safe `FormData` (omitting password/hidden/disabled inputs). Create passive elements with `createElement`, insert them with `appendChild` or `replaceChildren`, and detach them with `remove`. Mèo reuses parsed stylesheets across updates at the same viewport width.

Page scripts can read and update `URL.searchParams`, preserve repeated fields with `URLSearchParams` and pass a URL to `fetch`. The same network policy applies. The query parser accepts up to 512 pairs and 32 KiB. For large JSON literals in scripts, Mèo indexes object fields and decodes nested records on demand. This lets a search page use its own index inside the renderer cell.

Delegated event handlers can use `closest` and `matches` with grouped selectors and attribute filters. Text fields dispatch `input` while edited and `change` when focus leaves a changed value. Scripts can assemble a `DocumentFragment`, clone passive nodes, walk a subtree with `createTreeWalker` and add options to a select. Mèo rebuilds supported `innerHTML` updates with the [passive markup filter](engine/fragment.kd). The filter keeps formatting, list and table elements and drops scripts and event attributes.

The renderer samples UTC time at navigation and advances its clock by each timer's scheduled delay. Intervals share the timer budget and can cancel themselves. `Intl.DateTimeFormat` supports common English date and time fields in UTC. Other time zones are unavailable. `Intl.RelativeTimeFormat` produces English labels. Case-insensitive regular expressions fold ASCII letters only.

Submit same-origin GET search forms with Enter or a submit button. Mèo includes named text, search, textarea and select controls, checked checkboxes and radio buttons, and the clicked submitter. It skips private, hidden and disabled inputs. A submit listener can cancel navigation with `preventDefault()`.

The supervisor handles same-origin GETs for JSON, binary data (`application/octet-stream`) and Shimu KDB1 frames up to 32 KiB. Use `await` directly in declarations, assignments or as a statement. Use `new Promise` for callbacks. Promise chains support `then`, `catch`, `finally`, `Promise.all`, `Promise.allSettled` and `Promise.race`. Microtasks run before the next request. Mèo can send two independent script GETs through separate network cells. Each counts against the request budget. Mèo delivers their replies to JavaScript in request order, so a slow first response can delay the second. Factotum sessions use one broker. Mèo clamps each timer delay to 0–100 ms. After one second of total timer sleep per action, it runs remaining callbacks without sleeping. The browser waits for this work before completing the action.

### Keep site preferences

Run `./meo --window --profile meo.data` to save localStorage across launches. Without a profile, Mèo keeps both stores in memory. Pages on the same scheme, host and effective port share localStorage across tabs. Each tab has its own sessionStorage, which survives a reload and expires when the tab closes.

```js
localStorage.setItem("prefs", JSON.stringify({ density: "compact" }))
const prefs = JSON.parse(localStorage.getItem("prefs"))
sessionStorage.setItem("view", prefs.density)
```

Each store holds 12 KiB including keys and lengths. Mèo has 64 slots across origins and tabs. Use one browser process per profile. The supervisor writes the file atomically. The file is unencrypted and scripts can read their origin’s values, including agent code enabled by `--allow-script`. Keep credentials in Factotum and use a separate profile for automation.

### Use reactive HTML

Mèo compiles a subset of Alpine directives from the initial page. Use object literals in `x-data`, including nested scopes, and bind up to 256 elements with `x-show`, `x-text`, simple text `x-model`, `x-init`, `x-on:click` or `@click`. The `.outside` click modifier can dismiss a menu. Mèo refreshes these bindings after events and async replies. It skips template bodies and `x-ignore`. The upstream Alpine bundle, plugins, transitions and `x-for` are unsupported.

### Submit a form

Click Submit or press Enter in a text field. A direct same-origin POST can send up to 8 KiB of public form data. Mèo supports named text and search inputs, textareas, selected options, checked boxes and radio buttons, and the clicked submitter. Direct submissions omit password, hidden and disabled inputs. File uploads are unavailable. Ordinary POST forms use URL encoding by default and can specify `enctype="multipart/form-data"`. Mèo displays a successful HTML reply. It refuses direct POST redirects and never resends a body on reload.

For agents, `--allow-mutate` alone does not authorize POST. To test an app you control, add `--allow-post-origin https://app.example.org` with the exact HTTPS origin, including a nonstandard port if needed. This grants permission to submit forms on that origin. Use a test account.

### Run a reactive Shimu app

Start the [departures server](examples/departures/main.kd) from the repository root. In a second terminal, open the board in your local Linux build.

```sh
"$KUDA_BIN" run examples/departures
# In the other terminal
./dist/meo --window --allow-local http://127.0.0.1:8787/
```

Type a trip note and choose Hạ Long Bay, Cát Bà Island, then Lan Hạ Lagoon. The totals change from $32 to $47 to $41. The note stays in place. This single-visitor demo keeps its [Shimu graph](examples/board/board.kd) in memory and resets it when you open the page. The graph computes the total from the fare and port fee and sends only changed values to Mèo.

Use a managed form to update the page without a script.

```html
<form method="get" data-shimu-managed action="/route/bay">
  <button>Hạ Long Bay</button>
</form>
```

Managed GETs request the same-origin action URL as written and send no form fields. Set `method="post"` or omit the method for a managed POST. It sends multipart form data by default. Set `enctype="application/x-www-form-urlencoded"` for URL encoding. Both methods expect a KDB1 response. The form exposes `data-shimu-form-state` as `pending`, `success` or `error`, with `aria-busy` during the request. For versioned responses Mèo ignores revisions at or below the last one applied to that form.

### Send KDB1 frames

Give a target a name, for example `<output data-kdb="status"></output>`. On the server, write a KDB1 frame with [Shimu’s codec](https://github.com/odvcencio/shimu/blob/v0.11.0/web/kdb/kdb.kd).

```kd
import shimu.web.kdb

func receipt(mut out: []mut u8) -> usize {
    var patch: kdb.Writer
    guard patch.Init(out) && patch.Text(kdb.HashID(b"status"), b"Saved") else {
        return 0
    }
    return patch.Finish()
}
```

Serve the frame as `application/vnd.kuda.kdb` or `application/vnd.shimu.kdb1`. Fetch it from the page with `fetch("/receipt?format=kdb").then(r => r.arrayBuffer()).then(frame => document.applyPatch(frame))`.

Mèo implements the ten operations in Shimu v0.11.0 within the renderer’s DOM and style limits.

| Operation | Effect |
| --- | --- |
| `TEXT`, `APPEND_TEXT` | Replace the contents or append a text node. |
| `HTML` | Rebuild up to 8 KiB of markup using [allowed formatting, list and table elements](engine/fragment.kd). Mèo keeps link text and drops links, scripts, styles, event handlers, controls and resource loads. |
| `ATTR`, `PROP` | Update public attributes and properties such as `title`, `value` and `disabled`. Use attribute flag 1 with an empty value to remove an attribute. |
| `CLASS`, `STYLE` | Add, remove or toggle one class, or set or clear one supported inline declaration. |
| `REMOVE` | Detach an element. |
| `MORPH_LIST` | Render newline-separated text rows using a passive tag, defaulting to `li`. An empty value clears the list. |
| `SIGNAL` | Deliver `kdb:signal` to the target after commit. Read `detail.id`, `detail.k` and `detail.w`. IDs above 2147483647 arrive as decimal strings. |

Each frame can contain up to 64 operations in 32 KiB. Decimal `data-kdb` values use their unsigned 32-bit ID directly. Other names use `kdb.HashID`. A frame can address the same element repeatedly. Each ID must resolve to exactly one connected, eligible element. Mèo rejects malformed frames, private inputs, executable targets, event attributes, URL writes and updates that exceed the document budget. A rejected frame leaves the targeted content unchanged and emits no signals.

For direct calls, `document.applyPatch(frame)` returns a boolean and leaves revision ordering to the app. The [travel app](tests/identity/app.kd) uses all ten operations in one receipt. Servers using GSXM must switch to KDB1.

### Load React or Vue from a script tag

Serve production JavaScript from the same origin as your HTML. The [package readers](#exercise-production-javascript-bundles) use React and React DOM 18.3.1 with React Paginate 8.3.0, Vue 2.7.16 with Vuejs Paginate 2.1.0, and Vue 3.5.13 with reactive pagination. These scripts use their own renderers. Mèo supports a subset of classes, proxies, typed arrays, regular expressions, DOM mutations and event handlers. Precompile JSX and Vue templates before shipping them.

The renderer accepts direct `eval` calls with a single string literal for bundles that embed module factories. It interprets those literals in the same cell and charges them to the same page budget. It refuses computed source strings. Scripts inserted through DOM operations stay inert. Agent script requests require `--allow-script` and go through the renderer cell too.

Use `--script-stats` to print the total script bytes, largest script, completed and failed top-level scripts, interpreter steps and literal evaluations, cross-origin request and accepted response counts, and response bytes after the first navigation. These counters do not track errors an app catches or failures in later event handlers.

### Edit a component in the Vue Playground

```sh
./meo --window --desktop-web --allow-origin play.vuejs.org --vue-preview https://play.vuejs.org/
```

1. Type into the preview’s text field. The heading updates as you type.
2. Click **+**, name a file `Counter.vue` and open its tab. Enter a component with a `<template>` and optional `<script setup>` and `<style>` blocks.
3. In `App.vue`, add `import Counter from './Counter.vue'` to the setup script and `<Counter />` to the template. Switch back to `Counter.vue` to edit it inside the parent preview. Use **Undo** and **Redo** in each tab. **Run** restarts the preview.
4. Choose **js** for the generated render function, **css** for the style block or **preview** to interact with the result.

The hosted Playground’s own bundle manages the files and receives edits. Mèo supplies a native editor with line numbers, syntax coloring and keyboard navigation. A Kuda compiler in the renderer translates a subset of single-file components. It supports named Vue imports, refs, computed values, runtime `defineProps` and `defineEmits` declarations, interpolation, bindings, `v-if`, `v-for`, text `v-model` and click handlers. It keeps up to eight opened Vue files per navigation, 8 KiB per file and 16 revisions per file. Local imports use sibling files you have opened.

`--vue-preview` authorizes the broker to download Vue 3.5.13 from jsDelivr and check its SHA-256 digest. The preview uses this version regardless of the Playground’s version selector. Its JavaScript runs in a separate interpreter inside the renderer cell. It has its own DOM and no network, navigation or profile storage. The page and preview share only the editor source and the displayed result.

The Playground preview uses its own native editor and local component resolver. Its **SSR** switch changes the site setting. The general browser module loader is separate from this preview.

### Try built-in component imports

The [example travel app](tests/identity/app.kd) uses [two small components](tests/identity/components.kd). Mèo provides a limited set of named exports for bare package imports inside its renderer cell.

| Import | Supported calls |
| --- | --- |
| `react` | `createElement` and numeric `useState` in a function component |
| `react-dom/client` | `createRoot(element).render(h(Component))` |
| `vue` | `createApp`, `h`, numeric `ref` and mounting by ID |

Mount into an empty container. These APIs build a fixed tree of elements with text expressions, classes, IDs and click handlers. State changes update text while keeping accessibility references stable. The renderer can queue a bounded number of callbacks with `queueMicrotask` or `Promise.resolve().then`. These bare imports use Mèo’s built-in components and skip the upstream bundles. They lack JSX, template compilation, effects, routing and general reconciliation. A URL import always goes through the usual network policy.

## Blind-auth vault, encrypted profiles & decision receipts

Start Mèo with `--vault --vault-dir DIR` to enable the sealed `meo-vault` worker (`fs_rw` only, zero network/env/window/gpu/proc_exec). Use `--vault-bearer ORIGIN=FILE` (repeatable) to load HTTPS-only bearer tokens from files.

- **Blind credential isolation:** RFC 6265 cookies and bearer tokens flow strictly `meo-vault ↔ supervisor ↔ meo-net` and are wiped from supervisor scratch buffers immediately after each exchange. They never enter `meo-origin`, the DOM, recordings, `NetLog`, `ReceiptLog`, or MCP/9P outputs. Cross-origin redirects strictly strip vault credentials, and CORS/preflight/`ANONYMOUS_GET` requests suppress both `Cookie` and `Authorization`.
- **Encrypted profiles (`MEO3`):** When `--vault-dir` and `--profile FILE` are both supplied, Mèo seals and opens profile storage with `MEO3` AEAD using a persistent key stored inside the Landlock-scoped vault directory.
- **Visual speculative trials & branching:** In `--review` mode, the native Review UI includes a **Visual diff** toggle with side-by-side live vs. trial thumbnails, pixel-diff %, storage-delta chips, and a **Vault session** badge. Agents can branch both single-page and multi-page trials with `fork_trial`, capture annotated trial screenshots (`get_screenshot` with `trial_id` and `annotate: true`), and compare two trials directly with `compare_tabs`.
- **SHA-256 & ML-DSA-65 Decision Receipts:** Pass `--receipt FILE` to persist a tamper-evident SHA-256 hash-chained receipt log covering review approvals, rejections, redirects, advances, and direct POSTs. When `--vault` is enabled, `meo-vault` derives a deterministic FIPS 204 **ML-DSA-65** signing key from the vault key and signs every receipt head (`signature_alg`, `public_key`, `signature`). Inspect via `get_receipt` or `/receipt` over 9P, and offline-verify (optionally pinned to a key hash) with `--verify-receipt FILE [--pubkey-sha256 HEX]`.
- **Deterministic Session Traces, Replay & Counterfactual Diff:** Pass `--trace-out FILE` to persist sanitized action traces (query strings, fragments and userinfo stripped; failed/sensitive inputs redacted) with per-step Markdown SHA-256 hashes. Inspect via `get_trace` or `/trace` over 9P, replay under any active policy with `--replay-trace FILE`, and offline-compare two traces with `--diff-traces FILE_A FILE_B` (exits `0` when identical, `1` on divergence).
- **Multi-Agent Scoped Capability Leases:** The root controller can delegate bounded authority via `mint_lease` (`tab_id`, `read_only`, `max_actions`, `max_mutations`, `label`), inspect active leases without exposing tokens or hashes via `list_leases`, and revoke via `revoke_lease`. Sub-agents pass `X-Meo-Lease` or `Authorization: Bearer` tokens and cannot switch tabs, amplify mutation authority, manage leases, or call `/shutdown`.
- **Concurrent MCP & Live SSE Streaming:** The MCP HTTP listener serves up to 4 concurrent clients and exposes `GET /events` (`text/event-stream`) for real-time activity notifications.
- **Policy Budgets:** Enforce hard per-session caps with `--max-actions N` and `--max-mutations N` while keeping read-only audit tools (`get_policy`, `get_receipt`, `get_trace`) accessible.
- **Transport velocity:** `netbroker` pools up to 4 HTTP/1.1 keep-alive connections (with single fresh-connection retry on stale write/EOF/RST), the supervisor maintains a 4 MiB origin-partitioned static subresource cache honoring `Cache-Control: no-store`/`private`/`no-cache` plus `ETag` / `If-None-Match` (`304 Not Modified`) revalidation (bypassed for offline/vault/cert pages), and consecutive same-origin stylesheets/images load in parallel via `ASSET_PAIR` without reordering past `<script>`.

## Use Factotum with a test site

For a site that requests a TLS client certificate, keep the P-256 private key in a separate Kuda Factotum service. Give Mèo the service's local socket, the key name and a matching public leaf certificate in DER format. Bind the identity to one HTTPS origin, including a nonstandard port if needed. Omit the trailing slash from `--client-origin`.

```sh
./dist/meo --factotum /path/to/factotum.sock \
  --client-origin https://account.example \
  --client-cert /path/to/client.der --client-key meo-login \
  --allow-origin account.example --dump https://account.example/
```

On Windows, give `--factotum` an absolute path on a local drive and use a Windows version with Unix socket support. For a Windows test service bound to IPv4 loopback, opt in to both web and local access. Replace the example paths and port with those of your service.

```powershell
.\meo.exe --desktop-web --allow-local --allow-origin localhost --client-origin https://localhost:8443 --factotum C:\meo-test\service.sock --client-key meo-login --client-cert client.der --ca-file roots.pem --dump https://localhost:8443/
```

The Windows supervisor connects directly to 127.0.0.1 only for an approved client origin named `localhost` or `127.0.0.1` with the configured port. It handles mutual TLS for that connection. The network cell decodes the HTTP response and rejects redirects. Its AppContainer retains the `internetClient` grant. Other sites use the network cell for the connection and TLS.

The supervisor asks Factotum to sign the TLS handshake for the configured host and port. The private key stays in Factotum. Agent tools cannot choose a key or submit a digest. Authentication fails if the server skips the certificate request or the signing service is unavailable. Mèo stops at redirects on authenticated requests.

An agent can still navigate as this identity and read the returned page. Limit access with `--allow-origin` and use a test account. Mèo rejects credentials in URL authorities and discards password values. It also blocks inputs marked for passwords, one-time codes, card numbers or card security codes with `autocomplete`. A trial can keep hidden inputs from the original HTML for a reviewed same-origin POST. Their values stay out of form inspection and the script-visible DOM. This does not protect secrets displayed in page text, ordinary fields or URLs. Keep passwords out of agent prompts and browser arguments.

## How it works

- A Kuda worker parses HTML and CSS, lays out the document, runs a limited set of scripts and returns a display list and accessibility tree. The cat on the start page is inline SVG rendered by the same engine as fetched pages.
- The supervisor validates the list, caches glyph masks from TrueType outlines and records the page and browser controls as clipped shapes. Vulkan and Metal use tiled commands. OpenGL draws indexed triangles with alpha blending. Mèo requests pixels for screenshots and the 9P image file. Ordinary window presentation stays on the graphics device.
- Each tab keeps a renderer in a Kuda cell. The supervisor and workers exchange framed messages over pipes. Linux also supports a shared display list and checks the seals of the renderer (`io` pipes only), network worker (`net` + `io`), and vault (`fs_rw` + `rand` + `io`). Opt-in `--vault` enables blind cookies, bearer tokens and `MEO3` AEAD profile encryption; without `--vault`, browsing stays stateless.
- Formally verified protocol invariants: `kuda verify protocol` checks 29 SMT-proved invariants across SSRF/CIDR/IPv6-edge parsing, CORS mode gating, vault & `If-None-Match` header suppression, HTTPS redirect non-downgrade, redirect body stripping, review-apply authorization, policy action/mutation budgets, multi-agent lease attenuation, replay read-only safety, display-list bounds, and WebMap transitions.
- On macOS and Windows, the supervisor compares each worker with the image embedded at build time before launching it by path. Keep the installation directory trusted because these are separate operations. macOS uses a deny-by-default sandbox. Windows starts a fresh AppContainer with a one-process job. These cells lack the Linux CPU and file descriptor limits.
- The network worker checks redirects and connects to the IPv4 address it checked against policy. The supervisor reads `/etc/resolv.conf` and looks for trust roots at `/etc/ssl/certs/ca-certificates.crt` on Linux or `/etc/ssl/cert.pem` on macOS.

## Current limits

Mèo is experimental. Use it with test content and keep sensitive accounts out of it. It supports a subset of HTML, CSS, SVG and JavaScript. Many modern sites need features it lacks. Navigation is synchronous, history reloads documents, and each listener handles one connection at a time. The 9P interface supports the file operations above.

The page is 1264 × 640 inside a 1264 × 768 workspace. Opening Page lens changes the page to 960 × 640. Page screenshots use the current width. The Metal window scales that workspace on resize. Linux reuses its Vulkan device, surface and swapchain across frames. Mèo supports four tabs, 24 history entries per tab and 24 saved pages per session. Keyboard support is limited, especially for non-US layouts and input methods. Scroll with the arrow keys, Page Up, Page Down, Home, End or the scrollbar.

## Verify and package

On Linux the Kuda build driver compiles all four commands, checks their worker seals, runs the library tests and protocol verifier, and exercises the browser through real process boundaries.

```sh
"$KUDA_BIN" run build.kd -- check
```

Run just the unit tests with `"$KUDA_BIN" run build.kd -- test-libraries`. Both this command and `check` start a fresh Linux cell for each renderer test, including tests with inline JavaScript. The graphics tests in `device` link the host GPU loader and run separately. They do not execute JavaScript.

The isolation check confirms that the supervisor rejects a modified renderer. The demo checks both denied and permitted input. The workspace test operates two tabs and compares the MCP image with `dist/viewport.png`. It also produces `dist/workspace.png`, the full window with Activity open.

For the optional live check, allow loopback sockets. The Kuda client starts Mèo on two ephemeral ports, compares MCP and 9P images before and after a tab switch, then shuts down its own browser. The second command uses a hidden Vulkan surface. On Linux and macOS the third starts a temporary Factotum service and a mutual TLS server, then checks the agent responses for credential values.

```sh
"$KUDA_BIN" run tests/live.kd
"$KUDA_BIN" run tests/live.kd -- --window
"$KUDA_BIN" run tests/identity
"$KUDA_BIN" run tests/frontier.kd
```

To run the same identity check on Windows, cross-compile the test after building the desktop apps. Put `login.exe` next to the three Windows executables in a short, private path on a local drive. Start `.\login.exe` from that directory. It checks that Mèo refuses local navigation without permission, then authenticates to a disposable test site and checks what the agent sees.

```sh
"$KUDA_BIN" build --platform=windows/amd64 -o dist/login.exe tests/identity
```

Run `"$KUDA_BIN" run build.kd -- test-gpu` after a Linux build to compare Vulkan page and window captures with software captures of three built-in pages. A Vulkan software driver such as llvmpipe can run this check on a CPU-only host.

### Run the browser end to end on each OS

On the Linux build host, create three self-contained test archives.

```sh
"$KUDA_BIN" run build.kd -- e2e
```

1. Copy the matching archive from `dist/` to the target computer and extract it in a private, writable directory. Use a short path such as `C:\meo` on a local Windows drive so the Factotum socket path fits.
2. Open a terminal in the extracted folder. Allow loopback connections and use a session with access to the graphics driver. No external site or account is needed.
3. Run the command below. A successful run prints `MEO_E2E_OK` and exits with status zero.

| Archive | Run | Graphics |
| --- | --- | --- |
| `meo-e2e-linux-amd64.tar` | `./e2e` | Headless Vulkan. Set `KUDA_VULKAN_DEVICE=gpu` to require hardware. |
| `meo-e2e-darwin-arm64.tar` | `./e2e` | Metal |
| `meo-e2e-windows-amd64.tar` | `.\e2e.exe` | OpenGL |

The runner checks terminal output, permission defaults, script evaluation and three window captures from the shipping browser. It compares Vulkan and Metal PNGs byte for byte with the software renderer. OpenGL can round blended edges differently. Its test permits a difference of at most 2 out of 255 in at most 3% of RGB channels. Inspect `native.png` and `reference.png` for the last comparison.

A separate test executable runs the browser event loop with input from a Kuda cell. It rejects a proposal, chooses a different trial from the recommendation and confirms it. It also types, clicks, searches Elements, scrolls Reader, saves a page, traverses history and checks that tabs retain their state. The test saves `review.png`, `signal.png`, `guide.png` and `mars.png`. Input enters after the OS translates physical events. This exercises hidden windows and leaves the test input source out of the shipping browser.

The live clients type through 9P, click through MCP and compare the two views of the same tab. They also check the four-tab limit and recovery after a tab closes. A disposable Factotum service authenticates 11 HTTPS requests during startup and two more when the user joins a trip. The runner gets control references from the accessibility tree, types a name and joins the trip. It checks the JSON itinerary, two independent component counters, the new party size, filtered availability and a Shimu receipt. It submits a multipart POST and checks the sanitized reply. Separate sessions verify that an agent can submit an ordinary URL-encoded POST only with explicit permission for that origin. A second session loads the departures board over mutual TLS and submits three managed forms. The runner checks the computed totals, retained note and three painted rows in `departures.png`. It also checks the external theme, PNG, JPEG, both WebP formats and the confirmation color in `app.png`. The test checks that page text, accessibility and policy replies omit the test password and cookie value, key name and socket path.

### Exercise production JavaScript bundles

In an extracted test directory, download these six published scripts and two npm package records. The test checks the scripts against pinned SHA-256 digests before serving them. On Windows, use `curl.exe` and run `.\e2e.exe --bundles`.

```sh
curl -fsSL https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js -o react.production.min.js
curl -fsSL https://cdn.jsdelivr.net/npm/react-dom@18.3.1/umd/react-dom.production.min.js -o react-dom.production.min.js
curl -fsSL https://cdn.jsdelivr.net/npm/react-paginate@8.3.0/dist/react-paginate.js -o react-paginate@8.3.0.js
curl -fsSL https://cdn.jsdelivr.net/npm/vue@2.7.16/dist/vue.runtime.min.js -o vue.runtime.min.js
curl -fsSL https://cdn.jsdelivr.net/npm/vue@3.5.13/dist/vue.runtime.global.prod.js -o vue.runtime.global.prod.js
curl -fsSL https://cdn.jsdelivr.net/npm/vuejs-paginate@2.1.0/dist/index.js -o vuejs-paginate@2.1.0.js
curl -fsSL https://registry.npmjs.org/react/18.3.1 -o react.json
curl -fsSL https://registry.npmjs.org/vue/2.7.16 -o vue.json
./e2e --bundles
```

The [package readers](tests/identity/bundles.kd) run on a local HTTPS origin with a disposable Factotum identity. Each reader loads its scripts through the network cell. The script fetches both records and mounts the component. The test follows **Next** and **Back** five times through the accessibility tree and checks the description and file count after every click. The runner checks that the highlight moved to page two in the three GPU captures, `react.png`, `vue3.png` and `vue.png`. Look for `MEO_BUNDLES_OK`.

The [hosted app check](#test-live-https-browsing) uses the sites’ own HTML, styles and scripts.

### Run all eight suites

After staging the pinned bundles, run `./e2e --all` in the extracted test directory. On Windows use `.\e2e.exe --all --dns 1.1.1.1 --ca-file .\roots.pem` with your trusted DNS resolver and CA bundle. The Kuda driver runs each suite in a separate process and prints a combined count. It needs network access for the live sites. Run `./e2e --fonts` alone to check installed glyphs offline. It verifies that regular and bold text produce nonempty masks, including joined Arabic and East Asian characters.

### Verify a physical Linux console

The Linux test archive includes a separate interactive check. Extract it on a machine with a supported Vulkan display, switch to a foreground virtual console and choose the event node for a relative mouse with a wheel.

```sh
KUDA_VULKAN_DEVICE=gpu KUDA_MOUSE_DEVICE=/dev/input/event7 ./console --physical
```

Follow the instructions in the bottom bar within 90 seconds. Move the pointer, click Reader, scroll down over the page, then drag the page scrollbar to the bottom and release. This mode opens a visible display and uses the configured input device. It never starts the simulated mouse. `MEO_DIRECT_INPUT_OK` means the program observed the input sequence and Vulkan accepted the frames. Confirm the image on the monitor as well. The automated tests do not establish physical scanout.

### Test live HTTPS browsing

Run these optional checks in the extracted test directory. Use a trusted DNS resolver and CA bundle on Windows just as you would for the browser.

```sh
./e2e --tasks
./e2e --agents
./e2e --hosted
./e2e --browse
./e2e --web
```

```powershell
.\e2e.exe --tasks --dns 1.1.1.1 --ca-file .\roots.pem
.\e2e.exe --agents --dns 1.1.1.1 --ca-file .\roots.pem
.\e2e.exe --hosted --dns 1.1.1.1 --ca-file .\roots.pem
.\e2e.exe --browse --dns 1.1.1.1 --ca-file .\roots.pem
.\e2e.exe --web --dns 1.1.1.1 --ca-file .\roots.pem
```

**Five opt-in checks send live POSTs.** Run these separately from `--all`. A test-only input cell simulates confirmation. The test checks each POST destination and encoded body before sending. The shipping browser only accepts native window input for approval.

- `./e2e --fractions` checks that the shipping browser blocks invalid proposals. The test browser runs the [two calculations](#correct-a-form-and-use-its-answer-on-the-next-page) in a single 16-step trial. It checks two validation failures, two separate POST reviews, the intermediate result and the final answer after adoption. Look for `MEO_FRACTIONS_OK`.
- `./e2e --percentages` uses the same control discovery on GIGAcalculator. The client identifies the selected radio button, corrects an out-of-range value, uses the first answer in a second calculation and checks for 20% after adopting the page. Look for `MEO_PERCENTAGES_OK`.
- `./e2e --forecast` checks that the shipping browser refuses headless approval. A separate MCP client cell finds the Storm Prediction Center's ZIP form. The test cancels once, sends only `inputstring=10001` to the forecast service and follows a 302 to New York. It finds the next form, submits a GET for ZIP 02108, follows a second 302 and adopts Boston's text forecast on page four. A change to any expected destination stops the test. Look for `MEO_FORECAST_OK`.
- `./e2e --review` follows a 301, inspects three Wikipedia pages in one trial, adopts the last page and completes a six-step SQLite search. It cancels one DuckDuckGo proposal, sends the fixed query `Kuda programming language` once and requires result links. Look for `MEO_REVIEW_OK`.
- `./e2e --redirects` uses a local form at the reserved origin `forms.test`. It adds and removes choices in a multi-select, cancels once, then posts a fixed `json` search to SQLite without the hidden field and adopts the results. A separate POST to HTTPBingo with `q=json` receives a 307. The test approves resending those bytes, then confirms a bodyless GET after a 302. Look for `MEO_REDIRECTS_OK`.

On Windows run `.\e2e.exe --forecast --dns 1.1.1.1 --ca-file .\roots.pem`. Replace `--forecast` with `--fractions`, `--percentages`, `--review` or `--redirects` for the other checks.

The `--tasks` check finds controls by role and accessible name with direct agent evaluation off. Each site runs its own JavaScript in the renderer cell.

- [RapidTables](https://www.rapidtables.com/convert/temperature/celsius-to-fahrenheit.html) converts temperatures in both directions and changes the sign of the input.
- [Requests](https://requests.readthedocs.io/en/latest/search/) and [Python](https://docs.python.org/3/search.html) search for `timeout` and `itertools.batched`. The agent follows a generated result and checks the URL and article text.
- [Epoch Converter](https://www.epochconverter.com/) converts timestamps in seconds and milliseconds. The agent checks the UTC date and time for each.
- [WebAIM](https://webaim.org/resources/contrastchecker/) calculates the contrast of black text on black and white backgrounds. The agent tabs out of each field and checks the ratio and accessibility ratings.
- [URL Encoder](https://www.urlencoder.org/) encodes three strings in live mode. The agent checks the mixed-language input and percent-encoded UTF-8 output in the page text and accessibility tree.
- [Character Count Online](https://www.charactercountonline.com/) recalculates characters, words and spaces. The agent compares a second phrase in an offline replay, closes it and verifies that a queued edit and screenshot for the closed tab fail.

The runner also compares three foreground colors on WebAIM, previews a docs.rs search without sending it and compares three multilingual edits on Character Count Online. It checks that a pending proposal leaves the live tab unchanged. The previews are `trial-colors.png`, `trial-search.png` and `trial-counter.png`.

A successful run prints `MEO_TASKS_OK` and saves the previews alongside `task-temperature.png`, `task-timeouts.png`, `task-itertools.png`, `task-epoch.png`, `task-contrast.png`, `task-encoder.png` and `task-count.png`.

The `--agents` check searches docs.rs, HN Search and Wikipedia through MCP with direct evaluation off. It selects Tiếng Việt, searches for Mèo, reads through the article footer and scrolls to a heading.

A separate session on example.com uses `eval_module` to fetch a public Hacker News item from Firebase, run a read-only Countries GraphQL query with a JSON preflight, dynamically import clsx, edit Unicode text with Monaco’s piece-tree buffer, transpile TypeScript with Sucrase and render a component to escaped HTML with Preact’s server renderer. It exercises the text buffer and transpiler only. The full Monaco widget, the TypeScript language service and an external SSR server are outside this check. The same session verifies that an offline replay keeps storage separate, runs timers and rejects navigation, same-origin fetches, paired fetches and cross-origin fetches. A successful run prints `MEO_AGENTS_OK` and saves three captures (`agent-docs.png`, `agent-search.png`, `agent-wiki.png`).

The `--hosted` check opens [HN Search](https://hn.algolia.com/) and [Vue SFC Playground](https://play.vuejs.org/) with agent script evaluation disabled. It requires a script of at least 2 MiB on HN Search and 5 MiB on Vue Playground. It checks **Help** and **About** without a cross-origin grant, then checks live search results and article links with the grant. Mèo refuses to replay **About** when the page loads with stored preferences. With a fresh session, the test opens **About** directly, replays the React bundle offline and compares the text in both tabs.

The Playground test creates and imports a component, exercises props and events, edits the child, recovers from a syntax error and checks reactive input, computed values, undo, redo and the output tabs. It also switches **SSR** on and **AutoSave** off. Look for `MEO_HOSTED_OK` and inspect `about.png`, `hn-replay.png`, `hn-search.png` and `toggle.png`.

The `--browse` check searches [docs.rs](https://docs.rs/) for `serde`, follows the result and verifies the documentation. It then opens [Mèo on GitHub](https://github.com/odvcencio/meo), clicks **Skip to content** and jumps to the README heading. On [Alpine](https://alpinejs.dev/start-here), the check opens and closes the site navigation and verifies two updates to a bound counter. On [HN Search](https://hn.algolia.com/), a separate session uses `--allow-script` to fetch two live stories, check the titles and verify storage across tabs. The check exercises the public JSON API independently of the site's bundled search UI. It saves `serde.png`, `github.png`, `alpine.png` and `stories.png` and prints `MEO_BROWSE_OK`.

The offline suite checks storage across browser restarts. It also checks that closing the source tab keeps its replay offline and that a Factotum page refuses replay. On Linux and macOS a loopback server waits for two requests before sending either reply. Windows AppContainer blocks that loopback test.

With `--web`, the shipping browser opens [Go documentation](https://go.dev/doc/) through MCP. The test checks the Markdown and accessibility tree, then verifies that the host allowlist blocks a second site and the original tab stays active. In a separate session, an input cell types the address of [IANA](https://www.iana.org/), confirms the reviewed **Root Zone Management** URL, opens Reader, scrolls the page and goes back. It opens [Hacker News](https://news.ycombinator.com/) in another tab, switches tabs and closes the second one. It confirms an offline collapse of a [comment thread](https://news.ycombinator.com/item?id=1), reloads and toggles the thread with the site's own script. It opens [SQLite](https://www.sqlite.org/index.html), clicks Search, types `json` after the page timer moves focus, closes and reopens the search box, then submits the form and checks the results.

The input cell also clicks **Replay offline** on the Hacker News thread, collapses the comment in the replay and verifies the original stays expanded after closing the replay. A successful run prints `MEO_WEB_OK` and writes `docs.png`, `iana.png`, `root.png`, `news.png`, `thread.png`, `collapsed.png`, `search.png` and `results.png`. It checks URLs, page content, visible headline links and the header and text pixels in the Go and Hacker News captures. Site changes or network failures can fail this test. Run `e2e` without arguments for the offline checks.

### Emulate a Linux console with Kuda cells

```sh
"$KUDA_BIN" run build.kd -- test-console
```

One sealed cell supplies Linux mouse packets and checks the cursor on a virtual monitor. A second cell renders `about:guide`. Mèo uses the console mouse decoder to select Reader, scroll with the wheel, drag the scrollbar and move the cursor to the lower right edge. The supervisor captures the 1280 × 800 Vulkan image just before presentation. It compares every RGB pixel with the software renderer, including the black margins around the 1264 × 768 workspace.

Look for `MEO_CONSOLE_EMULATED_OK` and inspect `dist/console-0.png` through `dist/console-7.png`. The test needs Linux cells and a Vulkan driver with `VK_EXT_headless_surface` and swapchain transfer support in both directions. It works with llvmpipe. It never opens a physical mouse or monitor. A foreground console with a real mouse and a `VK_KHR_display` plane is still needed to check device access and physical scanout.

### Verify a specific GPU

Use the exact Vulkan device name. The hardware test runs the cell emulator, compares three pages and workspaces with the reference renderer, checks cursor pixels using synthetic events and presents 64 additional frames on a hidden surface.

```sh
KUDA_VULKAN_DEVICE='gpu:Microsoft Direct3D12 (NVIDIA GeForce RTX 5070 Ti)' "$KUDA_BIN" run build.kd -- test-hardware
```

Run `"$KUDA_BIN" run build.kd -- package` for the Linux checks, graphics comparisons and all three archives. The Kuda packager reads each archive back with `std.tar`, compares every executable with the build output and prints a SHA-256 checksum. Cross-compilation alone does not exercise the target computer's graphics driver.
