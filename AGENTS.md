# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini and others).
Humans: start with `tomline/README.md`. Keep this file under 150 lines: only what an agent can't work out from the code.

## What this is

A fork of Mutable Instruments' Eurorack firmware. The work here is **Tomline** (`tomline/`): alternative firmware for the
Streams hardware that turns it into a pitched bass tom (BT) / low tom (LT) voice. Trigger into EXCITE 1, V/oct into
EXCITE 2, sound from OUT 1. It reuses the stock Streams drivers, calibration code and audio bootloader.

<!-- core rules v3: the same text in every project of the owner. The master is in freerider197/jackfresiasound-website: change it there first, raise the number, then copy it to every project in its docs/PROJECTS.md. Never change it in one project only: what differs goes in "This project" below, and that wins. -->
## Core rules (v3)

The owner is not a developer: short, plain answers; say what was verified and what was assumed.
**Don't ask, do.** A task is the go-ahead for all of it: issue, branch, commits, tests, push, PR. This is the owner's standing request and overrides a session's defaults ("no PR unless asked", a given branch name). Ask first only for the merge, for what can't be undone, and for what "This project" says.

**Right place?**
- `.claude/where.sh` runs when a session starts and compares it with "Runs in" below (it said nothing: run it yourself). WRONG PLACE: make that your first line to the owner, with what to pick instead, and do only what needs nothing from there.
- A site, tool or key is missing: don't guess and don't work around it. Name it and fix the environment itself (`get_environment`, then `update_environment` or `request_credential`), so the owner only approves the card.

**Start**
- One task = one issue = one session = one branch = one small PR. A new task is a new session (or `/clear`).
- No issue yet: create it first, with the goal and "done when" in 2–3 lines. Branch `claude/<issue#>-<short-topic>` from the project's base branch, made before the first commit.
- Read what the project already wrote down for this task (the issue, the map or brief, open items) before searching the code.
- Bigger job (a new feature, a refactor, many files): put a short summary of what you understood plus a rough token estimate in the issue, then do it. Don't wait for a go.
- A question gets an answer, not a build. A request that can be read two ways: take the likelier reading, say which in one line, and carry on.
- Only what was asked: no extra features, files, tests or doc rewrites. List ideas at the end.
- Work grows past the issue: create the follow-up issue yourself and finish this one.

**Don't pay twice**
- Find first (`grep -n`, small result), then read about 40 lines around it. History, data and generated files (CHANGELOG, HANDOFF, session notes, data, build output): grep only, never read whole.
- Don't re-read a file you already read this session unless it changed, and don't re-read a file after editing it to check the edit.
- Broad "where is X used?" searches go to a search subagent, so only its answer comes back.
- While working, run only the tests the change can reach; the full suite once, before the PR. Show only the end of a run (`| tail -5`).
- One best-guess version, not several variants.
- Setup that every session repeats (toolchains, packages, submodules) belongs in the environment's setup script: if you had to do it by hand, say so.

**Finish**
- Before "done": run the tests, report the count, and say what was not tested (e.g. "not tested on hardware").
- Commits: one change each, subject at most 72 characters, imperative. Never push to the default branch: open the PR ("Closes #N"), give the owner the link and ask "Shall I merge PR #N?". On the owner's yes, merge it yourself.
- **Version:** a change the owner can notice raises the version number, where "This project" says (last number: a fix, middle number: something new). No version number there: the PR number is the version. Tell the owner the number.
- One dated entry at the top of `CHANGELOG.md`, if the project keeps one.
- The owner corrects something every agent should know: propose one line for this project's `AGENTS.md`. If it belongs in every project, say "core rule" and change the master.

## This project (wins over the core rules)

