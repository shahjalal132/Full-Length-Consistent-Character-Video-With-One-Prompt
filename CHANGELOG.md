# Changelog

## v4.0.0-rc2 (2026-12-24): voice anchor

Teams reported the voice changing between scenes. Measured on a tester's 9-clip export, the median pitch moved from 87 to 143 Hz (about 8.6 semitones), enough to sound like different people.

- **VOICE ANCHOR replaces the short VOICE line.** The agent now designs one 25–45-word sentence from the character (age band and gender, read from the photo when there is one) and the video's mood (pace and persona), plus the user's accent, and pastes it word for word into every speaking scene. Section 2b holds the pattern, a register-by-age table, a pace-by-topic table and two examples.
- **Rules:** aim for a mid register (no very deep, booming, high or raspy words); no emotion in the anchor; the delivery sets the mood but never describes the pitch (Excited is now "a little faster", Sad "slowly and softly, sounding sad").
- **Scene 1 sets the reference voice** and is regenerated once if it plainly does not fit the anchor; a later clip that sounds like a different person is Audio unusable (5d).
- **Lines:** one sentence where possible; two sentences in one line were where words repeated or a clip failed. New symptom row for a line spoken twice.
- **Intake:** the voice question now defaults to "the AI designs a voice to fit the character and the topic".
- Test (pre-release server, 2026-12-24): the same eight lines with the anchor came back word-exact, with the pitch range down to 95–115 Hz (about 3.3 semitones). One clip in eight still went deep and creaky, so every clip is still checked.

## v4.0.0-rc1 (2026-12-23): VideoExpress 4.0

Rebuilt from the community "Full-Length Consistent Character Video with One Prompt" workflow for VideoExpress 4.0 and tested once end to end on a pre-release VideoExpress 4.0 ("Stop Waiting for Motivation", 7 scenes, generated character, Lipsync HD; exported 46.25 s, 1080×1920, 0 retries).

### Packaging
- One standalone `SYSTEM_PROMPT.md` in the layout of the other 4.0 workflows: Section 0 operating rules, 1 intake (four questions asked together, with defaults), 2 plan (scene count, script and emotional wave, four fixed texts, record, ledger, checkpoints, resume), 3 prompts, 4 the reference, 5 scenes, 6 edit and export, 7 delivery, 8 symptom table.
- Added README, CHATGPT_SETUP, AGENTS, CLAUDE, GITHUB_UPLOAD, `docs/`, `examples/` and `skills/consistent-character-talking-video/` with three references.
- Removed the account-entitlement paragraph, the batch-approval and authorization lists and the authorizing text in the example request. Routine steps need no approval; the user handles sign-in, terms and disclaimers; the agent never buys, upgrades or shares publicly.

### VideoExpress 4.0 changes
- **Save character / Use Character.** The reference portrait is saved to **My AI Characters** and put in slot 1 with **Use Character**; the **My AI Images** copy is a fallback.
- **Create Image returns one picture**, the active slide. No carousel pick.
- **Image enhancer re-ticks itself** whenever the Image Prompt is typed into: it is unticked after typing, every scene.
- **Public gallery is ticked by default** the first time the dialog opens: unticked before the first job.
- **Lipsync HD in 4.0:** ticking it greys out the Video and Audio Prompt and hides Advanced Mode; the visible Create Video opens **Create Lipsync Audio** (Text tab: Video Prompt, Actor 1 Script, character total). The delivery goes in its Video Prompt, the line in Actor 1 Script. In the test every word came out right in 7 of 7 clips.
- **Real clip lengths.** An 8 s request came back as 6.58 or 7.29 s; speech filled 5.1 to 6.6 s. The scene count is now length ÷ 6.5 (60 s → 9 scenes), and lines are 45–75 characters (under the app's 100).
- **Reference portrait** now neutral with lips closed; every scene names what the mouth does, so the portrait's expression does not leak in.
- **Video direction:** still camera, one or two plain sounds, no skin, sharpness or resolution words (the app rewrites the prompt and drops them).
- **Clips matched by Video ID** (dialog "Video: <id>", card **Details**), because finished cards are titled with the rewritten prompt.
- **Concurrency:** up to three clips at once, with a wait-and-retry rule for "Please wait…".
- **Real clicks only.** Scripted checkbox toggles don't reach the app (the cause of "Please create scripts for the actors.").
- **Trim:** the voice starts at the clip's start and ends 0.3–1.5 s before its end, so only silent tails are trimmed, on the combined clip (picture and sound stay in sync). **Separate Audio and Video** still exists and is kept for moving or replacing a voice.
- **New project, named in its first Save** (an empty project cannot be saved). Never overwrite.
- **Native dialogue fallback** (line in the Video and Audio Prompt, Lipsync HD off) added for when Lipsync HD is missing; in the test it also spoke every word.
- **Clip check** now looks for things the picture did not have: a hand appearing, a watch (seen once in the test), music, extra words.
- **Emotional wave examples fixed:** the old 7-scene example flipped polarity once against its own rule of three; the new examples flip five and six times.
- **Delivery** points to **My Videos** and reads the live storage notice (50 days on 2026-12-23, was 30); the agent downloads only when asked.

### Kept
The character bible pasted word for word, one voice line, emotion shown in the line, the face and the delivery, hook with stakes and an open loop, the picture check before any clip, the clip check, bounded retries (two per scene, four per video), honest reporting.

### Not tested yet
The production server, the "my photo" path, lines in other languages, the Text to Speech and CloneVoice tabs of the lipsync dialog, lengths above 46 s, the out-of-credits path.
