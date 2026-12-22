# Game Recomps

Build guides, notes and tips for **static recompilation projects**, where a console game's code is translated ahead of time into a native PC program.

> **Unofficial.** This repository contains documentation only. It is not affiliated with the authors of any project listed here. No game files, disc images, recompiled game code or compiled game executables are hosted here, and none will be accepted.

> **This is my opinionated way of doing it.** The guides here are the sequence that worked for me on my own machine, written down as I went. They are not official instructions, and other setups, tools or versions may work just as well or better. If something differs from the upstream project's own README, trust the README and let me know.

---

## What is a game recomp?

Consoles run different processors than PCs. An emulator translates the game's code *while you play*. A **static recompilation** translates it *once, ahead of time*, producing a normal PC program that runs the game's own logic natively.

The game's **data** (levels, textures, audio, videos) is not part of the recompiled program, so every project here needs **your own legitimately obtained copy of the game**.

---

## Projects

| Game | Platform | Guide | Upstream project |
|---|---|---|---|
| Call of Duty 3 | Xbox 360 | [Windows build guide](./Call_of_Duty-3_Recomp/COD3-BUILD-GUIDE.md) | [hovg-N8/CoD3Recomp](https://github.com/hovg-N8/CoD3Recomp), also used with [Whitetigercub/COD3RECOMP-ENHANCED](https://github.com/Whitetigercub/COD3RECOMP-ENHANCED) (both based on [FrankHUN88453/CoD3Recomp](https://github.com/FrankHUN88453/CoD3Recomp)) |

More will be added over time.

---

## Who these guides are for

- **Gamers** who want to play and have never compiled anything. Every step says what to type, what you should see, and what to do if you don't.
- **Developers** who want the exact sequence, the known pitfalls and the fixes, without reading through the build scripts.

Each guide is written from a real build on Windows and ends with a troubleshooting table and a quick-reference command list.

---

## Before you start

You will generally need:

- A 64-bit Windows PC with a Direct3D 11 capable GPU
- Visual Studio (or Build Tools) with the C++ workload, LLVM/Clang, CMake, Git and Python
- Your **own** copy of the game (for Xbox 360 titles, a disc image you made from a disc you own)
- Free disk space and patience: recompiling is slow

The exact tool list for each game is in its guide.

---

## Repository layout

```
.
├── README.md                       this file
└── Call_of_Duty-3_Recomp/
    └── COD3-BUILD-GUIDE.md         Call of Duty 3 (Xbox 360) build guide
```

Each game gets its own folder.

---

## Legal

- You must own the game you are recompiling. Do not ask for, link to, or share game files, disc images, keys or recompiled output here.
- Guides describe how to use the upstream projects' own tools. Project code stays under its original licenses, and the credit belongs to its authors.
- Trademarks and game titles belong to their respective owners.
- Everything here is provided as is. Build steps change as upstream repositories change, so if a guide differs from the project's own README, trust the project's README and consider opening an issue here.

---

## Contributing

Corrections and improvements to the guides are welcome:

1. Open an **issue** if a step fails. Include the first error message (not only the last line), your Windows version and GPU, and which step you were on.
2. Open a **pull request** to fix or improve a guide. Keep commands copy-pastable and say what the expected output is.
3. Guides for other recompilation projects are welcome, using the same layout (one folder per game). Documentation only, please.

Please don't submit anything that contains game data or recompiled game code.

---

## License

This repository is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), unless a file says otherwise. See the [`LICENSE`](./LICENSE) file for the full text. The license covers the guides in this repository only, not the third-party projects, tools or games they describe, which keep their own licenses.
