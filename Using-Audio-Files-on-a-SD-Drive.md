You can also store the audio samples on a SD drive. This has the advantage that you do not waste any program memory.
All you have to do is to load the files into a subdirectory (e.g. "/tts") of the SD drive and adapt the __Dictionary class that is used in your sketch__:

```
#include "AudioDictionarySD.h"

AudioDictionarySD dictionary("/tts","mp3");
```
This indicates that the audio files are stored in the tts directory and have the extension mp3.
