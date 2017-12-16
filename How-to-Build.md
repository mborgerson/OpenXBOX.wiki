You'll need CMake, SDL, and Unicorn. This should work anywhere with a bit of
work.

```
$ brew install cmake sdl2 unicorn
$ mkdir build; cd build
$ cmake .. && make
$ ./openxbox executable.xbe
```