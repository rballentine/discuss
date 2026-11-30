# /discuss client: Claude Artifact page

Read with SKILL.md; everything there still applies.

## Claude Artifact tools

The steps in SKILL.md name the `Artifact`, `ArtifactComments` and `ArtifactData`
tools. A session that has the artifacts connector instead (as claude.ai cloud
sessions do) does the same jobs with the connector's tools:

| Job | Artifact tools | Artifacts connector |
| --- | --- | --- |
| First publish | `Artifact` with `capabilities` | `publish_files` (the page as `index.html`, with `title` and `icon`), then `declare_capabilities` with `{"comments": {}, "db": {}, "assets": {}}` and the publish's `version` as `base_version`: a publish can't carry capabilities |
| Republish | `Artifact` on the same file | `publish_files` with `slug` and the last `version` as `base_version`; the declaration carries over |
| Check the watch | `ArtifactComments` `watch` | `watch` with the `slug` |
| Read a round | `ArtifactData` `get` | `db_get` with path `rounds/<id>` |
| Read an image | not established; if your tools can't, say so on the point | `read_asset` with the `slug` and the `<id>` from the mark |
| Close the threads | `ArtifactComments` `reply`, `resolve` | `reply_comment`, `resolve_comment` |
| Recover the state | `Artifact` `read` | `read_artifact` |

Two differences seen with the connector:

- The publish result and `watch` can report `not_armed` (`no_address`) while
  Send still reaches the session. Tell the user to press Send, and offer Copy
  replies only if no round arrives.
- `read_comments` may not list the page's threads, and `reply_comment` and
  `resolve_comment` then answer `not found`. Skip step 4 of "Answer a round" in SKILL.md
  and don't mention it: the open threads are harmless, and the chat tally is
  the whole report.

## Claude Artifact limits

- The comment is what the session's chat shows, so every send is saved to the
  page's store (`rounds/r<N>-<id>`) and the comment only names the document; the
  store keeps every send. Only if the store write fails does the comment carry
  the replies, and a comment carries at most 4 KB.
- Unsent and sent replies and closes, new points and collapsed cards live in the user's
  browser storage, keyed by slug and round, so a new round starts clean.
- Only the page's editors can send to Claude. Anyone else can use
  **Copy replies**.
- Claude's app refuses a Send when it isn't sure the press was meant for the
  page: focus came straight from its message box, or a permission or question
  card is waiting in a session. It shows "Not sent to Claude", and the page
  says what to do: answer the card, click once on the conversation, wait 6
  seconds, Send again. The session is fine; nothing needs republishing.
- A page published before images existed can't take them until `assets` is added
  to its declaration: read it, add `assets`, and declare before republishing.
- `read_asset` serves only an artifact the user owns that nobody else has written
  to, so an image can become unreadable once someone else has sent from a shared page.
