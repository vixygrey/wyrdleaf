<!-- markdownlint-disable MD033 MD041 -->
<!-- MD033 and MD041 are off: the masthead and title are centered with HTML, which Markdown can't do, so the file starts with a <div>, not a heading. -->
<div align="center">

<img src=".assets/wyrdleaf-masthead.png" alt="Wyrdleaf, the library: a masthead Gildframe drew, with an open book in dark ink edged in pale line-work, its pages ruled with faint lines and rooting down into the ground, a green thread arcing from one page to the other, in a deep sage-green night sky, petals drifting, and the tagline: Every page a root. Every link a thread." width="100%" />

# 📖 Wyrdleaf

**Every page a root. Every link a thread. The agents read only what you leave open.**

*The library of the estate.*

</div>

---

In the estate's library, no book stands alone. Every page is bound to others by threads you can follow by candlelight, and some shelves are locked to anyone but you.

Wyrdleaf is a terminal-first notes library with linked notes, a graph of how they connect, and diagrams beside your writing. It is also a knowledge base your AI agents can consult **on your terms**: they read what you leave open, and anything they write waits in the inbox until you've looked at it.

It reads and writes plain Markdown, the same way Obsidian does. Point it at an existing vault and it simply works, and the vault still opens in Obsidian or any other Markdown app.

> **Status: pre-implementation.** A seedling: nothing here runs yet. This README is the catalogue; the issues are the shelves.

## What's on the shelves

### Notes that link

- `[[wikilinks]]`, aliases, tags and YAML frontmatter, compatible with Obsidian
- Backlinks, and mentions of a note that aren't linked yet
- Fast full-text search

### The graph

- In the terminal: a **local graph** showing the note you're on and its neighbours one or two threads out
- For the whole library: `wyrdleaf graph` renders a self-contained HTML map in the Estate palette

### Diagrams

- **Mermaid** blocks inside notes, rendered natively. No browser and no Node.js. Previews appear inline in terminals that can show images (such as kitty), with a text rendering elsewhere.
- **Excalidraw** for hand-drawn sketches: `wyrdleaf draw <name>` opens the editor in your browser and saves straight back into the library. Existing `.excalidraw.md` drawings from Obsidian are read and written as they are.
- Text and `[[links]]` inside drawings are indexed, so a sketch shows up in a note's backlinks.

### Reminders

- Tasks and reminders over CalDAV, with push notifications through ntfy.

## For agents

```sh
wyrdleaf serve   # MCP server over stdio
```

Agents get the library as a **graph**, not a heap of files: search, read a note, follow backlinks, find neighbours, list tags. Every command also speaks `--json`, so agents without MCP can call the CLI directly.

The library's rules for guests:

- **Private shelves stay locked.** Folders and tags marked `private` are never shown to agents. Not in search, not in the graph, not by direct path.
- **Agents write to the inbox.** New notes from an agent land in `inbox/`, or on a git branch of their own, until you merge them.
- **Every agent page is signed.** Agent-written notes carry their author and source in frontmatter.
- **Nothing leaves your machine.** Optional semantic search uses a local model; no note is sent anywhere unless you send it.

## How it keeps the books

- **Files are the truth.** Your notes are plain Markdown in a folder. Wyrdleaf keeps a SQLite index beside them that it can rebuild at any time, so losing the index loses nothing.
- **Sync is version control.** Git, to any remote you choose.
- **Simple on purpose.** No plugin system, no canvases, no query language. If you need those, Obsidian is excellent.

## Planting

Not yet published. When it is: static Linux (x86-64, arm64) binaries, Homebrew, and `cargo install wyrdleaf`. No curl-pipe-to-shell installer.

## Kin

Wyrdleaf owes a lot to the libraries before it: [Obsidian](https://obsidian.md), whose file conventions it follows, and terminal and agent-memory tools such as [zk](https://github.com/zk-org/zk) and [Basic Memory](https://github.com/basicmachines-co/basic-memory). Wyrdleaf's own corner is a library that stays Obsidian-compatible, is safe to open to agents, and keeps its private shelves private.

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md).
[AGENTS.md](AGENTS.md) has the full rules and the checks, and the decision records in [docs/decisions/](docs/decisions/) say why Wyrdleaf works the way it does.

## Part of the estate

Wyrdleaf keeps the library. Elsewhere on the estate: [Hedgewitch](https://github.com/vixygrey/hedgewitch) 🌿 tends the grounds, and [Gildframe](https://github.com/vixygrey/gildframe) 🖼️ paints the portraits.

## Licence

Wyrdleaf is released under the [MIT licence](LICENSE).
