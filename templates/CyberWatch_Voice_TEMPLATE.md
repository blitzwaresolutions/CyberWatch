# CyberWatch voice production template

Mandatory across all CyberWatch productions (updated 2026-12-26).

## Narration

- **Breaking News only:** Brian (ElevenLabs voice ID `nPczCjzI2devNBz1zQrb`), model `eleven_multilingual_v2`, speed 1.05.
- **Regular CyberWatch reports:** Mike (Michael), BlitzVoice TTS; approved Michael baseline native speed 1.15. This includes National & Global, Outage Report, Home Desk, Industry Watch, The Bigger Picture / Weekly Review, Daily Blitz, and Specials unless explicitly overridden by Blitz.
- Set the engine-specific speed explicitly; never apply a second playback-speed adjustment. Verify the selected voice and pace before generating. Do not silently substitute Brian for Mike if BlitzVoice TTS is unavailable.
- Delivery: natural professional news cadence, not audiobook, robotic, or sales-pitch delivery. Script approval precedes generation; audio approval precedes visual production.

## Reusable audio sign-off

### Michael — approved R5 master (December 18, 2026)

- Reuse `BWS_Outro_Michael_TEMPLATE_R5.wav` unchanged for all Michael productions. Approved by Blitz after listening to R5. Native Kokoro `am_michael`, speed 1.00 (main narration uses native 1.15), 24 kHz mono PCM, 3.828667 seconds.
- Exact synthesis input: `BlitzWare Solutions.\n\nConnecting Yoou.\nTo the future.` The elongated You and sentence break are intentional. No gain boosts, time stretching or extra inserted pauses. Do not regenerate per episode.
- WAV SHA-256: `1ab753281bd7b2ce4fb134514e353dccfcf50eaeeb0d54d6cf4714a08a39ec0f`.
- MP3 SHA-256: `d1a6810f6d0f8052a5d7068df01e91da6ea6cdf0f3052f73d560cbf9976c0a9c`.
- Permanent verified binary backup: [BlitzVoiceTTS / assets/outros/michael/r5](https://github.com/blitzwaresolutions/BlitzVoiceTTS/tree/main/assets/outros/michael/r5). Original synthesis artifact 17202072991 archived without re-rendering; WAV and MP3 checksums verified by the archive workflow. Preserve the exact master; do not substitute a fresh rendering.
- Append the approved lossless master to the original narration WAV after the dated close, then encode the complete MP3. No repeated company tagline.

### Brian — Breaking News only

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

## Standing owner authorization — Brian Breaking News only (2026-12-22)
Brian recordings are approved for Breaking News only. Routine episode audio generation in ElevenLabs at native 1.05 using the approved Brian voice and multilingual v2 model is authorized without a separate audio-generation or per-run routine credit approval. Use one necessary take, record consumption and prevent duplicate charges; no new purchases or other paid services authorized. This narrowly supersedes conflicting narration approval language for Brian Breaking News only; retain editorial accuracy, exact archived sign-off identity verification, audio QC and final video/publication approval gates.

## Owner-approved Michael pace — 2026-12-26
Default regular Michael narration is native Kokoro am_michael 1.15×. Do not double-adjust new recordings. The Bigger Picture 002 R2 is the explicitly approved pitch-preserving adjustment of the original native 1.10 recording to effective 1.15; retain its exact approved revision. Preserve all existing reusable outro masters unchanged, including Extended R1 CTA at 1.10 and R5 sign-off at 1.00. Brian remains native 1.05 for Breaking News only. No published episode changes or approval-gate changes.
