# IeumOffice model mirror

A second place to download the speech models that IeumOffice voice notes use on the device.
The app first downloads them from their original pages and asks here only when those do not answer.
Every file is checked against its SHA-256 before it is used.

Files are attached to the releases of this repository, unchanged.
The two files of the transcription model are the same model in two sizes: computers use the first, phones the second.

| File | Bytes | SHA-256 | Source (pinned commit) | Licence |
|---|---|---|---|---|
| `cohere-transcribe-2.0-nano-Q5_K_M.gguf` | 385788960 | `b4777c482d026ef4f9b9df26692e41abf0a214cf4324ebbee86756e97c16286f` | [handy-computer/cohere-transcribe-2.0-nano-gguf@e964315](https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf/tree/e964315c3683c5c767418452ccce0819f455ac11), a GGUF conversion of [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | Apache-2.0 ([text](LICENSE-cohere-transcribe-2.0-nano-Apache-2.0.txt)) |
| `cohere-transcribe-2.0-nano-Q8_0.gguf` | 527797280 | `2afb16bce03e75f2c25aefc3dbc0eaba8734a98a6ddb3bba50147d6b6fcbcd89` | [handy-computer/cohere-transcribe-2.0-nano-gguf@e964315](https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf/tree/e964315c3683c5c767418452ccce0819f455ac11), a GGUF conversion of [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | Apache-2.0 ([text](LICENSE-cohere-transcribe-2.0-nano-Apache-2.0.txt)) |
| `Nemotron-3-Diarization-Q8_0.gguf` | 108664384 | `8bb6dbb3de10c94f2b413e83e0219f6a7c4a86e3a9be3074e2b46e17b9770028` | [handy-computer/Nemotron-3-Diarization-gguf@dfb4385](https://huggingface.co/handy-computer/Nemotron-3-Diarization-gguf/tree/dfb4385f5adcd8a108821404b787dbf3835b4590), a GGUF conversion of [nvidia/Nemotron-3-Diarization](https://huggingface.co/nvidia/Nemotron-3-Diarization) | OpenMDW-1.1 ([text](LICENSE-Nemotron-3-Diarization-OpenMDW-1.1.txt), [notice](NOTICE-Nemotron-3-Diarization.txt)) |
| `silero-vad-v6.2-F32.gguf` | 1241056 | `0d871a800c420fdd5d1b17a3aea4296d1c39608f0ff4a9295eb76457eb1c88e6` | [handy-computer/silero-vad-v6.2-gguf@a9b2d61](https://huggingface.co/handy-computer/silero-vad-v6.2-gguf/tree/a9b2d61c20ae4ddf3644edb34969e8185a485448), a GGUF conversion of [Silero VAD](https://github.com/snakers4/silero-vad) | MIT ([text](LICENSE-silero-vad-MIT.txt), [notice](NOTICE-silero-vad.txt)) |

The models belong to their authors. This repository only keeps copies so that the app keeps working if an original page moves.
