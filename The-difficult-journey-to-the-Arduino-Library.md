The first step to convert the espeak-ng project to an Arduino library was quite easy. I just needed to move the files into the src directory, so that they can be found by Arduino and delete some implementation files, that were disturbing. 

The project was compiling now, but nothing was working yet. There were 2 major challenges:

- The project is reading and processing quite a few configuration files. 
- For the audio output the project was using pcaudiolib.

