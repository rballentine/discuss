# /discuss client: Codex

Read with SKILL.md; everything there still applies. A Codex desktop task uses the
browser page. The native reply form is only for when the user asks for it, and the inline page
(see [chatgpt.md](chatgpt.md)) only on request or when live interaction is verified.

## Browser discussion page

1. Save the usual JSON state in the task's durable visualization/output directory,
   outside git. Use `who: "codex"` for answers. Obtain the actual current chat UUID
   from the task context/tool metadata; never guess a target or use a title match.
2. Confirm `codex queue --help` is available. Start this temporary local server in
   a retained terminal session:
   `python <skill>/serve.py STATE.json --thread CHAT_UUID`.
   It binds only to `127.0.0.1`, prints its URL, and records `browser_url` and
   `thread_id` in the state. Reuse a running server for that discussion; do not
   register a scheduled task, deploy anything, or start a competing agent session.
3. Open that HTTP URL with the browser tools or `open_in_codex`, and return a
   clickable URL. Keep a user-facing browser tab as a deliverable. The actual
   browser page supplies all reply boxes and the Send button.
   Do not substitute an inline visualization or raw `file:` preview.
   A pasted image is saved as `<slug>-images/<name>` next to the state; a reply
   names it `![image](/images/<name>)`.
4. **Send** stores a submission in `<slug>-replies/<UUID>.json` next to the state,
   then uses the documented `codex queue --thread UUID --message TEXT` command
   to queue one short Markdown link, `/discuss · replies to round N`, into this
   chat. The linked receipt carries the full replies and state path; keep paths,
   UUIDs and procedural instructions out of the visible message. This avoids Windows' command-length
   limit for long replies. The target is fixed at server launch. No shell command
   is assembled from reply text. "Queued" is acceptance by the queue, not proof
   that the agent has answered. Test only with an unmistakably assistant-generated
   transport probe, never a fabricated user approval.
5. An incoming `[/discuss ...]` message may be a Markdown link to a local
   submission JSON instead of carrying its full text. Read the link target's
   `text` field and load the JSON at its `state` path (older messages name the
   state directly in the message). Process each submission only once: append its UUID to the state's
   `processed_submissions` when completing the round. For a synthetic transport
   probe, acknowledge the transport only; do not treat it as a user's decision.
6. **Answer on the same page:** append user/assistant entries and outcomes, advance
   `round`, preserve `browser_url`/`thread_id`, and replace the same JSON atomically
   (write a sibling temporary file, then `Path.replace`). The server renders the
   current JSON on each load, so no separate render command is needed. The browser
   polls its local version and refreshes once a newer round exists and no edits
   remain unsent. The terminal server must remain running while the user uses it;
   stop that owned process when the discussion is finished or the user asks.

The server rejects cross-origin submissions and serves only this discussion, not
a directory of files. Delivery failures leave drafts and saved submissions intact.
Unknown delivery outcomes are not automatically retried; inspect the chat before
requeuing. Copy replies remains a fallback. If the CLI cannot reach the current
desktop chat, say so; do not silently replace the requested browser workflow.

Verification: `python -m unittest discover -s <skill> -p "test_*.py"`:
`test_serve.py` covers endpoint boundaries,
idempotency, uncertain delivery, and long replies; `test_render.py` renders every
client from the shared page, so a fix for one can't silently break another.
Browser tests must additionally exercise actual text entry, Send, and round refresh.
The [official CLI reference](https://learn.chatgpt.com/docs/cli/reference#codex-queue)
documents the queue command.

## Native reply form (only if requested)

Use `functions.request_user_input_async` when available. Each `questions` entry
has a `title` containing the point number, title, and your current position, and
`options` from the point's choices (see the state format in SKILL.md). The user can also type their own reply. Include only open points, and keep the questions concise. For a long list,
present a few related points at a time; preserve their original numbers. Do not
use the Plan-only `request_user_input` tool in Default mode.

Save the usual JSON state in the task's visualization/output directory. Native
replies need no `[/discuss]` prefix: map them to the numbers in the pending form,
append them to the state, do accepted work, and answer each point. Show the next
round's answers in chat and open a fresh form for anything still requiring input.
Never treat a preselected option or lack of a reply as agreement. Do not repeatedly
reissue a form while its answers are pending. If the tool is unavailable, use
numbered chat replies and say so rather than promising an interactive page.

**Observed limitation (2026-10-22):** in Codex desktop the inline HTML discussion
rendered but could not be clicked or typed into. The page's browser
tests used a mock host and did not establish live chat interactivity. Opening the
raw HTML with `open_in_codex` also does not supply the visualization host bridge.
Do not say "use the form directly below" based only on rendering or mock tests.
