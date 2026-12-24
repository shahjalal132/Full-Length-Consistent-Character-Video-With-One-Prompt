# Troubleshooting

## Why browser-only
This workflow is a prompt package, not software. Agents that try to run commands, scripts or tests in a sandbox crash their browser runtime. The only tool needed is the browser, and the AI makes everything inside the VideoExpress web app.

## How to run it
Use a chat that can operate a browser, give it the system prompt from `SYSTEM_PROMPT.md`, and answer the four intake questions.

- **ChatGPT desktop app (recommended for ChatGPT):** Settings → General → Permissions → **Full access**, then Full access in the chat's permissions menu. Pick **Work**, open the built-in browser, sign in to https://app.videoexpress.ai/, paste the prompt.
- **ChatGPT web or mobile:** pick **Work** and ask for the cloud browser; take over to sign in, then hand control back.
- **ChatGPT Project:** `SYSTEM_PROMPT.md` as a Project source, the short loader from `CHATGPT_SETUP.md` as instructions.
- **Codex:** open the repo with browser control and say `Follow SYSTEM_PROMPT.md and make my talking video.`
- **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.

## Symptom → fix

| Symptom | Fix |
|---|---|
| "process launcher failed", "browser-control session exited" (ChatGPT) | Full access is off for this chat. Turn it on, reply `done`; the AI continues from its last checkpoint. |
| "Please create scripts for the actors." | Lipsync HD was ticked by a script instead of a real click, or Actor 1 Script is empty. Re-tick it with a real click and fill both fields. |
| Advanced Mode shows no options | Lipsync HD is ticked; it hides them. Set the length first, then tick Lipsync HD. |
| Clips are about 6.6–7.3 s, not 8 | Expected. The workflow plans one scene per 6.5 s. |
| Script rejected for length | Lines must stay under 100 characters; the workflow aims for 45–75. |
| The face changes between scenes | The reference slot was empty or held the wrong picture. Use Character → the saved anchor → Choose. |
| The character smiles in a sad scene | The scene prompt needs its mouth line ("lips pressed together, not smiling"). |
| A hand or a watch appears in a clip | Make the picture again with the hands lower and still, add "no watch, no jewellery", regenerate the clip once. |
| The voice changes | The voice anchor (one sentence describing age, register, accent and pace) must be pasted word for word in every scene, and the delivery must not describe the pitch. A lower voice in a sad scene is normal. |
| A line is spoken twice | Regenerate the clip once; keep each line one sentence. |
| "Please wait until your existing videos are generated…" | Up to three clips render at once. Wait and click once more. |
| "Your project is empty." | Add the first clip, then Save; the first Save asks for the project name. |
| Save did not ask for a name | It overwrote the open project. Use Save Project As with the new name and check which project changed. |
| A Terms screen or the Consistent Character Disclaimer | The AI never accepts it. Take over, read it, accept it if you agree, hand control back. |
| Out of credits | The AI stops generating, finishes what it can and names the missing scenes. Top up and reply `done`. |
| The chat stopped partway | Paste the last checkpoint or resume block and reply `Resume this production from the checkpoint.` |
