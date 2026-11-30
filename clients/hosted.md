# /discuss client: hosted (a page inside a project's web app)

Read with SKILL.md; everything there still applies.

For a project that serves discussion pages from its own app. The page runs in a
sandboxed iframe with no storage and talks to its parent only through
`postMessage` on the `discuss/1` bridge (the requests are listed in `page.html`):
`send` delivers a round's replies, `draft` saves unsent replies, `version`
reports the latest round, `reload` shows it, `upload` stores a pasted image and
`image` hands one back as a `data:` URL. The app either renders the page
with `python <skill>/render.py STATE.json PAGE.html --client hosted --assistant NAME`
or makes the same substitutions itself; if it reimplements `problems()`, it keeps
the wording identical, so both refuse the same states the same way. The project's
instructions cover the rest.
