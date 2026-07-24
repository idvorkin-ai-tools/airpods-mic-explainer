# When AirPods Eat Your Words

**Live:** https://idvorkin-ai-tools.github.io/airpods-mic-explainer/

A real speech-recognition debugging case study, with the actual audio
evidence embedded. A flashcard PWA doing on-device ASR (Moonshine, WASM)
produced garbage on a Mac whose default mic was Bluetooth AirPods — and
near-perfect results minutes later on a USB mic. The page walks the
forensics: waveforms of the real captures, two independent ASR models
agreeing the audio contains only word fragments, a session timeline
proving timing was never the problem, and the signal chain that ate the
words (AirPods DSP → Bluetooth HFP → browser noise suppression).

- `index.html` — the whole explainer, fully self-contained (audio
  embedded as data URIs; no build step)
- `docs/research/` — the debugging notes the page grew out of
- `diagrams/` — PlantUML source for the signal-chain figure
  (rendered inline in the page; `just build-diagrams` regenerates SVG)

The subject app is [stack-picker-2](https://github.com/idvorkin-ai-tools/stack-picker-2);
its debug-bundle export (log + raw captures to a secret gist) is what made
this analysis possible.
