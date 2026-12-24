# Full-Length Consistent Character Talking Video: VideoExpress 4.0 (v4.0.0-rc2)

**Give a topic and get back a finished vertical (9:16) talking video: one character who looks the same in every scene and speaks to camera in one steady voice, telling a short story with an emotional rollercoaster and ending on a call to action.**

Your AI agent does all the work in [VideoExpress](https://app.videoexpress.ai/) in your own browser: it writes the script, makes the character (or puts you in it from your photo), saves the character so it stays the same, makes every scene picture and talking clip, places the clips in order, trims the silent tails, saves the project under its own name and exports it. No GO round, no audits and no approval rounds for routine creative steps: one reply from you, one finished video back.

> **Status: release candidate (v4.0.0-rc2, 2026-12-24).** Rebuilt for VideoExpress 4.0 as one standalone system prompt in the same layout as the other 4.0 workflows. Tested once on a pre-release VideoExpress 4.0 ("Stop Waiting for Motivation", 7 scenes, generated character): 7/7 clips with every word right, the same face and voice in every scene, 0 retries, exported 46 s at 1080×1920. The production server and the "my photo" path have not been checked yet. See [CHANGELOG.md](CHANGELOG.md).

## Quick start (3 minutes)

1. **Sign in** to https://app.videoexpress.ai/. Using your own face? Upload one clear, front-facing photo: **Media Library** → **My Media** → **Images** → **Upload file**, Media name `STAR - photo`.
2. Open a **new chat that can control a browser** (details in [CHATGPT_SETUP.md](CHATGPT_SETUP.md)):
   - **ChatGPT desktop app, Mac or Windows (recommended for ChatGPT):** pick **Work** and use the app's **built-in browser**. First set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. The prompt's first message walks you through this.
   - **ChatGPT web or mobile:** pick **Work** and ask ChatGPT to use its **cloud browser**. It has its own session, so you take over the browser to sign in to VideoExpress there.
   - **ChatGPT Project:** add [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) as a Project source.
   - **Codex with browser control:** open this repo and ask it to follow SYSTEM_PROMPT.md.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
3. **Paste the system prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line). It is one standalone prompt with every instruction.
4. **Answer the four questions:**

   | Question | Default |
   |---|---|
   | Character | generate one (describe them, or "you choose"), or "my photo" uploaded as `STAR - photo` |
   | Topic | one line; "surprise me" works |
   | Length | 60 s (30–90 s) |
   | Voice | designed by the AI to fit the character and topic (neutral American accent) |

5. **Wait.** The agent posts a short production card, checkpoints along the way so a stopped session can be resumed, and ends with the real status. The video waits in **My Videos**.

The agent comes back to you only when VideoExpress needs you to sign in, shows a Terms or Disclaimer screen, asks you to top up credits, or when your photo is missing. For those, take over, do it yourself and hand control back; never type a password or code into the chat. The agent never accepts terms or disclaimers, buys credits, upgrades, changes billing or turns on public sharing for you.

## How it works

| Stage | What the agent does |
|---|---|
| Plan | One story about your topic, cut into about one scene per 6.5 s (60 s → 9 scenes). Every scene gets one emotion, and the feeling flips at least three times. Each line is 45–75 characters. The character is written down once as a fixed description, a short tag and a voice line |
| Character | A neutral, lips-closed portrait in **Create Video From Prompt** (from your photo if you gave one), saved with **Save character** and put in the reference slot with **Use Character** |
| Scenes | Per scene: the fixed description plus this scene's emotion, mouth and pose → **Create Image** (one picture) → picture check → **Lipsync HD Video** → **Create Lipsync Audio** dialog with the delivery direction and the line → **Create** |
| Check | Every clip: the words, the voice, the mouth, the hands, no music |
| Edit | **New** project, Vertical 9:16, **Add to Timeline** in story order, the project named in its first Save, silent tails trimmed, **Auto Align Clips** |
| Deliver | Exported High / FullHD / mp4 and listed in **My Videos** |

## What's in this repo

| File | Purpose |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | The whole workflow: paste everything below the line |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | Full access and the browser routes in ChatGPT |
| [examples/stop-waiting-for-motivation.md](examples/stop-waiting-for-motivation.md) | The tested production: character, lines, prompts, results |
| [docs/community-entry.md](docs/community-entry.md) | Text for the DualUp community page |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it, symptom → fix |
| [skills/consistent-character-talking-video/](skills/consistent-character-talking-video/SKILL.md) | Skill summary with references: UI map, script and prompts, edit and export |
| [CHANGELOG.md](CHANGELOG.md) | What changed for VideoExpress 4.0 |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | File tree and upload steps |
| [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md) | Short rules for coding agents that open this repo |

## Safety and fair use

Only your own photo or an adult who agreed; never children, celebrities or public figures. Generated characters look like nobody real. Voices are designed in words, never cloned. Lines are original and honest: no guaranteed results or fake testimonials. **Share this in the public gallery** stays off.
