
# Part 2 Script: How SynthID Works & Its Limitations

## How it works 

So how does SynthID actually work? For text, a language model picks each next word based on probabilities. SynthID uses a secret key to nudge those probabilities very slightly, which leaves a statistical pattern that readers can't see, but a detector can measure. For images and video, one neural network makes tiny changes to pixel values, and every video frame is marked. A second network later looks for that signal. Audio is handled through a spectrogram.

## Limitations

But it isn't perfect. Heavy paraphrasing or translation can weaken the text watermark, and aggressive edits can damage image and video watermarks. SynthID Detector also only finds content from partners that use SynthID, such as Google, OpenAI and NVIDIA, so no watermark does not prove something is human-made. And researchers have already published tools that claim to strip the watermark.



