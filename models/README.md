# Recitation model

`ggml-quran-base-q8_0.bin` is [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran)
(Apache License 2.0, a fine-tune of OpenAI Whisper base, MIT) converted to the
[whisper.cpp](https://github.com/ggml-org/whisper.cpp) format and quantised to q8_0.
The Sakina app downloads it once to follow the reader's recitation on the device.

`ggml-quran-base-q5_1.bin` is the same model quantised to q5_1, used by earlier
builds of the app; it stays here until those builds are replaced.
