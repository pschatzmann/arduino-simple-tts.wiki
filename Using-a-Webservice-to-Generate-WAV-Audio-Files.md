
It was quite tedious to prepare the mp3 audio files and I was looking for a better way to generate them. For the following examples I was relying on [MozillaTTS](https://github.com/mozilla/TTS) that was running on a Raspberry Pi. The files are generated on a SD drive:

- sd-initial-load demonstrates how to generate the audio files for the numbers and time support
- sd-initial-load-long demonstrates hwo you could generate any type of input

To use this new data just replace ```AudioDictionary dictionary(ExampleAudioDictionaryValues);``` with  ```AudioDictionarySD sd("/tts","wav"); ``` 
and replace ```MP3DecoderHelix mp3;``` with ```WAVDecoder wav``` in the sketches that do output speech.
