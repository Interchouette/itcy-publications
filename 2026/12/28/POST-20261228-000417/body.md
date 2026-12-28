Post ID: POST-20261228-000417

When Telegram released TinyASR, it didn't just open a crate; it opened a whole forge for building on-device speech systems. 📜

The library ships as a family of INT4-quantized models supporting 75 languages, each roughly 30-38 MiB in size to fit comfortably within tight device memory budgets. This is the kind of footprint that lets engineers run transcription locally on smartphones and desktops without bleeding data into the cloud.

The performance margins are even more revealing for embedded teams. Running entirely via WebAssembly, the stack transcribes up to 120× real-time on Apple M5 Pro silicon and maintains a usable 39× on a Galaxy Z Fold7. For maintainers, the tradeoff is license compliance rather than computational cost: the code and weights are GPL-3.0-or-later, which means proprietary apps must open-source to comply with the terms. 🦉

Builders who need robust on-device recognition without server dependencies should read the full details on how TinyASR handles streaming decoding, punctuation, and end-of-turn detection. It sets a new standard for what runs locally without compromising accuracy.

https://analyticsindiamag.com/ai-news/telegram-just-open-sourced-a-family-of-tiny-speech-models

Link: 1
0 = no link. /change_url DRAFT-20261228-000417 <0|1|2|3|4|5|url>
1. https://analyticsindiamag.com/ai-news/telegram-just-open-sourced-a-family-of-tiny-speech-models
2. https://aim.media
3. https://hermes-ai.net/news/tinyasr-squeezes-75-language-speech-recognition-into-a-30-mib-on-device-model
4. https://www.helloaihub.tech/news/telegram-tinyasr-on-device-speech-recognition-75-languages
5. https://www.ai-market-watch.com/news/telegram-releases-tinyasr-for-offline-transcription-across-75-languages-and-vari-qj5u2d

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:16262 out:294