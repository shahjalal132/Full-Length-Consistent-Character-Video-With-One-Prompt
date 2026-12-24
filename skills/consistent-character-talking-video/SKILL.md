---
name: consistent-character-talking-video
description: Consistent Character Talking Video Producer (v4.0.0-rc2). Make a finished 9:16 talking video in the VideoExpress 4.0 web app with a browser: one character (generated, or from the user's photo) who looks the same in every scene and speaks to camera in one voice, an emotional-wave script with a hook and a call to action, a reference saved with Save character, one picture per scene, Lipsync HD clips through the Create Lipsync Audio dialog, clip checks, Add to Timeline, silent-tail trims and an export. Use when the user asks for a talking-head, faceless-channel or consistent-character talking video in VideoExpress.
---

# Consistent Character Talking Video Producer in VideoExpress 4.0

The full recipe is `../../SYSTEM_PROMPT.md` at the repository root (everything below its line). Follow it exactly. Its instructions end with the marker `END OF SYSTEM PROMPT — Consistent Character Talking Video Producer — v4.0.0-rc2 — Sections 0–8 complete.`

## The flow
1. **Intake** (one message, four questions, Section 1): character (generate one / my photo as `STAR - photo`), topic, length (default 60 s, 30–90), voice.
2. **Plan once** (Section 2): scenes = round(length ÷ 6.5); one emotion per scene with ≥ 3 polarity flips, ending Excited/Happy; lines 45–75 characters (app limit < 100), one sentence where possible; BIBLE, SHORT TAG, VOICE ANCHOR (designed from the character's age and the topic, see references/script-character-and-prompts.md), ANCHOR name; record and ledger; production card.
3. **Reference** (Section 4): neutral, lips-closed portrait in Create Video From Prompt → **Save character** `[NAME] - anchor` (+ Save Image) → **Use Character** into slot 1.
4. **Scenes** (Section 5): Manual Video Length 8 before Lipsync HD; per scene: BIBLE + emotion + mouth line + pose → untick image enhancer → **Create Image** (one picture) → picture check → tick **Lipsync HD Video** → visible **Create Video** → **Create Lipsync Audio**: Video Prompt (delivery) + Actor 1 Script (line) → **Create** once → record **Video ID**. Up to three at once.
5. **Clip check** (5d): words, voice (same person as the anchor and scene 1), mouth, hands/accessories, no music, last-word time. Usable/unusable for Visuals and Audio.
6. **Edit** (Section 6): New → Vertical 9:16 → Add to Timeline S01 → first Save names the project → the rest in order → trim silent tails → Auto Align → Save → Export Video.
7. **Deliver** (Section 7) with the real status.

## Non-negotiables
1. **Browser only, real clicks.** Work at https://app.videoexpress.ai/. Run no commands or scripts; scripted checkbox toggles don't reach the app.
2. **No preflight, no approval rounds.** Respect platform and VideoExpress confirmations. Never accept terms or the Disclaimer, buy credits, upgrade, change billing or share publicly. Never enter a key, password or code. Never name the generation models or expose internal routes, templates or settings.
3. **Consent.** Only the user's own photo or a consenting adult's; never a child, celebrity or public figure. Voices designed in words, never cloned.
4. **Never overwrite a project.** New, then the first Save names it. Gallery OFF everywhere (it starts ticked).
5. **Paste, never paraphrase** the BIBLE and VOICE ANCHOR; the delivery sets the mood, never the pitch. Every scene names what the mouth does.
6. **Untick the image enhancer after every edit of the Image Prompt.**
7. **Line only in Actor 1 Script**, never in the image prompt or the Video Prompt.
8. **Match clips by Video ID** (Details), never by title.
9. **Retries:** two per scene, four per video. Check My AI Videos before resubmitting.
10. **Report only what you saw.**

## Live verification
One full run on a pre-release VideoExpress 4.0 on 2026-12-23 (Stop Waiting for Motivation, 7 scenes, generated character; exported 46.25 s, 1080×1920, 0 retries). Not yet verified: the production server, the "my photo" path, other languages, lengths above 46 s, the out-of-credits path.

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk used by this workflow
- `references/script-character-and-prompts.md`: scene count, the wave, the four fixed texts, prompt forms
- `references/edit-trim-and-export.md`: clip matching, timeline, trims, save and export
