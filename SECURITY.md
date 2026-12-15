# Security policy

## Status and supported versions

Wyrdleaf is a seedling: nothing is released yet, and no version is supported.
Once releases exist, only the latest one receives security fixes.

## Reporting a vulnerability

Report vulnerabilities privately, through GitHub's [private vulnerability reporting](https://github.com/vixygrey/wyrdleaf/security/advisories/new).
Do not open a public issue, pull request, or discussion for a suspected vulnerability.

A useful report says what the problem is, which version or commit it affects, how to reproduce it, and what an attacker gains.
If an AI tool helped you find or write it up, confirm the problem yourself first and include a working reproduction.

## What to expect

Wyrdleaf is maintained by one person, so these are targets, not guarantees:

- an acknowledgement within 7 days;
- a fix prepared privately, released, then published as a GitHub security advisory that credits you unless you prefer otherwise.

If you hear nothing after 7 days, follow up on the advisory.

## Scope

Wyrdleaf is a terminal notes library that also serves your library to AI agents over MCP.
In scope is anything that breaks the promises it makes about that:

- a note on a private shelf reachable by an agent: through search, the graph, or a direct read by path;
- an agent-written note landing anywhere but the inbox, or without its provenance in frontmatter;
- note contents leaving your machine without you sending them (semantic search runs a local model);
- reading or writing files outside the vault Wyrdleaf was pointed at.

Out of scope: vulnerabilities in the crates Wyrdleaf builds on, such as the Markdown parser or SQLite, which go to their own projects; and anything that already requires code running on your machine.

## Dependencies

Dependabot keeps the dependencies current, weekly with a 7-day cooldown; security updates ignore the cooldown.
