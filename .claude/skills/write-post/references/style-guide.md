# House style guide for content/notes/*.md

Derived from published posts, particularly the last 6 months (`2026-02.md` through `2026-07.md`), plus a punctuation-consistency cleanup commit that fixed several posts to match the rules below. When in doubt, go find a recent post and match what it does rather than inventing something new.

## Front matter

```toml
+++
date = 2026-07-01
title = "ECMAScript 2026, revisiting best practices, TypeScript's native port"

[extra]
icon = "🍇"
+++
```

- `title` is a comma-separated list of roughly 3 short phrases or topics covered in the post, lowercase except for proper nouns, no trailing period. It reads like a subtitle, not a sentence.
- `icon` is a single emoji (may be a multi-codepoint sequence like `🧘‍♀️` or `🍄‍🟫`) loosely themed to the season or the post's vibe. Not required to relate to the content directly.
- **If `title` is empty**: pick the 3 most important keywords or very short phrases from the post's actual content — the same way existing titles read — and fill it in. Don't write a generic label like "Monthly notes."
- While drafting, the file may carry `draft = true` in the front matter; that's expected and gets removed when the post is published (not something the skill needs to manage unless asked).

## Bullets

- Top-level content is a flat bulleted list (`- `). Each bullet is separated from the next by a **blank line** — never stack bullets back to back with no gap.
- Bullet length varies a lot: some are a single short clause, others run several sentences with added context or opinion. Match the weight of the source material — don't pad a throwaway link into a paragraph, and don't compress a genuinely interesting find into one clause.
- A bullet that reads as an actual sentence ends in a period. A bullet that's just a bare link or headline with nothing wrapped around it does not need a period forced onto it:

```markdown
- [You can't design software you don't work on](https://www.seangoedecke.com/you-cant-design-software-you-dont-work-on/)

- [Opus 4.5 Changed Everything](https://changelog.com/podcast/678)
```

- Occasionally a personal update opens the post as its own bullet, separated from the rest of the list by a horizontal rule (`---` on its own line, blank lines around it). This is rare — only for something substantial like a site migration announcement — not a pattern to force into every post.
- Rhetorical questions are a fine way to open a bullet when introducing a broader topic ("Is React the last JavaScript framework? How do you design frameworks for code that might not be written by humans?").
- A light aside in parentheses, or an occasional strikethrough correction (`Safari ~~19~~ 26`), is consistent with the tone — dry, a little playful, never forced.

## Structure and search

The search page (`templates/search.json`) splits each post's raw markdown into individual results. It splits at `### ` headings, then at every **blank line followed by `- ` at the start of a line**. Each piece is rendered as markdown on its own. Keep posts compatible with that:

- Separate top-level bullets with a blank line (see Bullets). Each one becomes its own search result.
- Indent everything that belongs to a bullet (nested lists, follow-up paragraphs, code). Indented content never matches the split and stays with its bullet.
- Non-indented content between bullets (a blockquote, a paragraph, `---`) attaches to the bullet **above** it. That's fine for a quote that belongs to the previous item, but text that introduces the _next_ item ends up in the wrong result.
- Intro text before the first bullet becomes a result of its own.
- Tight lists (no blank lines between bullets), numbered lists, and `*`/`+` bullets don't split. Each becomes one result, with its first bullet rendered as a plain paragraph.
- Use `###` for section headings, and only when bullets follow directly. The heading line is dropped from results, and **any text between a `###` heading and its first bullet is dropped with it**. Other heading levels don't split and end up inside the previous result.
- Don't use reference-style links (`[text][1]`) or footnotes. Each piece is rendered without the rest of the post, so the definitions are missing.
- Avoid `+++` anywhere in the body. Front matter is stripped by taking everything after the last `+++`.
- A fenced code block containing a blank line followed by `- ` at the start of a line (e.g. YAML) gets split in the middle. Indent such blocks inside a bullet or avoid them.

## Links

- Trailing punctuation that follows a link in the sentence — `.` `,` `:` `;` — goes **inside** the link brackets, so the punctuation is part of the clickable text:

```markdown
- [Vite+,](https://voidzero.dev/posts/announcing-vite-plus-alpha) the _"unified toolchain for the web"_, has been released in alpha
- [How to favicon in 2026:](https://evilmartians.com/chronicles/how-to-favicon-in-2021-six-files-that-fit-most-needs) A practical guide on...
```

