# xmaplib_keyboard

A C++20 library that maps game controller buttons to actions, such as keyboard keys.

## What it does

- `XMapLib_Keyboard/` holds the library headers: a translator that takes the currently pressed button codes and returns what actions to start, repeat, or stop (`KeyboardTranslator.h`, `ControllerButtonToActionMap.h`), mapping builders, stick direction and polar helpers, and an overtaking filter (`KeyboardOvertakingFilter.h`).
- Uses C++20 concepts and ranges. Input is plain integer button codes, so it is not tied to one controller API.
- `TestKeyboard/` has the native unit tests. `XMapLib_Utils/` has helpers for sending input, timing, and logging.
- Uses [DelayManagerProj](https://github.com/calebtt/DelayManagerProj) as a git submodule for timing.
- The core was later split out as a CMake library in [StreamToActionTranslator](https://github.com/calebtt/StreamToActionTranslator). See also [XMapLib](https://github.com/calebtt/XMapLib).

There is more documentation on the project's wiki.

## Tech stack

C++20, Visual Studio solution (latest C++ standard).

## Build

```bash
git clone --recurse-submodules https://github.com/calebtt/xmaplib_keyboard.git
```

Open `XMapLib_Keyboard.sln` in Visual Studio 2022 and build the library and the `TestKeyboard` project.

## License

Unlicense (public domain), see [LICENSE](LICENSE).

## Status

Working library, tests included. Windows and Visual Studio oriented.
