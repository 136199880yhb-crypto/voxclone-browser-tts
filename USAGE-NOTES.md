## Usage Notes and Practical Boundaries
### Capability Overview
VoxClone is a browser-based text-to-speech (TTS) and voice-cloning tool. Its available resources and constraints include:
- 318 general-purpose preset voices.
- 142 languages and accents, including 10 dialect accents.
- 5 pause rhythms and 13 voice actions.
- 747 human voice recordings covering 15 languages and 8 scenario categories.
- A maximum input length of 800 characters per request.
- MP3 as the only export format.
- Voice cloning with reference audio starting at 5 seconds.
- No registration requirement, unlimited usage, and free access.
- Generated audio belongs to the user and can be used commercially.
Fine-grained generation settings include a CFG range of 1.5–2.5 and a recommended inference step count of 10. These values are configuration references, not guarantees of consistent output quality across voices or languages.
### Suitable Use Cases
- Short-form narration, announcements, and basic instructional audio.
- Multilingual voice previews and dialect-oriented content experiments.
- Voice-cloning tests using short, clean reference recordings.
### Unsuitable Use Cases
- Long-form generation requiring a single request beyond the 800-character limit.
- Workflows that require WAV or other non-MP3 exports.
- Production requiring precise voice acting, guaranteed pronunciation, or professional audio post-processing.
### FAQ
Q: Can VoxClone process long scripts in one request?

A: No. Each request is limited to 800 characters, so longer scripts require segmentation.

Q: Does a 5-second reference recording guarantee a good voice clone?

A: No. Five seconds is the minimum reference length; recording clarity and source quality still matter.

Q: Is VoxClone suitable for professional audio delivery?

A: It can support lightweight narration workflows, but projects requiring detailed audio control or non-MP3 formats need additional tools.
