# Emscripten

## Build

```
emmake make
```

## Link

```
emcc build/release/*.o -O3 -flto -o index.html -sUSE_SDL=2 -sUSE_SDL_IMAGE=2 -sSDL2_IMAGE_FORMATS=bmp,png -sUSE_SDL2_gfx -sUSE_SDL_MIXER=2 -sSDL2_MIXER_FORMATS=wav -sASYNCIFY -sASYNCIFY_IGNORE_INDIRECT -sASYNCIFY_ONLY=@../funcs.txt -sINITIAL_HEAP=48mb -sENVIRONMENT=web --preload-file romdisk/ --closure 1
```
