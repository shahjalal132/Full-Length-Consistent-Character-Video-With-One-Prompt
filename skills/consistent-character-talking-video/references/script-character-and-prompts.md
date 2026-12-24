# Script, character and prompts

## Scene count
One scene ≈ one clip of 6.6–7.3 s, with 5–6.5 s of speech. Scenes = round(length ÷ 6.5), 5 to 14: 30 s → 5, 45 s → 7, 60 s → 9, 90 s → 14.

## Lines
45–75 characters, counted (app limit: under 100). One sentence where possible (two sentences are where words repeat or a clip fails). One idea, spoken words, numbers spelled out. Scene 1 hook names the stakes; an open loop runs to the end; the last scene resolves it and gives the call to action.

## The emotional wave
Negative: Shocked, Sad, Angry. Positive: Happy, Excited, Relieved. Turns: Surprised, Curious (count as a move toward positive). No two neighbours alike; at least three polarity flips; end Excited or Happy.
- 7 scenes: Shocked → Excited → Sad → Surprised → Angry → Happy → Excited (5 flips).
- 9 scenes: Shocked → Excited → Sad → Curious → Angry → Surprised → Sad → Happy → Excited (6 flips).
The emotion shows in the words, the face (image prompt) and the delivery (dialog Video Prompt).

## Four fixed texts
BIBLE (40–70 words: age/gender/build, face/skin, hair, facial hair, exact clothing, exact place, exact light), SHORT TAG (clothing, 4–8 words), VOICE ANCHOR, ANCHOR name. Paste unchanged. Plain solid clothing, no watch or jewellery.

## Voice anchor
One sentence, 25–45 words, designed from the character (age band, gender; from the photo when there is one) and the video's mood, pasted word for word in every speaking scene:
`[He/She] speaks in a [warmth and register] voice of a [man/woman] in [his/her] [age band], [texture], with a [accent] accent, [pace], [persona].`
- Register by age: man 20s–early 30s clear mid-range; man mid-30s–50s warm mid-low baritone; man 55+ warm, gentle mid-low baritone, slightly gravelly; woman 20s–early 30s bright, clear mid-range; woman mid-30s–50s warm, smooth mid-range; woman 55+ warm, soft mid-low, slightly husky.
- Pace and persona by topic: advice → calm and unhurried, like a mentor sharing advice; motivation → steady and confident, like a coach; story → relaxed and conversational; product → clear and friendly.
- Aim for the middle (never very deep, booming, high-pitched or raspy). No emotion words in it; emotion goes in the delivery, which never describes the pitch.
- Scene 1 sets the reference voice: regenerate it once if it plainly does not fit the anchor; later clips that sound like a different person are Audio unusable.
- Example: "He speaks in a warm, gentle, mid-low baritone voice of a man in his mid-sixties, slightly gravelly, with a neutral American accent, calm and unhurried, friendly like a grandfather sharing advice." In a pre-release test (2026-12-24) it cut the pitch spread across eight clips from about 8.6 to 3.3 semitones; one clip in eight still drifted.

## Image prompt
`[BIBLE] One person, [framing]. [Emotion on the face]. [Mouth line]. [One stable pose, each hand's job]. [Prop details]. Looking directly at the camera. [Relevant exclusion].`
Mouth lines: "lips slightly parted, not smiling", "wide excited smile", "mouth open in shock", "lips pressed together, jaw tight". Hands still during speech ("hand stays on chest").

## Dialog Video Prompt (Lipsync HD)
`Actor 1 is [SHORT TAG]. [He/She] [delivery]. [VOICE ANCHOR] Still camera, natural head movement, [hand note], quiet room tone.`
The line goes only in Actor 1 Script. No music words, no skin/sharpness/resolution words.

## Native fallback (Lipsync HD off)
Advanced: video enhancer off, Video Only off, length 6. `Use the supplied image as the opening frame. Still camera. [SHORT TAG] looks at the camera and says in English, [delivery]: "[line]" Clear lip-sync, natural blinks. Voice: [VOICE ANCHOR] Quiet room tone, no music.`
