# Mental model: Bluetooth mics vs speech apps

One page for someone who knows audio basics.

- A Bluetooth headset has TWO quality modes. Output-only (A2DP) is high
  quality. The moment its MICROPHONE activates, the link renegotiates to
  the hands-free profile — narrow bandwidth plus aggressive on-device DSP.
- That DSP is tuned for continuous conversation. Short isolated words in
  silence — exactly what a drill app elicits — look like noise to it, so
  it suppresses them: word onsets vanish, sometimes whole words; the mic
  path's first moments after waking can arrive clipped or distorted.
- The browser stacks its OWN echoCancellation / noiseSuppression /
  autoGainControl on top by default. Two noise suppressors in series is
  how "twelve" becomes "of".
- No downstream software can fix this: capture architecture, gain,
  trimming, or a better ASR model all operate on samples the hardware
  never delivered.
- Fixes, in order: (1) use a wired/USB/built-in mic; keep the Bluetooth
  device as output only — that also keeps output on the high-quality
  profile; (2) if the BT mic is unavoidable, disable the browser's
  processing layer (getUserMedia constraints) so only one DSP runs;
  (3) verify with a level probe and a round-trip recognition check.
