The first step to convert the espeak-ng project to an __Arduino library__ was quite easy. I just needed to move the files into the src directory, so that they can be found by Arduino and delete some implementation files, that were disturbing. 

The project was compiling now, but nothing was working yet. There were the following __major challenges__:

- The project is reading and processing an undefined number of __configuration files__ with the C API. 
- For the __audio output__ the project was using __pcaudiolib__.
- The program was crashing with __memory errors__
- The C++ API was not producing any audio output

## Handling The Audio Output

This was quite straight forward. All I needed to do was to provide some pcaudiolib implementation. As a first thought I planned to integrate the AudioTools library, but I did not like the idea of having this specific dependency. In the end I decided to provide an API which is based on __Arduino Streams__. We can register any Arduino Stream as output and can query the audio parameters:

The relevant new methods are:
```
  audio_info espeak_info = espeak_get_audio_info();
  espeak_set_audio_output(&stream);

```

## Handling Configuration Files

The ESP32 provides a __virtual file system__, so we can use the regular C file API together e.g. with an SD card. However I soon realized that the data is loaded into RAM and it is just too big! 

Here is the minimum required data for the __english language__:

size   | file
-------|----------
166916 |en_dict
  2040 |intonations
   140 |lang/en
550424 |phondata
 39062 |phonindex
 55764 |phontab

The best place to store this constant information is in PROGMEM. I therefore created a new project https://github.com/pschatzmann/arduino-posix-fs with the goal to provide an API to __access the PROGMEM data with the regular file operations__. 

Here is the syntax to make the data available as files:
```
  file_systems::FileSystemMemory fsm("/mem"); // File system data in PROGMEM
  // setup min file system
  fsm.add("/mem/data/phontab", espeak_ng_data_phontab,espeak_ng_data_phontab_len);
  fsm.add("/mem/data/phonindex", espeak_ng_data_phonindex,espeak_ng_data_phonindex_len);
  fsm.add("/mem/data/phondata", espeak_ng_data_phondata,espeak_ng_data_phondata_len);
  fsm.add("/mem/data/intonations", espeak_ng_data_intonations,espeak_ng_data_intonations_len);
  // add language specific files
  fsm.add("/mem/data/en_dict", espeak_ng_data_en_dict,espeak_ng_data_en_dict_len);
  fsm.add("/mem/data/lang/en", espeak_ng_data_lang_gmw_en, espeak_ng_data_lang_gmw_en_len);
```
The espeak-ng application the accesses this information via regular file operations, and by the preferred way with mem_map() which provides a pointer to the data:
```
size_t result_size;
uint8_t* mem_map("/mem/data/phontab", &result_size);
```

## Program Crashes

I could identify the root cause of the crashes to the use of big data structures on the stack. So I needed to perform quite some optimizations that are activated with #define ESPEAK_STACK_HACK 1 in config.h
The standard workaround was to __move the big data structures from the stack to the heap__. 

I also changed the provided fixed arrays as const, to make sure that they are stored in PROGMEM.

## The API

ESpeak provides a [Functional API](https://pschatzmann.github.io/arduino-espeak-ng/docs/html/speak__lib_8h.html), so I decided to add a simple [C++ API](https://pschatzmann.github.io/arduino-espeak-ng/docs/html/class_e_speak.html) on top of it.

Here is the [Arduino Example](https://github.com/pschatzmann/arduino-espeak-ng/blob/main/examples/espeak-arduino/espeak-arduino.ino) that is using my __Arduino C++ API__. Here I was running into some really strange issue: On the Desktop and on PlatformIO it was working as expected, but in Arduino it did not work. It was pretty nasty to resolve this since I needed to add plenty of println() statements to find which method was causing the issue: It turned out that the espeak-ng FindReplacementChars() method was running into an endless loop. 

I still don't know the root cause, but I added some additional break logic to prevent the issue.


## Conclusion

The undertaking turned out to be __much more difficult than initially thought__, but I am __happy__ that it is finally __working now__...

