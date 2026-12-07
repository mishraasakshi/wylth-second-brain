# Wylth Second Brain

A small "second brain" for Claude, built by **Sakshi Mishra** for the Wylth (A3 Tech) AI Implementation Intern assignment.

It works like an AI operating system in a folder: Claude reads `CLAUDE.md` first, then uses the context, wiki and skills to produce work that only uses verified facts.

## Structure
| Folder | What's inside |
|---|---|
| `CLAUDE.md` | Rules and a map of the brain. Claude reads it first. |
| `context/` | Who I am, the audience (Indian mutual fund distributors) and the brand voice |
| `wiki/` | Linked fact notes about Wylth, MFD pain points and Kallaway's 3-hook framework, each with sources |
| `skills/reel-script/` | A reusable recipe with one job, one trigger and a self-check before output |
| `outputs/` | Everything the brain produced, dated |
| `prompts.md` | Every prompt I used, in order |

## How to use it
1. Create a Claude Project and paste `CLAUDE.md` into the project instructions.
2. Upload the other files as project knowledge (or open the folder in Claude Code).
3. Say: `write a reel on <topic>`.

The first output is the reel script in `outputs/2026-12-07_reel_cas-to-pitch.md`.