Wrong: `[Vite+](url), the...` or `[Kill the newsletter](url), a free service...`

- Internal cross-references to another month's post use Zola's internal-link syntax: `[last month's](@/notes/2026-04.md#notable-releases)`.
- Inline code (package names, flags, APIs, CLI commands) uses backticks: `` `tabindex` ``, `` `minimumReleaseAge` ``, `` `git rebase --autostash` ``.

## Quotes

- Short inline quotes (roughly a sentence or less) are wrapped in italics using underscores, with straight double quotes inside:

```markdown
...allowing you to _"catch bugs by utilizing TypeScript's type system."_
```

Not `"catch bugs..."` (upright, no italics) and not `*catch bugs*` (asterisks).

- A quote longer than about a sentence — multiple sentences, or a substantial excerpt — becomes a real Markdown blockquote instead of an inline italic quote:

```markdown
> LLMs inherently lack the virtue of laziness. Work costs nothing to an LLM. [...]
```

Use `[...]` to mark elisions inside a blockquote, same as ordinary quoting conventions.

## Bold

- Bold is used for exactly one thing: the release name/version in a **Notable releases** entry — every entry there is bold, always, e.g. `[**Vite 8,**](url)`.
- Never add bold anywhere else — not for emphasis, not for key terms, not combined with a link outside Notable releases. If the user's own notes already bold something outside Notable releases, leave it as they wrote it, but don't introduce new bold yourself.

## Em dashes

- Written as three literal hyphens `---` directly in the markdown source (no spaces around them), e.g. `Anders Hejlsberg---co-creator of TypeScript, C#, and Turbo Pascal---sits down with...`. Zola's `smart_punctuation` (set in `config.toml`) converts these to a real em dash at build time — never type a literal — or – character yourself.

## Emojis

- Used sparingly, only by the author, to punctuate a specific moment of delight, surprise, or self-deprecation (🎉, 🐳, 😊, 😬) — never decoratively on every bullet, and never as a substitute for a word.
- The skill should not introduce new emojis. Only preserve ones already present in the user's own notes, in their original position.

## "Notable releases" section

- Appears at most once per post, near the end, introduced by a level-3 heading ending in a colon:

```markdown
### Notable releases:
```

- Entries follow the same bullet/blank-line/link-punctuation rules as the rest of the post. The shape is always `[**Name X.Y,**](link) <description starting with a lowercase gerund>.` — the release name is always bold (see Bold, above):

```markdown
- [**Vite 8,**](https://vite.dev/blog/announcing-vite8) replacing esbuild and Rollup with a faster, unified bundler during both development and production; as well as integrated devtools and built-in support for tsconfig `paths`.
```

- Keep each entry to **one concise sentence**: the release name plus its one or two most important changes. Drop secondary details like additional features, benchmarks, or migration guide links rather than adding a second sentence.

- Entries are ordered alphabetically by product/tool name.

- Major versions are written **without a trailing `.0`**. Minor and patch versions keep their numbers as written. Applies to release candidates and other prereleases too.

```markdown
- [**TypeScript 7,**](url) ...
- [**Solid 2 Release Candidate,**](url) ...
```

Wrong: `TypeScript 7.0`, `Solid 2.0 Release Candidate`.

- **`1.0` is the exception and keeps its `.0`.** Bare `1` sounds silly, and 1.0 as the first stable major is significant in its own right: `Lucide 1.0`, `Rolldown 1.0`, `Zed 1.0`, `Apple Container 1.0`.

- Versions that aren't `.0` are left alone: `Nuxt 4.5`, `Bun 1.4`, `Vue 3.6`, `Zed 0.233.5`. The rule applies to version numbers in body prose too, not just Notable releases. Leave URLs alone even when they contain the dropped `.0` (`solid-2-0-rc-the-big-reveal` stays as it is).

## Tone

- First person, informed-peer register: casual but technically precise, written for engineers who already know the domain — no need to over-explain fundamentals.
- Personal opinions and light editorializing are welcome and expected ("Developments in both don't exactly inspire confidence; I recommend sticking with Node."), but should read as considered, not snarky.
- Not overly formal: contractions are fine ("it's", "don't", "here's"), sentence fragments are fine for punchy openers, but avoid slang that would date badly.
- When resolving a TODO link during drafting, aim for the same register: a factual, opinionated-where-warranted summary of why the link is worth the reader's time, not a neutral abstract.
