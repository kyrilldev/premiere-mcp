# Premiere MCP

An MCP server that lets AI assistants edit video in Adobe Premiere Pro. You ask for a change in plain language, the assistant shows what it will do, and after your yes it happens in the open project.

I built it for my own editing work, and it now handles most of it. The code is private. This page explains how it works; [mail me](mailto:kyrilloosterveenbva@gmail.com) if you'd like a demo.

## How it works

```mermaid
flowchart LR
    A["AI assistant<br/>(any MCP client)"] -- stdio --> B["MCP server<br/>Node.js, TypeScript"]
    B -- "WebSocket, localhost only" --> C["Panel inside<br/>Premiere Pro"]
    C --> D["Your project"]
```

The server holds all the logic: it finds clips, works out the change and checks it. The panel inside Premiere is thin. It reads the timeline and applies exactly what the server hands it.

It works with Claude, OpenAI and OpenRouter models, and local models in LM Studio.

## What you can ask

| Request | What happens |
| --- | --- |
| "Take out the silences longer than a second" | Measures the audio, then previews the cuts in the clip and its linked video |
| "Duck the music under the dialogue" | Finds where people speak and adds volume keyframes to the music |
| "Make a vertical version for Reels" | Copies the sequence, resizes it to 9:16 and reframes the clips |
| "Punch in on whoever speaks" | Detects the faces in the frame and sets the zoom |
| "Caption this sequence" | Transcribes the speech and adds a caption track |

It also covers colour, transitions, titles, markers, footage logs and exports.

## Design choices

**Preview first.** A tool that changes something only returns a plan. One separate tool applies plans, so a model can't edit your project by accident.

**One change, one undo.** An applied change is a single Ctrl+Z wherever Premiere allows it, and the preview says so when it isn't.

**Stale plans are refused.** If the project changed after the preview, nothing is applied and the assistant has to look again.

**Bigger jobs run on a copy.** For a long list of edits the assistant works in a copy of the sequence. You compare the two, then keep or discard it.

## Engineering

- TypeScript monorepo with 15 packages on Node.js
- Around 600 test files, run by GitHub Actions on every pull request
- A fake Premiere panel for fast tests, plus end-to-end tests on the real app
- An eval runner that checks how well different language models use the tools
- More than 100 architecture decision records

I develop it with Claude Code. The decision records and the automated checks keep that manageable: a change only gets in when formatting, types and tests pass.

---

Made by [Kyrill Oosterveen](https://github.com/kyrilldev). Not affiliated with Adobe.
