# CyberWatch National & Global — approved R3 outro template

Status: **Approved by Blitz, 2026-12-17.** Do not redesign or substitute branding.

## Master asset

Expected companion file: `CyberWatch_NG_Outro_TEMPLATE_R3_SILENT.mp4` (silent, approved R3 video stream copied without re-encoding).

- 1920 × 1080, 24 fps, H.264, yuv420p
- 283 frames / 11.791667 seconds; no audio stream
- Frames 0–167: approved CyberWatch cover (7 seconds).
- Frames 168–282: original connection-logo animation (4.791667 seconds).
- SHA-256 of silent master: `6c75357002627d3108ef0548e08b16c73d70e0517bd66ce9b6c3c3d7e40e3d31`
- SHA-256 of encoded video stream (FFmpeg hash muxer, stream copy): `c49373616ca6f91e9c5bcc68f691e42a12227bb528bc8741eb38b748cf6ffbd4`

**Binary status:** The exact silent master was prepared and verified locally. The MP4 companion is not yet committed to this repository; this file is the version-controlled template specification, not a substitute render.

## Approved source references

- [CyberWatch website cover](../assets/images/1000072026.webp). The exact R3 cover uses the user's approved attached image (1000072214.jpg, SHA-256 `34777eb64ce376aea71ebcaa8b87245e83d41b7f08dab72bbc1610693919bb65`); do not replace its framing with a different version.
- [Original animated connection logo](https://github.com/blitzwaresolutions/bws/blob/main/img/bwslogoConn.mp4).

## Mandatory reuse rules

1. Keep story-specific visuals on screen until the final news story finishes. Never show the closing cover during news coverage.
2. Show the approved CyberWatch cover only when the spoken closing statement begins ("That's your CyberWatch ... update for ..."). Keep it visible through the entire spoken date.
3. Cut to the original connection-logo animation at the onset of "BlitzWare Solutions", and synchronize the animation with "Connecting you to the future." Locate both spoken cues in each new approved narration; adjust visual timing as needed rather than applying a fixed episode timestamp.
4. Use the approved silver circuit-padlock shield only. No BlitzWeather logos, generated replacements, or regenerated closing artwork.
5. The template must contain no narration, music or other audio. Use each episode's separately approved narration; do not bake an old date into the audio or visuals.
6. R3 timing is the approved reference, not a requirement to force subsequent narration into the same duration. Verify the final rendered transition against actual speech before review.
7. No public episode numbers in video titles. Production numbers are internal filename identifiers only.

If recovering a master from the approved R3 review file, strip audio without re-encoding:

```sh
ffmpeg -i CyberWatch_NG_004_Outro_PREVIEW_R3.mp4 -map 0:v:0 -c:v copy -an -movflags +faststart CyberWatch_NG_Outro_TEMPLATE_R3_SILENT.mp4
```

Verify that the output has only a video stream and that the encoded video stream hash matches the reference above. Do not use the rejected R1/R2 or generated BlitzWeather-branded designs.
