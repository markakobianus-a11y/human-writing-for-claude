# human-writing-for-claude

A simple, open-source prompt and ruleset that gets Claude to write like a regular person. The rules are based on patterns documented on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) page.

## Why this exists
Out of the box, LLMs lean on predictable habits: em dashes, "delve" and "tapestry", rule-of-three lists, inflated claims about why something matters, and neat little summary paragraphs at the end. Even when the facts are right, the text feels off.

Instead of asking Claude to "write more naturally" (which usually doesn't work well), this repo gives it concrete things to stop doing and simple habits to use instead.

## How to use it

**In Claude Projects:**
1. Create a new Project in Claude.
2. Copy everything from `prompt.txt` into the **Custom Instructions** box.

**In Claude Code:**
1. Drop `CLAUDE.md` into the root of your repo. Claude Code reads it automatically.

**In a regular chat:**
1. Paste `prompt.txt` at the start of your conversation, followed by whatever you want written or rewritten.

## What's inside
- `prompt.txt` — Copy-paste instructions for Claude chats and Projects.
- `CLAUDE.md` — Drop-in file for Claude Code.
- `examples/before-and-after.md` — Sample rewrites showing the difference.

## Contributing
If you spot a new AI writing tell that Wikipedia adds (or one that keeps sneaking into your Claude outputs), open an issue or send a pull request.

## License
MIT
