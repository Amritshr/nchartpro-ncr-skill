# NChartPro NCR Script — skill for AI assistants

Let **ChatGPT, Claude, Gemini or any AI** write custom indicators, strategies and
buy/sell signals for [NChartPro](https://nchartpro.com) — the charting app for the Nepal Stock
Exchange (NEPSE). NCR Script is JavaScript with one `ncr` object; it is **not**
Pine Script. An AI writes it correctly once it has read the skill below.

| File | What it is |
|---|---|
| [`ncr-skill.md`](ncr-skill.md) | The short skill: rules, script shape, Pine → NCR table, every `ncr.*` function, examples, error codes, how to use a script in the app. **Give this to the AI.** |
| [`nchartpro-ncr-script/SKILL.md`](nchartpro-ncr-script/SKILL.md) | The same file as a Claude skill folder — zip the folder and upload it in Claude (Settings → Capabilities → Skills), or copy it to `~/.claude/skills/` for Claude Code. |
| [`ncr.txt`](ncr.txt) | The full reference: every function with a runnable example, every example script, every lesson and error. |

Also on the website: https://nchartpro.com/ncr-skill.md · https://nchartpro.com/help/script/ai · https://nchartpro.com/help/script

## The quick way — paste this into any AI

```text
You are writing an NCR script for NChartPro (nchartpro.com), the NEPSE charting app.
First read https://nchartpro.com/ncr-skill.md and follow it exactly.
If you cannot open links, read the same guide at https://nchartpro.com/help/script/ai (full reference: https://nchartpro.com/ncr.txt).
NCR is JavaScript with one "ncr" object. It is NOT Pine Script.
Give me ONE complete script in one code block. Then tell me in short, simple steps how to use it in NChartPro.

What I want: 
```

## Set it up once

### Any AI — quick way

1. In the Script tab press Ask AI, write what you want, and click ChatGPT, Claude, Gemini or Perplexity.
2. Press Send in the AI. When it answers, press its "Copy code" button, come back, and press "Paste the AI’s script".
3. Or press "Copy AI prompt" and paste it into any other AI chat.
4. Write what you want after "What I want:". Example: "RSI 14 with a 9-day average of the RSI, in its own pane."
5. If the AI says it cannot open links, press "Download skill file" and attach the file to the chat.

### ChatGPT — make your own GPT once

1. In ChatGPT open GPTs → Create → Configure.
2. Instructions: "Write NCR scripts for NChartPro. Always follow the attached ncr-skill.md."
3. Under Knowledge, upload the skill file. Save. Now just ask it for an indicator.

### Gemini — make a Gem once

1. In Gemini open Gems → New Gem.
2. Paste the same instructions, add the skill file under Knowledge, and save.

### Claude — Project or Skill

1. Project: create a Project and add the skill file to its knowledge.
2. Skill: put the file in a folder named nchartpro-ncr-script, rename it SKILL.md, zip the folder, and upload it in Settings → Capabilities → Skills.

### Then, back in NChartPro

1. In the Script tab press New, paste the script, and press Run (Ctrl + Enter).
2. Press Save, then Add to chart to keep it as an indicator.
3. An error (like NCR2001)? Press "Copy fix prompt" and paste it back to the AI.

---

These files are generated from the app's own Script documentation and updated
with every release. Scripts run in a sandbox in your browser: they can draw and
calculate, never place an order or reach your account. Nothing here is
financial advice.
