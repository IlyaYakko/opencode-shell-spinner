# OpenCode TUI — thin shell-wait spinner in the session tab

A small patch for [OpenCode](https://github.com/anomalyco/opencode) that keeps a subtle spinner on a
session tab while the model is not busy but a long-running shell command is still executing.

Normally the busy spinner disappears as soon as the model stops streaming, even when the turn is
waiting on a shell command (`↓ 1 shell`). From the tab strip it is impossible to tell whether another
session is idle or still waiting on a long shell step. This patch adds a separate, lighter indicator
for that state, so you can see at a glance that a session is fine and still doing work without
switching to it.

## Before / after

Real terminal recordings (Alacritty, wide 100-column window). In both clips the model is idle in
`Long test` while a real `sleep 600` shell is still running inside that session (started more than
60 s ago at the recorded moment), and we are looking at the `New session` screen.

**Before the patch — nothing on the `Long test` tab: is it still working?**

![Before: no indicator on the Long test tab](screenshot-before.gif)

**After the patch — the thin shell-wait spinner `◜` appears in the `Long test` tab: now you can see
it's working.**

![After: thin shell-wait spinner in the Long test tab](screenshot-after.gif)

## Demo (real screen capture, animating)

Tab strip: `Long test` shows the thin `◜◝◞◟` shell-wait spinner (240 ms), `Server busy` is busy
(regular spinner), `Test notes` is finished but unread (purple dot).

![Shell-wait spinner demo](shell-spinner.gif)

**Inside `Long test` — the running `sleep 600` shell row, the `↓ 1 shell` footer, and the mini
spinner in the selected tab (animating):**

![Session with shell row and shell-wait spinner](screenshot-session.gif)

The captures use a scratch database with made-up demo sessions in a neutral `/demo-project`
directory; `Long test` has a real running `sleep 600` shell and the busy session has pending input.
(The single-row tab strip is the default layout; the demo config only sets `tabs.rows: 1` from the
separate, optional `tabs.rows` patch so the wrap feature stays off while showing this patch.)

## What it changes

- `packages/tui/src/context/session-tabs.tsx`: the per-tab status gains `shellWait` — the session is
  not `busy`, has no active `attention` (permission/question) and is not `unread`, and has a
  `running` shell in its session family at the same location that started at least 60 s ago
  (`shell.time.started`, checked on a 1 s tick). The clock is only read when such a shell exists, so
  idle tabs without shells do not subscribe to the tick. The 60 s delay avoids flashing for quick
  commands; attention/unread keep their own indicator priority.
- `packages/tui/src/component/session-tabs.tsx`: `TabIndicator` shows a thinner mini spinner
  `◜◝◞◟` (240 ms) in the same tab indicator cell while `shellWait`, tinted with the active accent
  color. The regular `⠋…` spinner for busy sessions is unchanged; when the model becomes busy again
  the regular spinner takes over. A shared `shellWaitActive()` guard keeps the accent color from
  overriding attention/error/unread colors.
- Tests: `packages/tui/test/component/session-tabs-status.test.tsx` covers the `shellWait` state and
  its priority against busy/attention/unread; `packages/tui/test/context/session-tabs.test.tsx`
  covers the 60 s grace period, the running shell in the session family, and exited shells.

## Behavior

| State | Tab indicator |
|---|---|
| Model busy (running turn / pending work) | regular spinner (unchanged) |
| Attention (permission/question) or unread | `!`/`?` or unread dot (unchanged) |
| Not busy, no attention/unread, running shell started ≥ 60 s ago | thin `◜◝◞◟` spinner (240 ms), accent color |
| Not busy, no shell | normal idle tab |

No change to session `busy`/`idle` semantics: a session with a background shell still counts as
idle. See the upstream discussion in
[anomalyco/opencode#74548](https://github.com/anomalyco/opencode/issues/74548) (and #51810 / #62505).

## Patches

- `shell-spinner-v2.5.0.patch` — standalone diff against tag `v2.5.0` (also applies on top of the
  `tabs.rows` patch)
- `shell-spinner-dev.patch` — standalone diff against `dev`

```sh
git clone https://github.com/anomalyco/opencode && cd opencode
git checkout v2.5.0            # or: git checkout dev
git apply /path/to/shell-spinner-v2.5.0.patch   # or shell-spinner-dev.patch
bun install
cd packages/cli
bun run script/build.ts --single --skip-web-ui
# the built binary is written under packages/cli (e.g. packages/cli/dist/...)
cd ../..
cd packages/tui
bun test test/component/session-tabs-status.test.tsx test/context/session-tabs.test.tsx
```

## License

`LICENSE` is the MIT license from upstream OpenCode (© 2025 opencode); the patch and this demo are
provided under the same terms.
