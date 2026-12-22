# Building CoD3Recomp from Scratch (Windows)

A step-by-step guide for building the [hovg-N8/CoD3Recomp](https://github.com/hovg-N8/CoD3Recomp) fork, a static recompilation of Call of Duty 3 (Xbox 360) that runs natively on Windows PC.

> **Who this is for.** Gamers who have never compiled anything and developers who just want the exact sequence. Every step says what it does, the command to run, and what you should see. If you can copy and paste, you can do this.

> **Legal.** No game files are included. You need your **own legitimate Call of Duty 3 (Xbox 360) disc image**.

> **Which repo?** This guide was written against [hovg-N8/CoD3Recomp](https://github.com/hovg-N8/CoD3Recomp) and was also used with [Whitetigercub/COD3RECOMP-ENHANCED](https://github.com/Whitetigercub/COD3RECOMP-ENHANCED). To use the second one, replace the clone URL in Step 2 with its address (and `cd` into its folder name). Forks can change between versions, so check that the repo has the same `tools\patches\XenonRecomp.patch` and `scripts\recompile_level.ps1` files the steps rely on. If it doesn't, follow that repo's own README.

---

## Contents

1. [How it works (the 60-second version)](#1-how-it-works-the-60-second-version)
2. [Requirements](#2-requirements)
3. [Step-by-step build](#3-step-by-step-build)
4. [Running the game](#4-running-the-game)
5. [Troubleshooting](#5-troubleshooting)
6. [Quick reference: the whole sequence](#6-quick-reference-the-whole-sequence)

---

## 1. How it works (the 60-second version)

The Xbox 360 runs PowerPC code, and your PC does not. This project **translates** the game's code into C++ ahead of time, then compiles it into a normal Windows program.

That translation has several stages, and each one has to happen in order:

| Stage | What it produces | Why it matters |
|---|---|---|
| Patch the recompiler | A fixed translator | The stock tool crashes on things the game does |
| Extract your disc | A `game` folder | Holds the game data and the 15 mission DLLs |
| Recompile `default.xex` | The main engine code | The core of the game |
| Recompile the 15 level DLLs | Each mission's script code | Without these the final link fails |
| Build the host | `CoD3.exe` | The Windows program that runs it all |
| Add FFmpeg | Menu and in-game sound | Without it, only the videos have sound |

The build takes a while (the recompile steps are the slow part), so start it when you can leave the PC alone.

---

## 2. Requirements

### Software

| Tool | Notes |
|---|---|
| **Windows 10/11, 64-bit** | |
| **Visual Studio** (Community is fine) or **Build Tools** | Install the **"Desktop development with C++"** workload and a Windows SDK. This also provides Ninja. |
| **LLVM / Clang** | Provides `clang-cl`. Clang is required, not optional. |
| **CMake 3.20+** | |
| **Git** | |
| **Python 3** | Used by the project's helper scripts. |
| **xdvdfs** (`xdvdfs-cli`) | Extracts files from the Xbox 360 disc image. |
| **FFmpeg shared build, 8.x** | For sound. See [Step 9](#step-9-set-up-ffmpeg-for-sound). |

### Hardware

- A GPU with Direct3D 11 support.
- A CPU with **SSE4.2** (x86-64-v2). AVX2 is not required.
- Plenty of free disk space: several GB for the extracted disc plus the build output.

### Your game

- A disc image (`.iso`) of **Call of Duty 3 for Xbox 360**.

---

## 3. Step-by-step build

> **Where to type commands.** Always use an **x64** Visual Studio shell (see Step 1). A normal PowerShell window or the default "Developer PowerShell" shortcut often targets 32-bit and fails with confusing errors.
>
> **Run commands from the repo folder** unless a step says otherwise.

### Step 1: Open an x64 developer shell

Open **"Developer PowerShell for VS"** from the Start menu, then switch it to 64-bit:

```powershell
& "C:\Program Files\Microsoft Visual Studio\<version>\Community\Common7\Tools\Launch-VsDevShell.ps1" -Arch amd64 -HostArch amd64
```

Replace `<version>` and `Community` to match your install (for example `2022` or `18`, and `Community`, `Professional` or `BuildTools`).

**Check it worked:**

```powershell
$env:VSCMD_ARG_TGT_ARCH
Get-Command ninja, clang-cl, cmake, python, git
```

- The first line must print `x64`.
- All five tools must be listed. If `clang-cl` is missing, add LLVM to PATH for this session: `$env:PATH += ";C:\Program Files\LLVM\bin"`.

> **Why this matters.** If the shell is 32-bit, the compiler test fails with `undefined symbol: mainCRTStartup`.

#### Step 1b: Find where LLVM is installed (only if `clang-cl` is not found or the scripts fail)

LLVM does not always install to the same place. The default is `C:\Program Files\LLVM\bin`, but some setups use another folder, for example `C:\LLVM\bin`. First find out where yours is:

```powershell
Get-Command clang-cl -ErrorAction SilentlyContinue | Select-Object Source
Test-Path "C:\Program Files\LLVM\bin\clang-cl.exe"
Test-Path "C:\LLVM\bin\clang-cl.exe"
```

If `clang-cl` is not on your PATH, fix it with **one** of these:

**Option A: add it to PATH for this session (try this first, no files edited)**

```powershell
$env:PATH += ";C:\LLVM\bin"    # use your own LLVM bin folder
Get-Command clang-cl           # must now be found
```

This lasts only for the current PowerShell window, so repeat it each time you open a new one. To make it permanent, add the folder to your Windows PATH in *System Properties > Environment Variables*.

**Option B: change the path inside the project's script (what fixed it on one setup)**

If the build scripts still cannot find LLVM after Option A, the path may be hardcoded in a script. Find where:

```powershell
Select-String -Path scripts\*.ps1 -Pattern "LLVM"
```

Open the file and line it points to (typically `scripts\recompile.ps1`, and possibly `scripts\recompile_level.ps1` or `scripts\verify.ps1`) and change the LLVM folder to yours, for example:

```powershell
# before
"C:\Program Files\LLVM\bin"
# after
"C:\LLVM\bin"
```

Save the file and rerun the step that failed. Keep a note of what you changed: a later `git pull` can overwrite the edit or report a conflict. To check what you changed, run `git diff scripts`.

---

### Step 2: Download the source

```powershell
git clone --recursive https://github.com/hovg-N8/CoD3Recomp
cd CoD3Recomp
git submodule update --init --recursive
```

---

### Step 3: Apply the recompiler patch (required, not automatic)

The project uses the stock XenonRecomp translator and keeps its own fixes in a patch file. **The build scripts do not apply it for you.** Without it, the game crashes with a *divide by zero* error at startup (and the game's special vector instructions are left as traps).

First, a dry run (no output means it will apply cleanly):

```powershell
git -C tools/XenonRecomp apply --check ../patches/XenonRecomp.patch
```

Then apply it:

```powershell
git -C tools/XenonRecomp apply ../patches/XenonRecomp.patch
```

**Verify:**

```powershell
Select-String -Path tools\XenonRecomp\XenonRecomp\recompiler.cpp -Pattern "case PPC_INST_DIVW:" -Context 0,3
```

You should see a `== 0` check in the divide line instead of a plain `/`.

- Two "trailing whitespace" warnings are harmless.
- Skip `XenonRecomp-mp.patch`. It is only for the separate multiplayer build.

---

### Step 4: Extract the whole disc

```powershell
xdvdfs unpack "C:\path\to\Call of Duty 3.iso" .\game
```

Replace the path with the location of your `.iso`. This creates a `game` folder inside the repo (several GB).

**Verify:**

```powershell
Test-Path .\game\default.xex
Get-ChildItem .\game\sp -Recurse -Filter *.dll
```

- The first must print `True`.
- The second must list **15 DLLs**: `saint_lo`, `blkbrn`, `chambois`, `credits`, `crssrds`, `falaise`, `forest`, `fuelplnt`, `hostage`, `island`, `laison`, `mace2`, `mayenne`, `nightd`, `stbert`.

> If `unpack` gives a syntax error, run `xdvdfs --help`. The subcommand name can differ between versions.

---

### Step 5: Stage `default.xex`

```powershell
Copy-Item .\game\default.xex .\CoD3RecompLib\private\default.xex
```

`CoD3RecompLib\private\` is a staging area for files the recompiler reads. Do **not** put the whole disc in it. The level script copies the mission DLLs there by itself later.

---

### Step 6: Build the tools and recompile the main engine

```powershell
.\scripts\recompile.ps1 -BuildTools
```

This builds the recompiler (`tools\build`) and may also generate the engine's C++ into `CoD3RecompLib\ppc\`. It is slow, so be patient.

> **Do not delete `tools\build` afterwards.** The level step in Step 8 needs it.

---

### Step 7: Build CoD3Scan

CoD3Scan is a helper the level step needs. `-BuildTools` does **not** build it.

```powershell
cmake -S tools\CoD3Scan -B tools\build-scan -G Ninja -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl -DCMAKE_BUILD_TYPE=Release "-DCMAKE_POLICY_VERSION_MINIMUM=3.5"
cmake --build tools\build-scan --parallel 8
Test-Path tools\build-scan\CoD3Scan.exe
```

The last line must print `True`.

> **Keep the quotes** around `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`. Without them PowerShell splits the argument at the dot and CMake errors out.

---

### Step 8: Recompile the 15 level DLLs

```powershell
.\scripts\recompile_level.ps1 -All -GameRoot ".\game"
```

Each mission has its own code on the disc. This step copies each DLL into `private\` and recompiles it, repeating until the output stops changing. **It is the slowest step.** It ends with a message like *"Done. Reconfigure the build (cmake)..."*.

**Verify before moving on:**

```powershell
# Every level folder should have source files
Get-ChildItem CoD3RecompLib\levels -Directory | ForEach-Object { "{0}: {1} cpp" -f $_.Name, (Get-ChildItem $_.FullName -Filter *.cpp).Count }

# Both counts should be 0 (this confirms the patch was used)
Select-String -Path CoD3RecompLib\ppc\ppc_recomp.*.cpp -Pattern "\.[us](32|64) = ctx\.\w+\.[us](32|64) / " | Measure-Object
Select-String -Path CoD3RecompLib\levels\*\*.cpp -Pattern "\.[us](32|64) = ctx\.\w+\.[us](32|64) / " | Measure-Object
```

If the divide counts are not 0, the patch from Step 3 was not applied before generation. Redo Step 3, delete `tools\build`, `CoD3RecompLib\ppc\*` and the level subfolders, then repeat from Step 6.

---

### Step 9: Set up FFmpeg for sound

The game's menu and in-game sounds are in Xbox's XMA format, decoded through FFmpeg at run time. **Without FFmpeg, the intro and mission videos still have sound, but menus and gameplay are silent.** Do this *before* the final build so the build picks up the headers.

1. **Download a shared FFmpeg Windows x64 build, version 8.x** (not "static", not a nightly):
   - gyan.dev: <https://www.gyan.dev/ffmpeg/builds/> (the `full_build-shared` release)
   - BtbN: <https://github.com/BtbN/FFmpeg-Builds/releases> (a `win64-gpl-shared` build of an 8.x release)
2. **Extract it to `C:\ffmpeg`** so that `C:\ffmpeg\bin`, `C:\ffmpeg\include` and `C:\ffmpeg\lib` exist.
3. **Check the version:**

   ```powershell
   Select-String -Path C:\ffmpeg\include\libavcodec\version_major.h -Pattern "LIBAVCODEC_VERSION_MAJOR"
   Get-ChildItem C:\ffmpeg\bin -Filter *.dll | Select-Object Name
   ```

   The major number should be **62** (FFmpeg 8.x), and the list should include `avcodec-62.dll` and `avutil-60.dll`.

> **About other versions.** The project targets FFmpeg 8.x. The build only *warns* about other major versions, and the game then looks for `avcodec-<major>.dll`. A newer version may work if its headers and DLLs match, but it is not what the author tested. If sound stays silent, use 8.x.
>
> **Installed somewhere else** (for example `C:\Program Files\ffmpeg`)? Either copy it to `C:\ffmpeg`, or set `$env:FFMPEG_DIR = "C:\Program Files\ffmpeg"` in the same window before Step 10, and copy the DLLs in Step 11.

---

### Step 10: Build the library and the game

Delete the old build folder so CMake picks up the new level sources and FFmpeg headers, then build:

```powershell
Remove-Item -Recurse -Force .\build -ErrorAction SilentlyContinue
.\scripts\recompile.ps1 -BuildLib -BuildHost
```

**In the configure output, look for:**

- `CoD3 level <name>: N recompiled translation units` for **all 15** levels. "not recompiled, skipped" means that level's code is missing (go back to Step 8).
- `CoD3: XMA decoding through FFmpeg, headers at ...`. "no FFmpeg headers" means Step 9 was not found.

The result is **`build\CoD3Host\CoD3.exe`**. This step takes a long time because of the amount of generated code.

---

### Step 11: Copy the FFmpeg DLLs next to the game

```powershell
Copy-Item C:\ffmpeg\bin\*.dll -Destination .\build\CoD3Host\
```

The game looks beside `CoD3.exe` first, then in `C:\ffmpeg\bin`. Copying makes it self-contained. (If you used a different FFmpeg folder, copy from there.)

---

## 4. Running the game

```powershell
.\build\CoD3Host\CoD3.exe --game ".\game"
```

The `--game` option points at the folder you extracted in Step 4. After the first run it remembers the path in `game.path`.

### Controls (defaults)

| Key | Action |
|---|---|
| Mouse | Look. Mouse 1 fires, Mouse 2 aims, wheel changes weapon |
| W A S D | Move |
| Space / C | Jump / crouch |
| E / R | Use / reload |
| F / V | Change weapon / melee |
| G / 4 | Grenade / smoke |
| Shift | Sprint |
| Tab / Esc | Objectives / pause |
| **F11** | Settings menu (window mode, resolution, anti-aliasing, volume, keys, HDR) |
| F12 | Screenshot |

Settings are saved in `CoD3Recomp.ini` beside the exe, and the log is `CoD3.log`. A gamepad works too.

### Confirm sound is working

Play to the main menu, close the game, then run:

```powershell
Select-String -Path build\CoD3Host\CoD3.log -Pattern "^xma:" | Select-Object -Last 4
```

Before FFmpeg every line reads `0 contexts, 0 enables, 0 packets decoded`. With it working, those numbers are above zero.

---

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `undefined symbol: mainCRTStartup` when configuring | Shell is 32-bit | Redo [Step 1](#step-1-open-an-x64-developer-shell) |
| `Invalid CMAKE_POLICY_VERSION_MINIMUM value "3"` | Unquoted `-D...=3.5` in PowerShell | Put the whole argument in quotes |
| `CMAKE_MAKE_PROGRAM is not set` / Ninja not found | Not in a Visual Studio shell | Use the developer shell, or `scoop install ninja` |
| `clang-cl` not found, or a script cannot find LLVM | LLVM is installed in a non-default folder (for example `C:\LLVM\bin`) | [Step 1b](#step-1b-find-where-llvm-is-installed-only-if-clang-cl-is-not-found-or-the-scripts-fail) |
| `CoD3Scan.exe is missing` | CoD3Scan not built | [Step 7](#step-7-build-cod3scan) |
| `XenonRecomp.exe is missing` (or similar) when running the level script | `tools\build` was deleted | Re-run `recompile.ps1 -BuildTools` |
| Link fails with `undefined symbol __imp__<level>_sub_...` | Level DLLs were never recompiled | [Step 8](#step-8-recompile-the-15-level-dlls), then delete `build` and rebuild |
| Game crashes with *divide by zero* (`0xC0000094`) | Recompiler patch not applied before generating | [Step 3](#step-3-apply-the-recompiler-patch-required-not-automatic), clear generated output, redo Steps 6 to 10 |
| Videos have sound, menu and gameplay do not | FFmpeg missing or wrong version | [Step 9](#step-9-set-up-ffmpeg-for-sound) and [Step 11](#step-11-copy-the-ffmpeg-dlls-next-to-the-game) |
| Log says `no FFmpeg headers, XMA sound will be silent` | Headers not found at configure time | Fix the FFmpeg path, delete `build\CMakeCache.txt`, reconfigure |
| Sound still silent but `xma:` counters are non-zero | Volume | Raise the sliders in the F11 menu and check Windows' volume mixer |
| `Unhandled: an exception, code 0x406D1388` in the log | Thread-naming exception | Harmless, ignore it |
| Startup banner says it "does not reach the menu" | Outdated text from the original project | Ignore it |

### Mistakes to avoid

- **Do not delete `tools\build` or `tools\build-scan` after building them.** The level script needs both.
- **Do not skip the patch.** Everything generated before the patch is unusable and must be regenerated.
- **Do not put the whole disc in `private\`.** Extract it to `game\` instead.

### Still stuck?

Gather these and open an issue on the repo:

- The first error message (not just the last line).
- The output of `$env:VSCMD_ARG_TGT_ARCH` and `Get-Command ninja, clang-cl, cmake`.
- The last 40 lines of `build\CoD3Host\CoD3.log` for run-time problems.
- Your GPU and Windows version.

---

## 6. Quick reference: the whole sequence

For people who have done it once before. Run in an **x64** developer shell, from the repo root.

```powershell
# 1. Clone and patch
git clone --recursive https://github.com/hovg-N8/CoD3Recomp
cd CoD3Recomp
git submodule update --init --recursive
git -C tools/XenonRecomp apply --check ../patches/XenonRecomp.patch
git -C tools/XenonRecomp apply ../patches/XenonRecomp.patch

# 2. Extract the disc and stage the executable
xdvdfs unpack "C:\path\to\Call of Duty 3.iso" .\game
Copy-Item .\game\default.xex .\CoD3RecompLib\private\default.xex

# 3. Tools and engine recompile
.\scripts\recompile.ps1 -BuildTools

# 4. CoD3Scan
cmake -S tools\CoD3Scan -B tools\build-scan -G Ninja -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl -DCMAKE_BUILD_TYPE=Release "-DCMAKE_POLICY_VERSION_MINIMUM=3.5"
cmake --build tools\build-scan --parallel 8

# 5. Level recompile
.\scripts\recompile_level.ps1 -All -GameRoot ".\game"

# 6. FFmpeg 8.x shared build extracted to C:\ffmpeg (manual download), then:
Remove-Item -Recurse -Force .\build -ErrorAction SilentlyContinue
.\scripts\recompile.ps1 -BuildLib -BuildHost
Copy-Item C:\ffmpeg\bin\*.dll -Destination .\build\CoD3Host\

# 7. Play
.\build\CoD3Host\CoD3.exe --game ".\game"
```

---

## Credits

- **[FrankHUN88453/CoD3Recomp](https://github.com/FrankHUN88453/CoD3Recomp)**: recompiled engine, kernel, Direct3D 11 renderer, installer.
- **[hovg-N8/CoD3Recomp](https://github.com/hovg-N8/CoD3Recomp)** and **[Whitetigercub/COD3RECOMP-ENHANCED](https://github.com/Whitetigercub/COD3RECOMP-ENHANCED)**: the fork this guide builds, with the full campaign, multiplayer and extras.
- **[XenonRecomp](https://github.com/hedge-dev/XenonRecomp)** by hedge-dev: the recompiler.
- **[FFmpeg](https://ffmpeg.org/)**: XMA audio decoding.

*This guide was assembled from a real build session on Windows. Script behavior and flags can change between repo versions, so if a step differs, trust the repo's own README and scripts.*
