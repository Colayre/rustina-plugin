![Rustina](assets/icon.svg)

# Rustina

Keep your classic cars' records from the AI assistant you already use.
[Rustina](https://rustina.app) holds each car's maintenance, parts, colors,
history, fuel, photos, papers, reminders and restoration projects, and has a
marketplace where members sell cars and parts. This plugin connects your
assistant to your own garage there.

Things to ask:

- "What do my cars need in the next two months?"
- "Log this receipt on the Camaro."
- "Plan what the Mustang needs before the June show."
- "Write a listing for the spare carburetor."
- "Is anything on my wishlist for sale?"

## Install

- **Claude Code**: `/plugin install rustina --marketplace Colayre/rustina-plugin`
- **Codex**: `codex plugin marketplace add Colayre/rustina-plugin`, then
  `codex plugin add rustina@rustina`
- **GitHub Copilot CLI**: `copilot plugin marketplace add Colayre/rustina-plugin`,
  then `copilot plugin install rustina@rustina`
- **VS Code**: run "Chat: Install Plugin from Source" and give this
  repository's address
- **Antigravity**: `agy plugin install https://github.com/Colayre/rustina-plugin`

Any assistant that takes a custom connector or a remote MCP server can use
`https://rustina.app/mcp` without the plugin.

## Sign in

You need a Rustina account, on Free or Pro. The first time the plugin is used,
your assistant opens Rustina's sign-in page. It never sees your password, and
there is no key to copy.

In Rustina, Settings lists each assistant that has signed in. Let it look and
change, let it only look, or disconnect it.

## What is in it

- **A connection** to `https://rustina.app/mcp`, Rustina's MCP server.
  [TOOLS.md](TOOLS.md) lists every tool and what it can change.
- **Four skills**, which are written instructions for common jobs:
  `log-car-records`, `plan-car-work`, `sell-car-or-part` and `find-car-parts`.

It runs no program on your computer, installs nothing else and collects
nothing itself.

In Claude, ChatGPT and other assistants that can draw, "show me my cars" puts
them in the conversation as cards, with charts, listings and a button to mark a
reminder done.

## What it sends, and where

Your assistant sends Rustina what it looks up or saves, and any receipt, photo
or file you ask it to add. What it reads from your garage goes to the company
that runs the assistant, under that company's terms. VINs and policy numbers
are left out unless you ask for them.

The skills tell the assistant to ask you before it posts a listing or writes to
another member. A Free garage's assistants may take 100 actions a day, and a
Pro one's 2,000. They cannot export your garage or delete it.

[Privacy](https://rustina.app/privacy) · [Terms](https://rustina.app/terms) ·
support@colayre.com
