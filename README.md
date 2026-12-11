# Aditya Pujari

CS Ph.D. student at the University of North Texas, in the Visual Computing and Biometric Security Lab (VCBSL) with Dr. Ajita Rattani.

I work on **trustworthy audio**: watermarking voices, tracing synthetic speech back to the model that made it, and taking speech models apart from the inside (TTS internals, neural codecs, ASR). If an audio metric can be broken, I want to be the one who breaks it, then fixes it.

**Looking for a Summer 2027 internship** as a Research Scientist, Applied Scientist or ML Engineer intern in speech, audio, generative AI or AI safety. Papers, code and demos at **[adityapujari.dev](https://adityapujari.dev)**.

## Publications

- **AudioAuth: A Dual-Watermarking Framework for Robust Audio Integrity and Source Attribution**. IEEE Transactions on Biometrics, Behavior, and Identity Science (TBIOM), 2026. [[paper](https://doi.org/10.1109/TBIOM.2026.3679274)] [[code](https://github.com/pujariaditya/AudioAuth)]
- **WaveVerify: A Novel Audio Watermarking Framework for Media Authentication and Combatting Deepfakes**. IEEE International Joint Conference on Biometrics (IJCB), 2025. [[arXiv](https://arxiv.org/abs/2507.21150)] [[code](https://github.com/pujariaditya/WaveVerify)]

## Research code

- **[acoustic-abstention](https://github.com/pujariaditya/acoustic-abstention)**: teaches ASR models to stay silent on non-speech audio by fine-tuning only the encoder, decoder frozen. Hallucination at most 0.34% (from up to 100%) for Whisper large-v3 and three audio-LLM ASR models, speech WER/CER within 0.5 points. [[checkpoints](https://huggingface.co/RootAccess4Life/acoustic-abstention)]
- **[CoRA](https://github.com/pujariaditya/CoRA)**: codec-residual open-set source tracing of audio deepfakes (EnCodec residuals + frozen WavLM-Large). FPR95 0.50% vs. published 3.36% on MLAAD v5 (65 synthesis models).
- **[wavepainter](https://github.com/pujariaditya/wavepainter)**: multimodal LLM-guided diffusion for text-based speech editing. Substitution WER 3.48 vs. prior best 4.41.
- **[cond-ID](https://github.com/pujariaditya/cond-id-tts-unlearning)**: speaker unlearning in zero-shot TTS via conditioning-space identity redirection, one edit across XTTS-v2, Tortoise-TTS and IndexTTS-1.5. [[live demo](https://huggingface.co/spaces/RootAccess4Life/cond-id-demo)]
- **[AudioAuth](https://github.com/pujariaditya/AudioAuth)**: frequency-partitioned model + data watermarks for source attribution and temporal tamper localization.
- **[WaveVerify](https://github.com/pujariaditya/WaveVerify)**: FiLM generator + Mixture-of-Experts detector; zero BER under common distortions, beats AudioSeal and WavMark.
- **[HiggsAudiov2TokenizerUnofficial](https://github.com/pujariaditya/HiggsAudiov2TokenizerUnofficial)**: full PyTorch training pipeline for the Higgs Audio V2 tokenizer (HuBERT semantics + DAC + 8-layer RVQ, 960x downsampling).

## Stack

Python · PyTorch · torchaudio · Hugging Face · WavLM / HuBERT / EnCodec · diffusion models · LoRA / PEFT · multi-GPU training (torchrun) · Weights & Biases · Docker · FastAPI · ONNX · TensorRT · vLLM

## Contact

- Website: [adityapujari.dev](https://adityapujari.dev)
- LinkedIn: [linkedin.com/in/adisp](https://linkedin.com/in/adisp)
- Email: adityapujari@my.unt.edu
