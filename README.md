# Save

Hey, I'm JS. I built Save because I was tired of two things:

1. Web clippers that dump messy HTML into my notes.
2. Claude making stuff up when I'd already saved the answer somewhere.

So Save does both jobs. It turns any webpage into clean Markdown, drops it in a local folder, and lets Claude read from that folder before it answers you.

→ [savemarkdown.co](https://www.savemarkdown.co) · [Get the Chrome extension](https://chromewebstore.google.com/detail/save-%E2%80%94-web-to-markdown/mamnlljnkigkhppbjhmpdeocobcbobdp)

## What it is

Three pieces that work together:

**Save (Chrome extension)** — one click, any page becomes clean Markdown. Works on X threads, YouTube transcripts, Instagram reels, TikToks, articles, and basically anything else I could throw at it.

**Save Vault (macOS menu bar app)** — catches the Markdown and writes it to `~/Documents/Save Vault/`. You organize it into folders ("knowledge bases") however you want. If you use Obsidian, just point Obsidian at that folder. It all works.

**Save MCP (built into the macOS app)** — this is the part I'm most excited about. When it's on, Claude reads your Save Vault before answering. So if you saved an article about something three weeks ago, Claude will find it and ground its answer in what you actually read. No more generic AI answers.

## How the whole thing flows

```
You click Save on a page in Chrome
     ↓
Extension sends it to the Save API (Gemini cleans it up)
     ↓
Clean Markdown comes back → goes to Save Vault (localhost:7421)
     ↓
Save Vault drops it in ~/Documents/Save Vault/<your-folder>/<title>.md
     ↓
Save MCP exposes the whole vault to Claude
     ↓
Next time you ask Claude something, it checks your saves first
```

## Install

**Chrome extension:** [Chrome Web Store](https://chromewebstore.google.com/detail/save-%E2%80%94-web-to-markdown/mamnlljnkigkhppbjhmpdeocobcbobdp)

**Save Vault (macOS):** grab it from [savemarkdown.co](https://www.savemarkdown.co)

**Connect to Claude:** flip the "Connect to Claude" toggle in the Save Vault menu bar and it auto-configures Claude Desktop. If you'd rather do it by hand:

```json
{
  "mcpServers": {
    "save": {
      "command": "/Applications/Save Vault.app/Contents/MacOS/Save Vault",
      "args": ["--mcp"]
    }
  }
}
```

Goes in `~/Library/Application Support/Claude/claude_desktop_config.json`.

For Claude Code:

```bash
claude mcp add save -- "/Applications/Save Vault.app/Contents/MacOS/Save Vault" --mcp
```

## What I use it for

- Saving 10 articles on a topic, then asking Claude to pull the threads together
- Building a personal reference library my AI actually reads from
- Replacing my messy Obsidian web-clipping workflow
- Archiving X threads and YouTube videos as readable Markdown so I can search them later

If you're into PKM, Obsidian, or just want Claude to stop hallucinating when you already *have* the answer, give it a try.

## A few details

- Extension speaks 20 languages
- Fully Obsidian-compatible (it's just a folder of Markdown files)
- Your saves stay local after the initial conversion
- Gemini handles the HTML → Markdown cleanup on the API side

## Help and feedback

Drop me an email at hello@savemarkdown.co. I read everything and usually reply the same day.

## License

Save is a commercial product. This repo is just public documentation — the extension, the macOS app, and the API are closed-source.

— JS ([@jswallez](https://github.com/jswallez))
