# Findings: the AirPods mic failure

Method: the app exports debug bundles — the timestamped event log plus the
raw per-utterance capture blobs and a whole-session recording — to a
secret gist. Offline, each capture was transcribed by NVIDIA Parakeet TDT
0.6B (a much stronger ASR than the app's on-device Moonshine) as ground
truth, and the session file was burst-mapped with ffmpeg silencedetect
against the log's listen windows.

## Session A — AirPods (Bluetooth), 44s, 4 rounds, 0 usable answers

| Said | App heard (Moonshine) | Parakeet ground truth | Audio forensics |
| --- | --- | --- | --- |
| "nine" | "13" | refused (unintelligible) | peak 0.0dBFS — digitally clipped; first capture after the BT mic path woke |
| "twelve" ×2 | "O", "Of" | "Of", "Of" | only ~0.3s tail fragments survived |
| "eight" ×2 | "A", "E" | empty | bursts 0.24–0.26s; "eight" faintly present in the session file |
| "six" | "Dex" | "Sex." | 0.35s burst; ≈ degraded "six" |

Whole session through Parakeet: **"Of of eight six"** — four faint words
in 44 seconds. Burst-to-window alignment showed every speech burst landed
INSIDE a listen window: timing was never the problem; the audio content
was already destroyed upstream.

Why: an active Bluetooth mic drops the link to the hands-free profile and
runs the AirPods' own DSP; stacked with the browser's noise suppression
and AGC (both were on: `ec=true ns=true agc=true` in the log), short
isolated words surrounded by silence get treated as noise — onsets eaten,
first capture clipped.

## Session B — OBSBOT Tiny2 (USB), 10 rounds

6 clean corrects; full sentences transcribed when the speaker talked over
the drill; and the two apparent errors were HUMAN memory slips proven by
ground truth — the speaker said "uh twenty-one" (answer was 13) and
"thirteen?" (answer was 11). The recognizer was right even when the human
was wrong.

## Builder takeaways

1. Log which mic the browser ACTUALLY opened (label + settings deviceId +
   ec/ns/agc), and show it on screen — the wrong-device failure is
   invisible otherwise.
2. Export the real audio the recognizer consumed. Transcripts of garbage
   audio look like model bugs; the bytes settle it.
3. Adjudicate with a second, stronger model. When both agree on the
   garbage, the model is exonerated and the capture chain is convicted.