**Runs in:** Mac (the project's folder there, no cloud environment)
- Base branch: `tomline-firmware`. Version: "Next build" in `tomline/VERSIONS.md` (v01, v02...).
- Merge: the owner merges. Open the PR, give the link, never merge it yourself.
- Ask first for flash layout, calibration, saved settings or the bootloader: describe the plan and wait for an OK.

## Commands

```bash
# FIRST, every session: start from the newest tomline-firmware (the clone may be on master, which lags behind)
git fetch origin tomline-firmware && git merge --no-edit origin/tomline-firmware

# once per clone: the shared libraries are git submodules
git submodule update --init --depth 1 stmlib stm_audio_bootloader && mkdir -p build

# once per Mac: the compiler, in the `tools` folder next to this repository, nothing system-wide
curl -L -o ../tools/gcc132.tar.xz https://developer.arm.com/-/media/Files/downloads/gnu/13.2.rel1/binrel/arm-gnu-toolchain-13.2.rel1-darwin-arm64-arm-none-eabi.tar.xz
shasum -a 256 ../tools/gcc132.tar.xz   # 39c44f8af42695b7b871df42e346c09fee670ea8dfc11f17083e296ea2b0d279
tar xJf ../tools/gcc132.tar.xz -C ../tools
ARM=$(cd ../tools/arm-gnu-toolchain-13.2.Rel1-darwin-arm64-arm-none-eabi && pwd)   # every session; in a worktree use the full path

# test: runs the real voice.cc + parameters.cc on a computer, writes build/tomline_*.wav. Run before every commit (Mac g++ is clang: needs -std=c++17)
g++ -std=c++17 -O2 -I. -o build/tomline_render tomline/test/render.cc tomline/voice.cc tomline/parameters.cc && ./build/tomline_render

# panel test: runs the real ui.cc (knobs, buttons, pick-up, calibration entry) with driver stand-ins. Run after any ui.cc change
g++ -std=c++17 -O2 -Itomline/test/stub -I. -o build/tomline_panel tomline/test/panel.cc tomline/voice.cc tomline/parameters.cc && ./build/tomline_panel

# firmware + audio update file (needs numpy) -> build/tomline/tomline.bin, tomline.wav
make -f tomline/makefile TOOLCHAIN_PATH="$ARM/" wav

# worst-case stack (main loop + both interrupts) must fit the 4 KB in tomline/tomline.ld. Run after every firmware build
PATH="$ARM/bin:$PATH" python3 tomline/tools/stack_usage.py build/tomline/tomline.elf

# check an update file decodes back to the .bin, packet by packet
python3 tomline/tools/check_wav.py build/tomline/tomline.wav build/tomline/tomline.bin

# check the browser model still matches the firmware, sample for sample (needs node)
g++ -std=c++17 -O2 -I. -o build/tomline_words tomline/test/words.cc tomline/voice.cc tomline/parameters.cc && ./build/tomline_words
node tomline/test/compare_browser.js
```

- Report the render results (pitch error per volt, OUT 1 range and rest level) and whether the firmware built.
- No compiler in `tools`? Say the firmware build was not run; don't claim it builds.
- There is no CI, linter or formatter. Do not add one unless asked.

## Layout

| Path | What it is |
| --- | --- |
| `tomline/tomline.cc` | Init, main loop, audio interrupt (trigger detection, DAC and PWM writes) |
| `tomline/voice.cc/.h` | The voice, fixed point, 31,088 Hz |
| `tomline/parameters.cc/.h` | Knob values to voice parameters (control rate, float) |
| `tomline/ui.cc/.h` | Knobs, buttons, LEDs, calibration, saved settings |
| `tomline/pickup.h` | Knob pick-up: a value waits for its knob to turn, then glides to it in 40 ms |
| `tomline/cv_scaler_import.cc` | Builds the stock `streams/cv_scaler.cc` unchanged |
| `tomline/tables.h` | Sine and 2^x tables, generated by `tomline/tools/make_tables.py` (don't hand-edit) |
| `tomline/tools/` | `encoder.py` (bootloader WAV encoder), `check_wav.py`, `make_tables.py` |
| `tomline/test/render.cc` | Desktop render test with a model of the analog stage |
| `tomline/test/panel.cc`, `test/stub/` | Desktop test of `ui.cc` with driver stand-ins |
| `tomline/browser/` | Browser model: `tomline.html` (shared online version), `index.html` (standalone copy) |
| `tomline/test/words.cc`, `compare_browser.js` | Check the browser model against the firmware |
| `tomline/release/` | Released `.bin` / `.wav`, plus the stock `streams_1.01_original.wav` to go back |
| `tomline/VERSIONS.md` | Every build handed to the owner (v01, v02...), its commit and the next free number |
| `streams/`, `stmlib/`, `stm_audio_bootloader/` | Stock code Tomline builds on |
| Other module folders | Upstream Mutable Instruments code; not part of this project |

## Safety: hardware and stock code

- **Untested on a real module.** Never say something works on the hardware unless the owner confirmed it. Say "builds" or "renders" instead.
- Don't edit `streams/`, `stmlib/`, `stm_audio_bootloader/` or other modules. Tomline reuses them unchanged; wrap or copy into `tomline/` instead.
- Keep the flash layout: bootloader 0x08000000 (16 KB), app 0x08004000 (112 KB), settings 0x0801F000, calibration 0x0801FC00. Moving these can brick an update or wipe the owner's calibration.
- Keep the encoder settings (`-s 48000 -b 12000 -c 6000 -p 256`): the Streams bootloader expects them.
- Never delete or overwrite `tomline/release/streams_1.01_original.wav`; it is the way back to stock.
- Only add a new file to `tomline/release/` when the owner asks for a release. Release the build the owner tried, under its own build number (`tomline-vNN.wav` / `.bin`, see "Build numbers"); never overwrite an old one. The older `tomline-0.1`–`0.4` files stay as they are.
- Don't add packages, downloads or network calls without asking.

## Scope and workflow

- Branch from the newest `tomline-firmware` (first command above) and open the PR against it, e.g. `claude/12-lt-decay-range`.
- Commits: no semicolon lists ("Fix LT pitch drift at high V/oct"). Add a body only for the why.
- Add or update a check in `tomline/test/render.cc` for every voice or parameter change.
- **Every finished task ends with a PR against `tomline-firmware`. Open it yourself, never ask whether to; this is the owner's
  standing permission.** Don't push to `tomline-firmware` or `master`; let the owner merge. `.github/pull_request_template.md`
  has the sections below.

## PR description

Keep it short. Use exactly these sections:

```
## What changed      (3–5 bullets, what you hear / touch first)
## Why               (link the issue: "Closes #N")
## How I tested      (render results; firmware built? check_wav ok?)
## Risks / not done  (untested on hardware, flash layout, calibration, release files)
```

## Browser model first

- Tests and demos run in the browser model first (`tomline/browser/`, online at https://claude.ai/artifact/Ad2fPxFnc93cGY7k4Hzxwt), then on the module.
- Its `BEGIN FIRMWARE PORT` block must stay bit-exact with `voice.cc` and `parameters.cc`. After changing either, update the port, run `compare_browser.js` (must say IDENTICAL), run `tools/make_standalone.py`, and republish the online version.

## Notes

- After a change to controls, setup or flashing, update `tomline/README.md` (control map, Flashing, Tests "Last run").
- Cheat sheets for the owner are pictures, not tables: the panel with unused controls greyed out and the used knobs and buttons
  highlighted and labelled with what they do, one view per layer. Current one: https://claude.ai/artifact/U51rhAbef4VycZWjVJHTs3;
  update it after every control change.
- Hand over a new `.wav` with the flashing steps from `tomline/README.md` ("Flashing") every time, even if not asked.
  Name it as in "Build numbers" below.

## Build numbers (the owner's rule)

Every `.wav` you hand over gets the next number: v14, v15, v16... The owner finds the latest by the highest number.

- Take the number from "Next build" in `tomline/VERSIONS.md` on the newest `tomline-firmware`. If the owner gave you a
  number, use that one instead.
- Copy `build/tomline/tomline.wav` to `build/tomline/tomline-vNN-<topic>.wav` (e.g. `tomline-v15-gain-staging.wav`) and
  hand over that. Never put a commit code, date or "test" in the file name: the commit goes in the `VERSIONS.md` row and
  in your message.
- In the same PR, add the row to `VERSIONS.md` and raise "Next build" by one. Two sessions at once can pick the same
  number: if an open PR already claims yours, take the next free one and say so.
