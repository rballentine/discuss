# /discuss client: ChatGPT Work (web and desktop) and Codex inline

Read with SKILL.md; everything there still applies.

Render the shared page with the ChatGPT settings below. A web-started discussion
accepted replies in both ChatGPT clients on 2026-11-03. For a desktop-started
conversation, verify file delivery and Send separately. If the inline card is
missing, check whether the chat can resolve the generated HTML before retrying.
A successful local render alone does not verify delivery. In one desktop-started
Work chat the Windows file reference produced no card, and a separate HTML code
preview rejected even a plain ping with "The thread is unavailable". If you see
this combination, stop retrying that preview. The verified workaround is to
start a new Work conversation on the web and run the skill there. The user can
then continue that same discussion in the desktop app.

In a Codex task, use inline only on request or when live interaction is verified
in that client. Use the Codex browser page if its preview behaves like an image.

- Store `<slug>.json` in the thread's visualization directory supplied in the
  environment, or a durable task-owned output directory. Use a unique slug in
  this chat. Do not put private discussion state into git.
- Use `who: "codex"` for your answers (`claude` remains valid for old history).
  Render `python <skill>/render.py STATE.json ROUND.html --client codex`.
  In ChatGPT, add `--assistant ChatGPT` to label the Send button correctly.
  Use a new output filename for each round, e.g. `<slug>-r2.html`, keeping the
  JSON file as the current source of truth.
- Keep the renderer's shared fonts, cards and controls. It scopes the original
  stylesheet to `#discuss-root` and prefixes its variables with `--discuss-`.
  Do not restore bare `--muted` or `--accent`: the inline host uses those names
  for fills, which can make discussion text unreadable. Change the shared design
  in `page.html`; reserve `codex.css` for inline-only adjustments.
- Display the HTML in the final response with the native inline reference:
  `visualize{"path":"/absolute/thread/path/<slug>-r2.html"}`.
  A file tab or ordinary browser does not supply the Codex send bridge.
  A saved Page embed is a different surface and does not establish direct Send
  support. Do not replace inline Send with a save-then-read workflow unless the
  user explicitly chooses it.
- **Send to Codex** calls `window.openai.sendFollowUpMessage({prompt, title})`.
  It opens the host's confirmation. A resolved promise does not prove delivery,
  so replies remain drafts and resendable. Each send includes the current replies;
  reconcile repeated sends against the latest state, without executing an accepted
  action twice. For an old-round reply, retain newer answers and decisions, merge
  only new user intent, and ask only if it conflicts with a later decision.
- Answers appear in a **new inline page in the next response**. Old pages do not
  refresh. Do not use Artifact tools, comment watches, or scheduled polling here.
- Drafts use `window.openai.widgetState` / `setWidgetState` in `privateContent`,
  keyed by slug and round. No draft is implicitly sent as model context. State
  snapshots stay below 16 KiB; larger drafts remain in the open view with a copy
  warning. Sends carry the full text, without Claude's 4 KB comment/store path.
- If the bridge is unavailable or rejects a send, **Copy replies** exposes the
  exact text to paste into this chat. Never claim a send or persistence succeeded
  just because HTML rendered. Validate the host handoff with a real user send;
  browser tests with a mock bridge verify only the page's side of the contract.

The installed `visualize` skill documents this bridge and inline reference.
On CLI clients without the inline host, provide the rendered page with Copy
replies as the fallback. SKILL.md's rules still govern answering each point.
