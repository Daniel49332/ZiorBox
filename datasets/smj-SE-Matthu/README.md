# Model card for mahttu (medium)

* Language: smj_SE (Lule Saami, Sweden)
* Speakers: 1
* Quality: medium
* Samplerate: 22,050Hz

## Dataset

* URL: https://github.com/Daniel49332/ZiorBox/
* License: CC BY-NC 4.0
* Disclaimer: This voice is not a real human recording. Instead, it is generated with DigitalPhonetics' IMS-Toucan and k2-fsa's OmniVoice. In addition, the phrases that came out as incomplete were not included, hence why I only recorded about 300 samples.

## Training

Finetuned from the rdh base model (medium quality; nl_BE, one Flemish speaker, CC0), with MRD and SDP.

Default inference settings are noise_scale 0.5 and noise_w 0.333.

Requires Piper 1.5 or higher.
