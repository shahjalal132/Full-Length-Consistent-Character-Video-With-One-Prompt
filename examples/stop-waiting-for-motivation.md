# Example: Stop Waiting for Motivation

Tested 2026-12-23 on a pre-release VideoExpress 4.0. Generated character, 7 scenes, Lipsync HD, 9:16.
Result: 7/7 clips with every word right, the same face and voice in every scene, 0 retries. Exported 46.25 s, 1080×1920 (High / FullHD / mp4).

## The four fixed texts

- **BIBLE:** A 30-year-old man, medium build, light-brown skin, short black curly hair, a neatly trimmed short black beard, brown eyes, wearing a mustard-yellow knit crew-neck sweater, standing in a cosy home office with a tall bookshelf and a green plant behind him, warm lamp light from the right and soft daylight from a window on the left.
- **SHORT TAG:** the man in the mustard sweater
- **VOICE line:** Neutral American English accent, warm friendly male voice, natural conversational pace.
- **ANCHOR:** `SAM - anchor` (saved with Save character)

## Scenes

| # | Emotion | Line (characters) | Pose and hands | Real length |
|---|---|---|---|---|
| 1 | Shocked | I wasted two years waiting to feel motivated. Two whole years! (62) | right hand flat on chest | 6.58 s |
| 2 | Excited | Every January I bought new running shoes. This year, I said! (60) | holds a white running shoe at chest height | 6.58 s |
| 3 | Sad | And every February they sat in the box, still brand new. (56) | arms at sides, eyes lowered | 6.58 s |
| 4 | Surprised | Then my coach said one thing: motivation comes after you start. (63) | right index finger raised | 7.29 s |
| 5 | Angry | I was furious. Two years lost to a feeling that never came! (59) | two fists at chest height | 6.58 s |
| 6 | Happy | So I ran for two minutes. Just two. And I smiled the whole way. (63) | relaxed, warm smile | 7.29 s |
| 7 | Excited | Six months later I run every day. Start with two minutes today! (63) | points at the camera | 6.58 s |

Wave: − + − (turn) − + + → five polarity flips.

## Prompts

Reference portrait: `[BIBLE] One person, looking directly at the camera, head-and-shoulders portrait at eye level, neutral expression, lips closed, not smiling, upright relaxed posture, face fully visible and in focus, hands and props outside the frame.`

Scene image prompt (scene 4): `[BIBLE] One person, waist-up view at eye level. Eyebrows raised and eyes wide with sudden realisation, lips slightly parted, not smiling. His right index finger raised beside his shoulder, elbow relaxed, left arm resting at his side. Looking directly at the camera. No extra hands.`

Dialog Video Prompt (scene 4): `Actor 1 is the man in the mustard sweater. He says it with a surprised, curious tone, as if revealing a secret. Neutral American English accent, warm friendly male voice, natural conversational pace. Still camera, natural head movement, finger stays raised, quiet room tone.`

## What the check found

- Every picture passed. Scene 7 asked for an excited smile and came out more serious: the mouth line matters.
- Scene 2's clip: the left hand joined the shoe wearing a watch that was not in the picture. Usable, but the reason the workflow now keeps hands still and the clothing plain.
- Scene 3's voice was clearly lower (sad delivery); the other six matched closely.
- Speech started at the clip's start and ended 0.3–1.5 s before its end, so only silent tails need trimming.
- Two scenes were also made with the native dialogue fallback (Lipsync HD off, line in the prompt): every word right, same face.
