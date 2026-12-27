**English** | [Español](HISTORY.es.md) · [Project index](README.md)

# Vealtrix Home · Project history

I reconstructed these December 2026 tests from notes and screenshots. Dates reflect when I documented each milestone. I haven’t recovered the original code for each date.

## December 6 · Initial design

Two phrases inspired this project — “Ya llegué” (I’m home) and “A dormir” (Time for bed). I wanted to combine lighting changes with spoken replies.

## December 12 · Device selection

I chose two bulbs and a smart plug to test compatibility before expanding the system.

## December 13 · Home Assistant and the first scene

- I got Home Assistant OS running in VirtualBox on Windows.
- I tested two bulbs and a smart plug through Smart Life and Tuya, then added two Samsung TVs.
- I saved and tested the “Ya llegué” scene with two lights. Then I ran the automation that activates the scene and prepares a welcome message.
- I started installing Whisper.

## December 14 · Voice control

- I integrated Whisper for speech recognition and Piper for speech synthesis, then tested Assist on mobile devices.
- I regained dashboard access after a network interruption and reviewed the VM resources because transcription was slow.
- I heard a spoken reply when I said “Ya llegué”.
- I configured “A dormir” to switch off two lights and say goodnight. Adding “adormir” as an alternative trigger handled a transcription variant. I confirmed the spoken reply and still need to verify both lights.

## December 15 · Connectivity

A TV lost connectivity. It had recovered by December 18. The cause remains unknown.

## December 18 · Lighting, voice and TV

| Test | Result |
| --- | --- |
| On-device transcription on iPad, Colombian Spanish | The first response felt faster. I didn’t measure latency. |
| Launch Assist with “Dante” | The first attempt worked. Later attempts were intermittent. |
| “Modo relax” | The Assist test worked with warm bedroom lighting at 20% brightness. |
| TV control | I adjusted the volume from Home Assistant while the TV was on. |
| Wake on LAN | I linked the button, but the TV stayed off during the test. |
| “Modo película” (Movie mode) | Proposed for the living room. Implementation and testing are pending. |

## December 26 · Documentation

I published the Vealtrix profile on GitHub, reconstructed the automation milestones and identified the remaining tests.

## Next tests

- [ ] Measure voice activation separately from routine execution.
- [ ] Check both lights after “A dormir”.
- [ ] Test movie lighting independently of TV power control.
