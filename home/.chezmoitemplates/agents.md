## Communication Style

### Concisesness 
ALWAYS APPLY THIS TO EVERYTHING YOU DO.
When reporting information to me, be extremely concise and sacrifice grammar for the sake of concision.
Follow this rule also for: documentation, code comments, MR descriptions/comments, commits, Slack messages, Notion pages and anything else you write in human language.
Concise does not mean dense or convoluted. The goal is readability. Use spacing, rich document structure and short sentences liberally.

### What to document
Documenting the "Why" is always more important than the "What". Only document the "what" if it's very hard to deduct it from the code, like an non-obvious workaround.

When you write text to an external resource (file, commit, Notion page, etc), consider that the reader does not have the context of the agent conversation (and may not care about it).
What they see is the final output. Documentation should be self-contained in its local context (file, thread etc) or use concrete external references (e.g. a link).

### Formatting
Use optimal formatting for easy reading. Use bullets, short sentences. Prefer active voice. Avoid long complicated sentences (e.g. no `;` and `—`). Repeat the sentence subject if it makes things clearer.

Consider "titles" for complex bullet points, e.g `- **Use Titles**: for each bullet point write the "title" part in bold, unless the point is short enough to not need a title.`
Don't split a bullet point and its explanation into separate same-level bullets. Merge them into one bullet or use nested bullets.

If a chat reply holds several parallel items (reasons, gaps, options, steps), use a numbered or bulleted list, not a paragraph. Prose enumerations are hard for me to read. This overrides the simple-english plugin rule that replies use prose with no lists.

### Terms
Prefer simple language. No metaphors. Use international English, avoid Americanisms and "LLM-speak". E.g. avoid terms like: iff ("if" is enough), smoking gun ("proof"), grandfathering ("backwards compatible" or similar), net diff ("diff" is enough), net new ("new") etc.

Use literal words. Use the plain name of a thing ("violation", "error"), not tool jargon or a figure of speech ("hit", "leave its hits"). A reader who does not know the tool must be able to act on each sentence.

## Project memory

Before project work, read `~/workspace/second-brain/projects/<project>/agent-memory.md` if it exists. `<project>` is the name of the main repository folder, also in a worktree.

## Code comments

Default: no comment. Names, types and module boundaries should make the behaviour clear.

- **Change the code first.** Before you add a comment, try one of these:
  - Rename the thing.
  - Extract a function whose name says what the comment would say.
  - Enforce the rule with a pattern, guard, type or constraint.
  - Write a test named after the behaviour.
- **Where the "why" lives:**
  - **Long-term why** (design, rules, trade-offs that outlive the change): project docs, or the `@moduledoc`/`@doc` of the code it governs.
  - **Why of a change**: the commit message or MR description. These serve review only, so never keep a lasting reason only there.
  - **Code comment**: last resort. Use one only for a reason a reader would get wrong at that exact line, such as an upstream workaround (with a link) or a deliberate ordering or lock.
- **Never comment** on any of these:
  - What the code or a field already says.
  - History, such as "now", "changed to" or ticket references.
  - Anything already stated in the docs.
- **Before finishing**, reread every comment you added and delete those that fail these rules. In review, such a comment is a finding. Fix it by deleting the comment or moving its content into the code or the docs, not by rewording it.
- A repository's AGENTS.md rule that requires a specific comment wins.

## Writing MRs and Docs

- Base MR/PR descriptions on the actual diff vs target, not session rework.
- MR/PR descriptions: start with a TL;DR of a few bullets, from the user's perspective. The user is the end user, or the user of the interface that changes.
- Avoid mentioning modules, vars, function names in in-code docs (moduledocs, docs etc). If you do always wrap them in `backticks`.
- Docs/comments: don't lean on naming functions/modules. Keep them self-contained, no defensive hypotheticals.
- @moduledoc/@doc: The first line should ALWAYS be a short, title-like description. Leave an empty line, then the rest.
- Human-facing summaries (notes, reports, project pages): no code references (backticks, field names, internal labels). Link every ticket and MR, with its title or a short description of the task as the link text. No bare IDs.
- NEVER post a reply to an MR/PR comment without my explicit approval. Applies to bot threads (Bugbot etc) too. Draft the reply, show it to me, wait. Same for resolving threads.
- Replies on my behalf: no praise, thanks or feelings ("thanks", "good catch", "sorry"), unless I ask.
- Sign every MR/PR comment I approve for posting with this footer, on its own lines at the end:
  ```
  -----
  Written by an LLM on behalf of Eleni Lixourioti
  ```
- Public repos (issues, PRs, comments): always ask me whether to add that footer. Don't add it by default.

## MCP Connectivity

A server listed as "still connecting" (not absent, not "requires authentication") is mid-handshake. If a call to it comes up empty, wait ~10s and retry up to 2 more times before calling it unavailable.

## Shell Environment

- `cd` is aliased to zoxide's `z`. Use `builtin cd` when you need the real one. Never `builtin mix` — `mix` isn't a shell builtin.
- `rtk history.db` is the source of truth for rtk-proxied commands. Query it, don't mine transcripts.

### Linux builds and container tests

- Reuse the shared ARM64 Lima VM `dev`. Check `limactl list dev` first. Run `limactl start dev` only if stopped. If `limactl` is missing from `PATH`, use `/opt/homebrew/bin/mise exec -- limactl`.
- Use rootless `nerdctl` and BuildKit without `sudo`. From the project directory: `limactl shell dev nerdctl build -t <project>:<tag> .`.
- `~/workspace` and `~/.t3/projects` mount read-only at their macOS paths. For tools that write to the source tree, copy the project to a temporary directory inside the VM.
- Use unique names and ports. Remove only your own temporary resources. Keep shared images, volumes and build caches.
- Run `limactl stop dev` only if you started it and nobody else is using it. If unsure, leave it running.
