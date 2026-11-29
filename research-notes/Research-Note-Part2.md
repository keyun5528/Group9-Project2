# Research Notes: Part 2 (How It Works & Limitations)

## How it works
- **Text:** The AI picks each next word using probabilities. SynthID uses a secret key to slightly nudge those probabilities, leaving a hidden statistical pattern. A detector checks for that pattern.
- **Images and video:** One neural network makes tiny pixel changes people can't see. A second one detects them. Every video frame is marked.
- **Audio:** The sound is turned into a spectrogram, the watermark is added, then it is turned back into audio.

## Limitations
1. Heavy paraphrasing or translation weakens the text watermark.
2. Strong edits (filters, re-encoding, pitch or speed changes) can damage image, video and audio watermarks.
3. It only detects content from companies that use SynthID (Google, OpenAI, NVIDIA, Kakao). No watermark does not mean human-made.
4. Some researchers claim they can remove it (the reverse-SynthID project, April 2026). This is a claim, not confirmed by Google.

## Sources
- Google DeepMind blog: https://deepmind.google/en/blog/watermarking-ai-generated-text-and-video-with-synthid/
- DataCamp guide: https://www.datacamp.com/tutorial/synthid
- InfoQ (Oct 2026): https://infoq.com/news/2026/10/synthid-watermarking-detector
- eWeek (Oct 2026): https://www.eweek.com/news/googles-synthid-detector-goes-public-with-openai-and-nvidia-support/
- GIGAZINE (Apr 2026): https://www.gigazine.net/gsc_news/en/20260413-reverse-synthid
