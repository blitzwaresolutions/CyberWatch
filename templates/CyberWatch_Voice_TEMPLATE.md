# CyberWatch voice production template

Mandatory across all CyberWatch productions (Blitz, 2026-12-17).

## Narration

- Voice: Brian (ElevenLabs voice ID `nPczCjzI2devNBz1zQrb`).
- Model baseline: `eleven_multilingual_v2`.
- **Speed: 1.05** for every newly generated CyberWatch narration, including National & Global, Breaking News, Outage Report, Home Desk, Industry Watch, The Bigger Picture, Daily Blitz, and any future segments.
- Set the voice speed explicitly in the generation request (`model_parameters.voice_settings.speed = 1.05` when using the ElevenLabs creative generation interface). Do not rely on a default, and do not apply another 1.05x playback adjustment to audio already generated at 1.05.
- Delivery: natural professional news cadence, not audiobook, robotic, or sales-pitch delivery. Script approval precedes generation; audio approval precedes visual production.

## Reusable audio sign-off

- Reference: the approved episode titled AI Assisted Cyber Attacks (identified by Blitz as having the correct delivery and pacing).
- Spoken words: "BlitzWare Solutions. Connecting You To The Future."
- Preserve the original voice, natural brief pause after the company name, and balanced emphasis. Do not regenerate this line for every episode or insert an arbitrary mid-word silence.
- Extract and verify the exact reference sign-off; retain a reusable lossless WAV master after playback approval. Its exact source recording, timing and master file remain pending verification.
- Generate episode-specific news narration and dated closing statement separately, then append the approved sign-off at its existing speed. Do not time-stretch it a second time.
- Follow [approved R3 visual outro template](CyberWatch_NG_Outro_TEMPLATE_R3.md): news visuals finish before closing cover, cover stays through spoken date, original connection-logo animation begins at the company name. Verify actual speech alignment.

No changes to the currently published episodes without explicit approval.
