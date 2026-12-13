# Dicing Knight. · Native recompilation

[English](dicing-knight.md) | [简体中文](dicing-knight.zh-CN.md)

[← All games](../README.md) · Role-playing

<img src="../assets/screenshots/dicing-knight.png" alt="Dicing Knight. · Native recompilation" width="760">

<sub>Tower-interior screenshot from the author’s native Windows build · <a href="https://github.com/aoxzh/dicing-knight-static-recomp/blob/main/README.md">Image source</a></sub>

Fight, collect items and climb towers in an early C11 recompilation of the WonderSwan Color dungeon crawler. Titles, maps and tower play are present; the author has not reached the ending.

**Platform**: Windows / Linux (X11 or headless); Android build beta has not been verified on a device

**Run**: No prebuilt package is available. First use Python 3 and recomp.py as documented to generate C from your cartridge image. On Windows, use llvm-mingw, CMake and Ninja with build_windows.ps1, then open wsnative-win.exe and choose the image. Linux uses build_x11.sh or build_linux.sh; Android requires the SDK and a source build.

**Safety**: This list has not downloaded, run or security-checked it. Get it only from the project’s official links.

**Files needed**: Your own Japanese Dicing Knight. .wsc cartridge image; the resulting build contains game-derived code and is for personal use.

**Added**: 2026-11-03

[Build instructions](https://github.com/aoxzh/dicing-knight-static-recomp/blob/main/README.md) · [Source](https://github.com/aoxzh/dicing-knight-static-recomp)

---

Games, screenshots, trademarks and linked projects retain their own rights; see [NOTICE.md](../NOTICE.md).
