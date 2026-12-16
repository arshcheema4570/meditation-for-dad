# Third-party notices — nano-edge-tts voice (English)

The natural English voice in this app is the offline **nano-edge-tts**
(af_heart) text-to-speech model. Its runtime is vendored under
`public/vendor/nano-tts/`; the ONNX models download once from Hugging
Face (`drmhse/nano-edge-tts-standalone`), then live in the browser cache
for offline use. Inference runs with ONNX Runtime Web, loaded from the
jsDelivr CDN. Hindi is spoken by the device's built-in speech synthesis
(hi-IN) — no third-party voice is used for Hindi.

| Component | License | Source |
|---|---|---|
| nano-edge-tts model + front end (`drmhse/nano-edge-tts-standalone`) | Apache-2.0 | `drmhse/nano-edge-tts-standalone` on Hugging Face |
| af_heart voice style (Kokoro-82M voice pack) | Apache-2.0 | Kokoro-82M (`hexgrad/Kokoro-82M`) |
| ONNX Runtime Web 1.22.0 | MIT | Microsoft — loaded from jsDelivr |
