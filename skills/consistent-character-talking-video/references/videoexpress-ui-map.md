# VideoExpress 4.0 UI map (talking video)

Checked on a pre-release VideoExpress 4.0, 2026-12-23. Labels are the visible text.

## Generator: Create with AI → Create Video From Prompt
- **Image Prompt** box; **Video and Audio Prompt** box ("New Multi-Shot" label above it).
- **Image Type** select (Human). Aspect buttons (Vertical 9:16).
- Checkboxes: **Use Creative mode**, **Automatically enhance my image prompt** (re-ticks itself whenever the Image Prompt is typed into), **Use Consistent Character**, **Lipsync HD Video**, **Narration Video**, **Share this in the public gallery** (ticked by default on first open), **Advanced Mode**.
- Advanced Mode options: **Automatically enhance my video prompt**, **Video Only (No Sound)**, **Manual Video Length** slider 3–10 s.
- Buttons: **Use Library**, **Use Character**, **Use Place**, **Enhance Prompt** (rewrites the Image Prompt; not used), **Create Image**, **+ Consistent Character**, **Create Video**.
- **Create Image** returns one picture as the active slide of the result strip; slider arrows step through older ones; the selected picture's ID shows at the bottom.
- Hover icons on a picture: zoom, **Save Image** (→ My AI Images), **Save character** (person icon → Title → My AI Characters), Save place, delete.
- **Use Character** → Select Character (Newest, search) → pick → **Choose**: ticks Use Consistent Character and fills the next empty reference slot.
- After Create Video the bottom of the dialog shows **Video: <id>**.

## Lipsync HD
- Ticking **Lipsync HD Video** (real click) greys out the Video and Audio Prompt and hides Advanced Mode. Set Manual Video Length before ticking it.
- The dialog holds two Create Video buttons; only one is visible at a time. With Lipsync HD on, the visible one opens **Create Lipsync Audio**.
- Create Lipsync Audio tabs: **Text**, Text to Speech, CloneVoice.ai, Voice Recording, Import Audio. The **Text** tab has **Video Prompt**, **Actor 1 Script**, **Add Actor 2**, "Total characters", **Create** and **Close**. Scripts must stay under 100 characters.
- Requested 8 s → clips of 6.58 or 7.29 s.

## Messages
- "Please create scripts for the actors." → Lipsync HD toggled without a real click, or an empty script.
- "Please wait until your existing videos are generated…" / "up to … in parallel" → too many clips rendering; nothing was created.
- "The generation of your AI Video has been successfully completed." + Show me → toast; wait for it to go.

## Media Library
My AI Characters, My AI Images, My AI Places, My AI Videos. Video cards are titled with the rewritten prompt ("Starting from the opening frame, …"). Right-click: Play, Download, **Add to Timeline**, **Details** (Video ID), Redesign, Fix Video, Voice Changer, Save Audio, Save Last Frame, Organize, Delete, Create work copy, Share.

## Editor
Top bar: **New**, **Open**, **Save** (arrow → **Save Project As**), **Export Video**, **My Videos**. Canvas **Landscape 16:9** / **Vertical 9:16**. Timeline clip right-click: Properties, Resize and move, Voice Changer, Save Audio, **Separate Audio and Video** (Confirm → Yes; audio goes to track 2), Transition In/Out/Between, Add voiceover, **Delete**. Track row: **Auto Align Clips**, lock, mute, show, trash (deletes the whole track). Save on an empty project: "Your project is empty."

## Export
Export Video dialog: File name, Quality (High), Resolution (FullHD), Format (mp4), **Create**. Toast: "Your movie creation is currently number 1 in the queue." **My Videos** lists exports with Play, Download, Delete and a storage notice (50 days on 2026-12-23).
