The first step to convert the espeak-ng project to an Arduino library was quite easy. I just needed to move the files into the src directory, so that they can be found by Arduino and delete some implementation files, that were disturbing. 

The project was compiling now, but nothing was working yet. There were the major challenges:

- The project is reading and processing quite a few configuration files. 
- For the audio output the project was using pcaudiolib.
- Program crashes with memory errors

## Handling The Audio Output
This was quite straight forward. All I needed to do was to provide some pcaudiolib implementation. As a first thought I planned to integrate the AudioTools library, but I did not like the idea of having this specific dependency. In the end I decided to provide an API which is based on __Arduino Streams__. We can register any Arduino Stream as output and can query the audio parameters:

The relevant new methods are:
```
  audio_info espeak_info = espeak_get_audio_info();
  espeak_set_audio_output(&stream);

```

## Handling Configuration Files
The ESP32 provides a __virtual file system__, so we can use the regular C file API together e.g. with an SD card. However I soon realized that the data is loaded into RAM and the data is just too big. Here is the minimum required data for the english language:

size   | file
-------|----------
166916 |en_dict
  2040 |intonations
   140 |lang/en
550424 |phondata
 39062 |phonindex
 55764 | phontab


