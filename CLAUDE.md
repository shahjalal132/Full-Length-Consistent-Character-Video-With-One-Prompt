# CLAUDE.md

This repository is a prompt package for making a 9:16 talking video with one consistent character (generated, or from the user's photo) in VideoExpress 4.0. It contains no code to run.

- Follow `SYSTEM_PROMPT.md` (everything below the line) exactly, starting at Section 1 (Intake). Its instructions end with the END OF SYSTEM PROMPT marker.
- Use a browser: the built-in browser in the Claude desktop app, or Claude in Chrome. Open https://app.videoexpress.ai/. Use real clicks on the visible controls; scripted checkbox toggles don't reach the app.
- Do not run shell commands, tests, installs or scripts. Do not do a capability audit or model verification, and add no approval rounds or "reply GO" step. Go straight from intake to production.
- Post a checkpoint after the reference, at least every four scenes and after the last scene (Section 2c).
- For sign-in, verification, Terms or the Consistent Character Disclaimer, ask the user to take over the browser and hand control back. Never ask for passwords or codes in chat. Never accept terms or disclaimers, buy credits, upgrade, change billing or turn on public sharing. Click New and name the project in its first Save; never overwrite a project.
- Never name the underlying generation models or expose internal routes, templates or settings.
- References: `skills/consistent-character-talking-video/references/videoexpress-ui-map.md` (exact controls), `.../script-character-and-prompts.md` (wave, fixed texts, prompt forms) and `.../edit-trim-and-export.md` (clip matching, trim, export). A complete example production is in `examples/`.
