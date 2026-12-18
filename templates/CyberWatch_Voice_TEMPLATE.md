# CyberWatch voice production template

Mandatory across all CyberWatch productions (Blitz, 2026-12-17).

## Narration

- **Breaking News only:** Brian (ElevenLabs voice ID `nPczCjzI2devNBz1zQrb`), model `eleven_multilingual_v2`, speed 1.05.
- **Regular CyberWatch reports:** Mike (Michael), BlitzVoice TTS; approved Michael baseline speed 1.10. This includes National & Global, Outage Report, Home Desk, Industry Watch, The Bigger Picture / Weekly Review, and Daily Blitz unless explicitly overridden by Blitz.
- Set the engine-specific speed explicitly; never apply a second playback-speed adjustment. Verify the selected voice and pace before generating. Do not silently substitute Brian for Mike if BlitzVoice TTS is unavailable.
- Delivery: natural professional news cadence, not audiobook, robotic, or sales-pitch delivery. Script approval precedes generation; audio approval precedes visual production.

## Reusable audio sign-off

- Reference: the approved episode titled AI Assisted Cyber Attacks (identified by Blitz as having the correct delivery and pacing).
- Spoken words: "BlitzWare Solutions. Connecting You To The Future."
- Preserve the original voice, natural brief pause after the company name, and balanced emphasis. Do not regenerate this line for every episode or insert an arbitrary mid-word silence.
- Extract and verify the exact reference sign-off; retain a reusable lossless WAV master after playback approval. Its exact source recording, timing and master file remain pending verification.
- Generate episode-specific news narration and dated closing statement separately, then append the approved sign-off at its existing speed. Do not time-stretch it a second time.
- Follow [approved R3 visual outro template](CyberWatch_NG_Outro_TEMPLATE_R3.md): news visuals finish before closing cover, cover stays through spoken date, original connection-logo animation begins at the company name. Verify actual speech alignment.

No changes to the currently published episodes without explicit approval.

## ElevenLabs run naming and traceability

- Breaking News only: reusable [ElevenLabs voice template](https://elevenlabs.io/app/flows/MzThRSXXE3e4q6VcjlT2) (`CyberWatch_Voice_TEMPLATE_1.05`), with Brian and speed 1.05 explicitly configured. Replace placeholder with approved script before running; never generate placeholder text.
- For ElevenLabs Breaking News runs, create each episode flow with the exact approved internal filename stem before starting generation, e.g. `CyberWatch_N&G_004-004`. Label its narration node with the same stem. Use the corresponding approved .mp3 filename when exporting. Do not reuse an unnamed flow or overwrite a prior episode's history.
- Preserve the flow ID, session ID, generation ID, and direct edit link with the production record. These are internal tracking identifiers, not public YouTube title content.
- Check the effective voice and speed before generation; no generation until script approval. The approved sign-off is appended separately after extraction and playback verification.
