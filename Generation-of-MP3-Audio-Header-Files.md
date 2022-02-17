I used the TTS functionality of google translate to generate the mp3 files
Then I used xxd to generate a .h file from an mp3 recording:
```
xxd -i mp3file.mp3 header-file.h
```
The header files are then made available with the logic that can be found in [AudioDictionary.h](https://github.com/pschatzmann/arduino-simple-tts/blob/main/src/AudioDictionary.h)
