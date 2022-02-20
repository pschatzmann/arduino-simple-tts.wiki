You can also store the audio samples on a SD drive. This has the advantage that you do not waste any program memory.
All you have to do is to load the files into a subdirectory (e.g. "/tts") of the SD drive and adapt the __Dictionary class that is used in your sketch__:

```
#include "AudioDictionarySD.h"

AudioDictionarySD dictionary("/tts","mp3", PIN_CS);
```
This indicates that the audio files are stored in the tts directory and have the extension mp3. The SD drive is accessed with the PIN_CS chip select pin. By default we use the [SdFat library](https://github.com/greiman/SdFat). If you add a #define USE_SD before the include "AudioDictionarySD.h", the __SD library__ is used instead.

For the example sketches I used an __AI Thinker Audiokit__:
![SD](https://pschatzmann.github.io/arduino-audio-tools/resources/audio-toolkit.png)

You can also simply use a __SD module__:

![SD](https://www.pschatzmann.ch/wp-content/uploads/2021/04/sd-module.jpeg)


