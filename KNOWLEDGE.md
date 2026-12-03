# c64home knowledge base

Accumulated facts, gotchas, and patterns from doing real 6502 dev against a
physical Ultimate64 over WiFi. Meant to outlive any single example in this
repo — durable reference for future C64/Ultimate64 projects, not just this
one. Add to it whenever something non-obvious gets discovered again.

For static hardware facts (memory map, KERNAL routines, register layouts,
BASIC tokens, PETSCII/screen codes) rather than things we discovered the
hard way, see **[C64-REFERENCE.md](C64-REFERENCE.md)**. For the 6502/6510
instruction set (documented + undocumented), see
**[6502-OPCODES.md](6502-OPCODES.md)**. For ca65/cc65 syntax (assembler
directives, C library functions), see
**[CC65-TOOLCHAIN.md](CC65-TOOLCHAIN.md)**.

## Contributing back from other projects

If a future project elsewhere on this machine hits a cc65/ca65/ru64/
Ultimate64/C64 quirk and works out the fix, write it back here — this repo
is meant to accumulate that, not just be read from. But be selective:
only append findings that are genuinely **reusable and non-obvious** (would
save real time for a *different* project hitting the same thing), not
every one-off specific to that project's own file layout or bug. Merge
into the relevant existing section rather than appending to the end, and
check whether something similar is already documented before adding a new
entry — the goal is fast orientation for a new session, which an
indiscriminate log of every side-step would defeat. If a section ever
gets genuinely unwieldy, that's the signal to split it into its own file
(the way C64-REFERENCE.md already got split out) — not something to
pre-empt before it actually happens.

### Mechanism: `findings-<unix-timestamp>.md`

Stop-gap, manual, and deliberately low-infrastructure — a way to collect
useful experience without building actual process for a personal-scale
setup. If you're working in a sibling project and want to hand findings
back: write them, raw and unfiltered, to a new file in *this* repo's root
named `findings-<unix-timestamp>.md` (e.g. `findings-1787181006.md`),
one file per drop. Include enough context to be useful standalone (source
project name, what you were building, and ideally a rough steer on where
each finding likely belongs — KNOWLEDGE.md vs. C64-REFERENCE.md vs.
6502-OPCODES.md vs. CC65-TOOLCHAIN.md vs. `lib/`, and how
confident/reusable each one seems) — the actual review and merge
decision still happens on the receiving end, this just saves that
session some triage.

**This includes proactively flagging actual reusable code, not just
facts/gotchas** — a working routine or tool, not just a write-up about
one (see `lib/`'s own README for what's landed there so far, and why:
real effort that took real debugging isn't worth regenerating from
scratch for every spin-off). Point at the file(s) in your own project
rather than pasting the code inline; whoever reviews the finding reads
it directly from there.

**What not to send**, to save both sides the triage:
- Anything already in KNOWLEDGE.md, C64-REFERENCE.md, the other reference
  files or `lib/`. Grep them first. If something's there but wrong, or only
  web-sourced and you found a c64doc source, that's worth sending.
- Pure confirmations ("the Makefile pattern still works", "source X had
  what I needed"). Report only what broke or was missing.
- Code from trial/throwaway projects (e.g. `france`, a c64doc test) as a
  `lib/` candidate. Flag code from real projects; Antti decides which
  projects are trials.
- Findings about c64doc (its lookup workflow, gaps, bad OCR, documents
  worth adding). Write those as a new `../c64doc/findings-<unix-timestamp>.md`
  instead: c64doc is its own keeper, and only a session in c64doc changes it.

Whoever's next doing housekeeping on this repo (told explicitly to check
— there's no automated trigger, by design, see the discussion this
convention came out of) reads any `findings-*.md` present, sanitizes and
merges what's genuinely reusable per the guidance above, and **deletes
the file once its contents have been absorbed** (merged or deliberately
discarded) — it's a staging area, not an archive; nothing should
accumulate here long-term. The timestamp exists so multiple drops don't
collide and so provenance/ordering is obvious at a glance, not for any
deeper reason.

## Research process notes (writing/extending the reference docs)

**WebFetch's page-summarization can silently drop or invert table rows on
large reference pages — treat a surprising result as a signal to
double-check, not as fact.** Bit us twice building
C64-REFERENCE.md/6502-OPCODES.md: (1) a summarized fetch of the
devili.iki.fi PRG transcription reported `SETLFS`'s `A`/`X` registers
swapped from the well-established convention — resolved by fetching the
raw page text directly (bypassing summarization) and cross-checking
against sta.c64.org, which confirmed the summarizer's page had a genuine
OCR/transcription error, not us; (2) a summarized fetch of oxyron.de's
undocumented-opcode page claimed the single-byte NOPs
(`$1A`/`$3A`/`$5A`/`$7A`/`$DA`/`$FA`) don't exist — flatly wrong, caught
because it contradicted well-known 6502 lore, confirmed via a follow-up
search. Both times the fix was the same: when a fetched fact contradicts
strong prior knowledge or "smells" surprising, re-fetch raw / cross-check
a second independent source before trusting it, rather than propagating
it into a reference doc other sessions will act on.

## Toolchain

- **cc65**: `brew install cc65`. Gives `cl65` (driver), `cc65`, `ca65`,
  `ld65`.
- **[`ru64`](https://github.com/mlund/ultimate64)**: Rust CLI wrapping the
  Ultimate64 REST API. `cargo install ultimate64` (binary is named `ru64`,
  not `ultimate64`). Needs a Rust toolchain.
- Homebrew's `rustup` formula is keg-only and does **not** provide
  `rustup-init` — use `rustup toolchain install stable` directly. Neither
  `/opt/homebrew/opt/rustup/bin` nor `~/.cargo/bin` are on `PATH` by
  default via this install path; both need adding to shell rc manually
  (no `~/.cargo/env` gets created the way official rustup-init would do
  it).
- **`ru64`/`petcat` PATH additions live in `~/.zshrc`, which zsh only
  sources for *interactive* shells — but `cl65`/`ca65`/`ld65` are
  unaffected by this**, and the distinction matters enough to get right:
  - `cl65` comes from Homebrew, which registers `/opt/homebrew/bin`
    system-wide via `/etc/paths.d/homebrew`. That gets picked up by
    macOS's `path_helper`, invoked from `/etc/zprofile` — which zsh
    sources for **login** shells, interactive or not. So `cl65` survives
    in any login shell (a plain `zsh -lc '...'`, and many
    script/CI/agent-harness invocation styles are login shells even
    though non-interactive).
  - `ru64` (`~/.cargo/bin`) and `petcat` (VICE app bundle path) are added
    **only** in `~/.zshrc`, which requires **interactive** regardless of
    login status — so they go missing in *any* non-interactive shell, a
    much more commonly-hit gap than the `cl65` case. Confirmed
    independently by a downstream project attempting to drive this
    pipeline non-interactively (initially over-generalized to "cl65 too,"
    which direct testing here didn't bear out — corrected).
  - A shell that's **neither** login **nor** interactive (e.g. a bare
    `zsh -c '...'` with no inherited environment) loses everything,
    `cl65` included — worth knowing this case exists even though it's
    rarer than the interactive-only gap above.

  Either source `~/.zshrc` explicitly first, or use absolute paths
  (`~/.cargo/bin/ru64`, `/Applications/VICE-GTK3-<version>/bin/petcat`) —
  `cl65` typically doesn't need this treatment, but doesn't hurt to be
  explicit if the invocation context is unknown.

  **A step deeper, and worth flagging prominently — a Makefile's own
  `export PATH := ...` can silently fail to fix this on macOS's stock
  GNU Make.** macOS ships GNU Make **3.81**. For a recipe line containing
  **no shell metacharacters** (no `;`, `|`, `&&`, ...) — e.g. a plain
  `cl65 -t c64 -o build/foo.prg src/foo.c` — Make 3.81 skips spawning a
  shell entirely and `execve()`s the command directly, doing its own
  `PATH` search that does **not** see a same-Makefile `export PATH :=
  ...` reassignment. `make -p` will confirm the variable is correctly set
  internally, which makes this look fixed when it isn't — the tell is
  `cl65: No such file or directory` despite that. `.ONESHELL:` does not
  help here either; it only exists from GNU Make 3.82 onward and is a
  silent no-op on 3.81. **Fix**: end every recipe line that depends on the
  exported `PATH` with a trailing `;` (or any shell metacharacter) to
  force Make to route it through a real shell instead of `execve`-ing it
  directly. Confirmed by a downstream project (reproduced in isolation
  with a minimal test Makefile, then verified full pipeline — all three
  language builds, `make host`, a live `make info` round-trip to real
  hardware — works from a fully stripped `env -i HOME=$HOME
  PATH=/usr/bin:/bin make ...` with nothing pre-sourced) and independently
  reproduced here the same way before this repo's own `Makefile` was
  updated to apply it (`export PATH := ...` at the top, trailing `;` on
  every `cl65`/`ru64`/`petcat`-invoking recipe line).
- **`petcat`** (BASIC tokenizer, for `.bas` → `.prg`): ships with
  [VICE](https://vice-emu.sourceforge.io/), not a separate package. On
  this machine it's a GUI app bundle, not a Homebrew install:
  `/Applications/VICE-GTK3-<version>/bin/petcat`. Tokenize a plain-text
  BASIC 2.0 listing with `petcat -w2 -o out.prg -- in.bas` (`-w2` = target
  BASIC v2 keywords, i.e. stock C64 BASIC). No cc65/compiler involvement
  needed for BASIC at all — write the listing as normal text (line
  numbers included), petcat handles tokenizing *and* the
  lowercase-source→uppercase-screen PETSCII conversion automatically, same
  convention as cc65's `-t c64` (see charset section below).

  **`petcat` is also useful the other direction — decoding a screen-RAM
  dump into readable text**, not just tokenizing/detokenizing BASIC:
  `petcat -text -2 -nc` renders a **screen-code** dump as text, but only
  after converting screen codes to PETSCII first, using the table in
  C64-REFERENCE.md's "PETSCII vs. screen codes" section (feeding raw
  screen-RAM bytes to petcat directly produces garbage — it expects
  PETSCII, not screen codes). Practical recipe: mask off the
  reverse-video bit (bit 7 — same glyph, just inverted color) before
  conversion; the unambiguous screen-code range (`$00`-`$3F`, covering
  letters/digits/space/punctuation) converts exactly via the documented
  table; the ambiguous range (`$40`+, graphics-vs-lowercase depending on
  which charset ROM image is active, unknowable from the dump alone) is
  safe to placeholder out for a "does this scene contain readable text"
  check, since real letters/words only ever show up in the unambiguous
  range anyway. This is how a message typed into a mostly-graphical test
  scene got found and read back after the fact, over WiFi, with no video
  streaming involved. (Downstream: `cbm-joy`.)

  **There is more than one `petcat` on this machine — use the VICE.app one
  above, not `~/cbm/bin/petcat`** (a stale, unrelated x86_64 binary
  leftover from an old 2021 setup; ignore/avoid it, not needed for
  anything here).

  Both copies are `com.apple.quarantine`-flagged (downloaded via Chrome
  at some point). **Any** quarantined executable — script or binary, this
  isn't specific to Mach-O binaries — triggers Gatekeeper's "cannot be
  opened, verify developer" dialog on its first execution ever; confirmed
  first-hand, this fired even for the VICE.app shell-script wrapper the
  first time it ran in this session. Once approved (clicking through the
  dialog, or via System Settings > Privacy & Security), macOS remembers
  that per-file and stays quiet on subsequent runs — the `xattr` flag can
  remain present even after approval, so its mere presence isn't a
  reliable signal of whether you'll be prompted again. To pre-empt the
  prompt entirely (e.g. before a first run in a fresh session/script
  context where no one's around to click through it):
  ```
  sudo xattr -d com.apple.quarantine /Applications/VICE-GTK3-<version>/bin/petcat
  ```
  (needs `sudo` — it's inside `/Applications`).

  **In a non-interactive context, the same root cause shows up differently
  and more confusingly**: a downstream project ran the quarantined
  `~/cbm/bin/petcat` (unsigned x86_64) non-interactively and got a silent
  `SIGKILL` (exit 137) with **no error message at all** — easy to
  misdiagnose as a Rosetta/architecture problem instead of Gatekeeper (that
  was the first, wrong guess). Same `xattr -d com.apple.quarantine` fix
  applies. Important nuance confirmed in that investigation: **the
  quarantine flag specifically is what triggers this, not merely being
  unsigned** — `~/.cargo/bin/ru64` (from `cargo install`) is also unsigned
  (`codesign -dv` reports "not signed at all" for it too, and `spctl -a
  -vv` reports it "rejected") but carries no quarantine xattr and runs
  fine. `spctl` reporting "rejected" alone is not, by itself, a sign
  something will fail to execute — only `com.apple.quarantine` being
  present is.
- **VICE (`x64sc`) as a quick check without hardware**:
  ```
  x64sc -default -warp -sounddev dummy -limitcycles <N> \
        -exitscreenshot out.png -autostartprgmode 1 -autostart prog.prg
  ```
  runs a PRG for N emulated cycles and saves a 384×272 PNG, in about a
  second of wall time. Two runs with different N show motion and direction.
  `-default` ignores saved VICE settings, so this is a stock C64, unlike the
  Ultimates (see "The ROMs are not stock"). The GTK build opens a window
  that takes focus, even with `-minimized`; **add `-console` to run it with
  no window at all**, as `tools/vicetest.py` does (confirmed 2026-11-07:
  a full boot-and-run test, nothing appeared on screen).

  **Disk-change checks with true drive emulation** (from xum1541,
  2026-11-25): `tools/vicetest.py` with
  `extra=["-autostartprgmode", "1", "-drive8type", "1541", "-8", "a.d64",
  "-drive9type", "1541", "-9", "b.d64"]`, then `v.run('load"*",8')` and
  `v.run("list")`. `-autostartprgmode 1` injects the autostart PRG into
  memory, so the drives stay untouched. vicetest always autostarts an
  image, so this needs a dummy boot PRG.

## Ultimate64 network control

- The underlying mechanism is officially called the **Ultimate Command
  Interface (UCI)** — a raw TCP protocol on port 64, also mapped onto an
  HTTP REST API (`/v1/...`). Docs:
  https://1541u-documentation.readthedocs.io/en/latest/
- `ru64 <host> run foo.prg` — DMA-loads and autostarts a .prg. Works over
  WiFi (plain unicast HTTP).
- `ru64 <host> peek <addr> -n <len> [-o file]` — reads memory over the same
  unicast REST path. Works over WiFi. This is the main debugging primitive
  available on a WiFi-only setup (see below).
- `ru64 <host> reset` — remote reset, confirmed working over WiFi. Also the
  quickest way to silence a looping SID program.
- `ru64 --help` lists more (`reboot`, `poweroff`, `pause`/`resume`, `play`
  for SID/MOD files, …). They're known and deliberately not documented here
  until a project actually needs one; no need to report them as findings.
- **Reading the Ultimate's configuration** (not in `ru64`): `curl
  http://<host>/v1/configs` lists the config categories, and `curl
  "http://<host>/v1/configs/<category>"` (URL-encode spaces) returns one as
  JSON. `C64 and Cartridge Settings` names the active `Kernal ROM`, `Basic
  ROM` and `Char ROM`, the cartridge and the REU settings. Read-only use is
  harmless.
- **Files over FTP** (not in `ru64`): the Ultimate runs an anonymous FTP
  server. `ftp://<host>/` has `SD`, `Flash`, `Temp` and `USB1`; ROM images
  are in `/Flash/roms/` (`curl ftp://<host>/Flash/roms/<name>`). Confirmed
  on `u64elite`, not yet tried on `u64c`.

### The ROMs are not stock, and can change without notice

Antti, 2026-10-10: both Ultimates may run custom KERNAL, BASIC and
character ROMs, and he may swap them at any time. **Don't record specific
ROM files, prompts, messages or glyphs as facts about this environment.**
When it matters, read the live configuration (above).
- Don't key automation on stock screen text. For example, the BASIC prompt
  may not be `READY.` (in one session it was `OK.`, and a break printed
  `STOP IN` instead of `BREAK IN`).
- Glyph shapes depend on whatever char ROM is configured right then.
- Standard KERNAL entry points (`$FFD2`, `$EA31` chaining) have worked
  with every ROM seen so far, but with swappable ROMs that's an
  observation, not a guarantee.

### Video/audio streaming is Ethernet-only — screenshot doesn't work over WiFi

Official docs state plainly: **"WiFi cannot be used for streaming video and
audio. This is only available on the LAN port."**
(https://1541u-documentation.readthedocs.io/en/latest/howto/wifi.html)

This is a firmware-level restriction, not a bug in any client tool.
Consequences:
- `ru64 screenshot` will fail on a WiFi-only Ultimate64 no matter what —
  it depends on the VIC UDP video stream.
- The REST endpoint that would start that stream
  (`PUT /v1/streams/video:start?ip=...`) itself returns
  `500 {"errors":["No Operational Network Interface"]}` over WiFi.
- The released `ultimate64` crate (0.5.5, as of 2026-08) doesn't even
  expose a `stream` subcommand — that only exists on the unreleased `main`
  branch on GitHub, and it wouldn't help here anyway since the limitation
  is at the firmware/hardware level, not the client.

**Workaround**: read C64 **screen RAM** directly via `ru64 peek` instead of
video streaming. `tools/screendump.py` peeks `$0400`, 1000 bytes, and
decodes screen codes to ASCII:
- `0` → `@`
- `1..26` → `A`..`Z` (screen codes 1-26 render as uppercase letters in
  *either* charset mode, see below)
- `32..63` → same byte value as ASCII (space through `?`, digits and most
  punctuation are shared between screen code and ASCII/PETSCII in this
  range)
- anything else → not decoded (falls in the graphics/lowercase range,
  charset-mode dependent)

This is good enough to verify a program's text output end-to-end over
WiFi without ever needing a cable.

**A full static frame is possible too.** Peek the VIC registers
(`$D000`-`$D02E`), `$DD00` (VIC bank), screen RAM (including the sprite
pointers), colour RAM, the bitmap or charset and the sprite blocks, and
draw the frame locally. The trial project `france` did this in
`france/tools/u64shot.py` (all text and bitmap modes, sprites with
priorities, about 0.4 s per frame), confirmed against a running program on
`u64elite`. Limits: it can't see mid-frame raster tricks, and because the
peeks aren't synchronised with the 6502, a fast-changing scene can mix two
frames. When the charset is the character ROM, fetch the ROM configured
right now (see "The ROMs are not stock" above), never a cached copy. The
tool is trial code and isn't adopted here. The Ethernet video stream is
still to be tried, so this may become moot.

### Interactive testing over WiFi *is* possible — don't over-read the streaming limitation above

The video/audio streaming restriction above is specifically about the VIC
UDP stream (`ru64 screenshot`) — it does **not** mean WiFi is read-only or
non-interactive. `ru64 <host> type "<text>"` ("Emulate keyboard input")
emulates keystrokes — Unicode input, converted to PETSCII, typed into
whatever's running — and works fine over WiFi. Combined with the
screen-RAM `peek` readback above, this makes real interactive
testing possible end to end over WiFi: type a response into a running
program's input prompt, then peek screen RAM to confirm what it did with
it. Confirmed by a downstream project (typed a numeric answer into a
running program, read the result back via screen-RAM peek).

Usage note: send Enter as a literal `\n`, not `\r` — e.g.
`ru64 <host> type $'\n'` in bash. `\r` was tested and did not reliably
trigger the same behavior.

**Open question, untested**: `ru64 type` most likely fills the KERNAL
keyboard buffer. If so, a program that reads the keyboard matrix itself
(`$DC00`/`$DC01`, especially with IRQs off) will never see the typed keys.
Test with such a program before relying on `type` for it.

**Narrower gotcha, low recurrence**: if the receiving program reads input
via a raw KERNAL `CHRIN` loop in pure assembly (as opposed to BASIC's
`INPUT` or cc65 C's `stdio`/`fgets`, both confirmed correct), a `type`-sent
Enter doesn't reliably advance the screen editor's cursor to a fresh row
the way physically pressing Enter does — purely cosmetic (all actual input
parsing/output logic was unaffected in testing), but the first output line
after the prompt can land appended to the same row instead of a new one.
Root cause not diagnosed further since it's cosmetic and narrow (pure-asm
+ raw `CHRIN` + `ru64 type` specifically). Workaround: after your `CHRIN`
loop detects the CR (`13`), explicitly `lda #13 / jsr CHROUT` yourself
before printing anything else, rather than relying on the input path to
have already produced a newline.

### `peek` is not ground truth for live/volatile hardware state

The screen-RAM workaround above is reliable because screen RAM is
*settled* data by the time you peek it (the program already finished
writing it). That reliability does **not** extend to peeking a
live-changing hardware register (e.g. CIA1 `$DC00`, joystick/keyboard
input) to diagnose timing-sensitive behavior — an external REST `peek` is
asynchronous relative to the running 6502 and isn't guaranteed to reflect
what the 6502's own `LDA` sees moment-to-moment. A downstream project
(`cbm-joy`) chased an apparently-flickering joystick-port-2 fire reading
this way and it was a dead end. **The fix wasn't more peeking**: have the
*running program itself* snapshot the volatile byte into a fixed screen
cell every frame — that write is now settled data by the time anything
peeks it, same as any other screen-RAM read. Doing that revealed the
real cause: the joystick's own autofire circuit was genuinely pulsing the
switch on/off while held — not a code or CIA-register-sharing bug at all.
General lesson: to observe live hardware state reliably over this WiFi
pipeline, have the C64 program record it into RAM first; don't peek the
volatile register directly.

**Extension, for when you also can't operate the physical input device**
(e.g. iterating from a machine that isn't at the C64): compile a second
build where the input source is swapped at compile time (`#ifdef`/`-D`)
for a small deterministic function that scripts a known sequence of
inputs over time. Combined with an on-screen debug readout (as above),
this reproduces and isolates an input/logic bug via `ru64 peek` alone —
no human or physical hardware interaction needed — and cleanly separates
"bug in the input-reading path" from "bug in the logic that consumes it."
A downstream project (`cbm-joy`) used this to prove a CIA1 read path was
fine and isolate a bug to acceleration math instead.

## cc65 build configs: C runtime vs pure assembly

`cl65 -t c64` picks a *character set translation* (see below) but the
**linker config** is what determines whether the C runtime is involved:

- **`c64.cfg`** (default) — expects `crt0.o` (the C startup code) to be
  linked in. Program entry point is a symbol named `_main` (C name
  mangling convention: `.export _main` in asm, or an actual C `main()`).
  `crt0.s`'s `init` routine does setup work including disabling BASIC ROM
  during execution and re-enabling it on exit, then eventually
  `jmp _main` (via `callmain`). Use this for anything with a `.c` file, or
  pure-asm code that's fine depending on the C runtime.
- **`c64-asm.cfg`** — for pure assembly with **no** C runtime. No `_main`
  needed; program entry is just the start of the `CODE` segment. Doesn't
  disable BASIC ROM, doesn't touch the charset. Needs
  `-u __EXEHDR__` added to get a small BASIC "`SYS`" header prepended so
  the .prg can be DMA-loaded/autostarted the same way a C-linked binary
  can; without `-u __EXEHDR__` the file has no BASIC stub and won't
  autorun via `RUN`/DMA-load autostart.

  Official cc65 doc reference:
  ```
  cl65 -o file.prg -u __EXEHDR__ -t c64 -C c64-asm.cfg source.s
  ```

Trying to build a pure-asm `.s` file against the *default* `c64.cfg`
produces linker errors like `Segment 'STARTUP' does not exist` and
`Start address of memory area 'BSS' is not constant` — that's the tell
that crt0 isn't linked in and you need `c64-asm.cfg` instead.

### Custom linker configs for 64-byte-aligned data (e.g. sprites) need `fill = yes`, or the output file silently corrupts

Sprite bitmap data must start on a 64-byte boundary (the sprite pointer
at `$07F8`+ is a single byte = block address / 64). The clean way with
cc65: extend the stock `c64.cfg` with a dedicated `MEMORY` area at a
fixed, already-64-aligned address (e.g. `$2000`), and give the bitmap
data its own segment (`align = $40`) loaded there. Cap the preceding
area's declared `size` so it ends exactly where the new one begins (e.g.
`size = $2000 - __HEADER_LAST__`), so `ld65` hard-errors on overlap
instead of silently corrupting if the program ever grows too large.

**The gotcha**: a `.prg` is just `[2-byte load address][bytes]`, written
sequentially with no per-byte addressing. If the preceding area's
*actual* content ends well before the next area's fixed start address,
and that memory area doesn't have `fill = yes`, `ld65` does **not** pad
the output file to bridge the gap — the link succeeds, the symbol table
has the "correct" address for the aligned data, but the actual bytes land
at the wrong file offset and thus the wrong memory address at runtime,
while every reference to them still points at the *intended* address
(which on real hardware contains unrelated leftover RAM). Symptom: the
program runs fine, no crash, but whatever lives in the gapped area (e.g.
a sprite) renders as garbage. Diagnosable via `ru64 peek` of actual vs.
expected bytes, or by checking the `.prg` file size against the expected
address span. **Fix**: add `fill = yes` to that `MEMORY` area (default
fill byte `$00`; override with `fillval`). Confirmed via the official
ld65 docs: `fill`/`fillval` exist exactly for this, and also apply to
gaps left by `.align`/`.res`. Downstream project: `cbm-joy` (first mixed
C/asm build in that project, added a joystick-driven sprite).

**Related trap**: `ld65` config files (`.cfg`) use `#` for comments, not
`;` — `;` is a *ca65 assembly-source* comment marker, and using it in a
linker config produces an error like `Block identifier expected` rather
than a helpful "wrong comment character" message. Easy to reach for `;`
out of habit right after writing `.s` files.

**Config-free alternative for up to three sprite shapes**: copy the 63
bytes at startup to block 13, 14 or 15 (`$0340`, `$0380`, `$03C0`), which
sit inside the tape buffer (`$033C`-`$03FB`, free if tape is unused, see
C64-REFERENCE.md), and point the sprites at 13..15. Works with the stock
`c64-asm.cfg` and `c64.cfg`. Confirmed on hardware from asm and C.

## cc65 (2.19) codegen bug: signed ternary fed straight into `+=` on an `int` struct field

```c
/* buggy */
a->pos += pos_dir ? accel[a->hold] : -accel[a->hold];
```

where `accel[]` is `unsigned char[]` and `a->pos` is `int`. This can
**silently produce wildly wrong results** — not a crash, not a compiler
warning, just an incorrect number. Disassembly showed the negative
branch correctly computes a full 16-bit two's-complement negation of the
(zero-extended) `unsigned char` via cc65's `negax` runtime helper, but
the subsequent `+=`-into-`pos` codegen only adds the negated value's
*low* byte and unconditionally increments `pos`'s high byte on carry — a
pattern that's only valid for the positive branch (where the implicit
high byte genuinely is 0). Net effect: instead of decrementing, `pos`
jumps by roughly +256 minus the intended step. Concretely: `pos=139`,
`accel[hold]=1`, the "negative" branch produced `pos=394` instead of
`138`.

**Fix**: compute the signed delta into its own separate `int` local
first, rather than feeding the ternary straight into `+=`:

```c
int delta = accel[a->hold];
if (!pos_dir) delta = -delta;
a->pos += delta;
```

This reliably produces correct code. Not yet root-caused further (unknown
whether `-O` matters, or whether it's specific to a struct-field target
vs. a plain local `int`) — worth avoiding on sight regardless: any
`int_lvalue += cond ? unsigned_char_expr : -unsigned_char_expr` shape is
a real cc65 2.19 pitfall, not a one-off. Found via `cbm-joy` (a
joystick-driven sprite's acceleration math).

## PETSCII / charset gotchas

- **Case-swap on `-t c64`**: cc65's character-set translation for the c64
  target maps *lowercase* letters in ca65/C source to the PETSCII codes
  that render as **uppercase** on screen (the normal C64 convention).
  Uppercase letters in source map to the **shifted/graphics** range
  instead, which renders as garbage/graphic glyphs, not the intended
  letters. **Write string literals in lowercase** for normal-looking
  uppercase C64 text output.
- **Charset *mode* (upper/graphics vs upper/lowercase) differs between C
  and pure-asm builds**: `crt0.s`'s `init` sends PETSCII control code
  `14` ("switch to lowercase charset") via `BSOUT` before calling
  `_main`. A pure-asm program built against `c64-asm.cfg` skips crt0
  entirely, so it never sends that code and the machine stays in its
  post-reset default (uppercase + graphics) charset. This only affects
  the `$40`-`$5F` screen-code range (graphics vs. lowercase glyphs) — it
  does *not* affect how letters (screen codes 1-26) render, since those
  render as uppercase in either mode.
- **The actual fix when a C program needs the uppercase+graphics charset
  back** (crt0 having already switched to lowercase before `main()`
  runs): send PETSCII `$8E` ("switch to uppercase+graphics") back via the
  KERNAL's own `CHROUT`, using cc65's `<cbm.h>` wrapper —
  `cbm_k_bsout(0x8E);`. Confirmed via `ru64 peek` that this correctly
  flips `$D018`'s CB bits back to the uppercase/graphics ROM image
  (`$15` vs. lowercase's `$16`, same VM — see C64-REFERENCE.md's `$D018`
  entry). Prefer this KERNAL-call wrapper over poking `$D018`'s CB bits
  directly, to stay on the well-tested official path rather than
  re-deriving the exact bit pattern by hand. (Downstream: `cbm-joy`.)

## IRQ hooking pattern (well-behaved, chains to KERNAL)

To hook the hardware IRQ without breaking keyboard scanning / jiffy clock
/ cursor blink, install on the **RAM vector** the KERNAL jumps through
(`$0314`/`$0315`, "CINV"), not the hardware vector (`$FFFE`/`$FFFF`):

```asm
sei
lda #<my_handler
sta $0314
lda #>my_handler
sta $0315
cli

my_handler:
    inc $d020      ; do your thing -- INC on a memory address touches no
                    ; registers, so no save/restore is needed here
    jmp $ea31       ; chain to the stock KERNAL IRQ continuation, which
                     ; itself pulls A/X/Y (pushed by the KERNAL's $FF48
                     ; entry stub before it JMP'd through $0314) and does
                     ; the final RTI
```

Why this specific shape works:
- `$FF48` (hardware vector target in KERNAL ROM) pushes A/X/Y, then does
  `JMP ($0314)` — a *jump*, not a call, so whatever's at `$0314`/`$0315`
  is responsible for eventually restoring registers and executing `RTI`.
- `$EA31` is the KERNAL's stock continuation: services the CIA1 timer
  IRQ, updates the jiffy clock, scans the keyboard, updates cursor blink,
  then pulls A/X/Y and does `RTI`.
- Because `INC` on an absolute memory address doesn't touch A/X/Y (and
  the flags it does touch don't matter — the real status flags get
  restored from the stack at the final `RTI`, not from whatever's live
  when you `jmp $ea31`), a one-instruction hook body is enough.
- When this was written the machine ran JiffyDOS (boot banner "JIFFYDOS
  V6.01"), which keeps standard KERNAL entry points including `$ea31`, so
  this worked unmodified. The ROMs can change (see "The ROMs are not
  stock" under Ultimate64 network control), so don't assume JiffyDOS.

Verification technique used: after deploying and letting the program
return to the BASIC prompt, poll `$d020` a few times a second via `ru64 peek` —
watching the value change on its own (with no program actively running)
proves the hook is live and outlives the program that installed it.

## Raster IRQs with the KERNAL banked out (works with any installed ROM)

The pattern above runs through the KERNAL's `$FF48` stub and `$EA31`, so
it depends on whichever KERNAL is installed, and ours can change. For a
program that takes over the machine (games, demos, anything with a
raster split), bank the ROMs out and own the hardware vectors instead.
Confirmed on `u64elite` with its custom KERNAL (trial project `france`,
the 16-sprite multiplexer below).

```
sei
lda #$7F : sta $DC0D : sta $DD0D   ; CIA1 IRQs and CIA2 NMIs off
lda $DC0D : lda $DD0D              ; clear anything pending
lda #$35 : sta $01                 ; KERNAL+BASIC out (RAM), I/O stays in
; point $FFFE/$FFFF at the IRQ handler, $FFFA/$FFFB at an RTI (RAM now)
lda $D011 : and #$7F : sta $D011   ; raster compare bit 8 = 0
lda #<line> : sta $D012
lda #1 : sta $D01A                 ; raster IRQ on
lda #$FF : sta $D019               ; ack
cli
```

- The handler saves and restores its own registers (there's no `$FF48`
  stub doing it any more), acknowledges with a write to `$D019`, and ends
  with `rti`.
- To chain several IRQs per frame, each handler writes the next line to
  `$D012` and the next handler's address to `$FFFE/$FFFF`.
- Anything that needs the KERNAL (e.g. clearing the screen via `$FFD2`)
  must run before the `$01` write.
- Read the keyboard directly from the CIA (see "Moving sprites smoothly"
  below). No `SEI` wrap is needed, since no KERNAL scan runs.
- Side effects: RUN/STOP and RESTORE do nothing, and the program never
  returns to BASIC, so reset to exit.

Source for the `$01` banking: c64doc `c64-mapping-the-64-html`, `$01`
entry (HIRAM = 0 swaps RAM in for the KERNAL at `$E000-$FFFF`, and BASIC
goes out with it; CHAREN = 1 keeps I/O).

## Sprite-authoring workflow: text grid → ca65 bytes, pointer-swap for animation

Hand-author sprite bitmaps as plain-text 24×21 grids (`.` = 0, `*` = 1,
one file per sprite/frame) — easy to eyeball, diff, and version-control.
Convert to ca65 `.byte` sprite data with a small script (bit 7 = leftmost
pixel of each 8-px group, MSB-first packing — the universal C64 sprite
byte convention). A same-shape "reversed" frame for e.g. a fire-button
toggle is just `tr '.*' '*.'` on the source grid.

At runtime, swap between two precomputed, 64-byte-aligned bitmap blocks
by rewriting the one-byte sprite pointer (`$07F8`+ = block address / 64)
rather than recomputing pixels — same zero-cost mechanism as
animation-frame swapping generally (see the linker-config section above
for getting sprite data 64-byte-aligned in the first place). Sprites have
no equivalent of character mode's bit-7 reverse-video trick (that only
works because the char ROM has separate pre-baked mirror glyphs) — for
sprites, precomputed alternate bitmaps + pointer swap is the standard
substitute. Downstream project: `cbm-joy`.

## Moving sprites smoothly: frame sync, `$D010` order, reading keys

From the trial project `france` (8 sprites on a circle, in asm, C and
BASIC), all confirmed on `u64elite`.

- **Frame sync with IRQs off** (asm): `lda $D012 / cmp #251 / bne` is
  enough. Line 251 is just below the display window, so updates done there
  never tear. Smooth at 50 Hz.
- **Frame sync with the KERNAL IRQ on** (e.g. cc65 C): poll for a *range*
  of lines, `(VIC.ctrl1 & 0x80) || VIC.rasterline >= 251` (lines 251-311
  on PAL), then wait to leave it. The IRQ can hold the CPU for several
  lines, so an exact-line compare can skip a frame (reasoned, not
  observed). Measured 50.3 updates/s against PAL's 50.12, so no frames
  were dropped.
- **Write `$D010` before the X registers when updates are slow.** BASIC
  takes about 0.18 s for 17 POKEs, so a sprite crossing X = 256 is briefly
  half-updated. With `$D010` written first, the in-between position is
  ±256 from the target, which near the boundary lands off-screen: the
  sprite blinks out for a frame instead of flashing in the wrong place.
- **Reading the keyboard matrix with the KERNAL IRQ running**: wrap the
  `$DC00` write and the `$DC01` read in `SEI`/`CLI`. The IRQ's keyboard
  scan rewrites `$DC00`, and an IRQ between your write and your read gives
  you the wrong column. With IRQs off, no wrap is needed. Key positions and
  `$C5` values are in C64-REFERENCE.md's CIA section.
- **Edge-detect key presses** against the previous poll, so a held key
  doesn't keep toggling.

## Sprite multiplexing, fixed zones: 16 sprites from 8

Reuse the 8 hardware sprites lower down the screen by rewriting their
registers once the upper set has been drawn. From the trial project
`france`: two 8-sprite carousels, one per screen half, confirmed clean on
`u64elite`. Uses the ROM-independent raster IRQ setup above.

**The VIC-II rules it rests on** (c64doc `c64-ml-tutorials`,
`Docs/Misc/C64/Vic/vic_article.txt`, Bauer's VIC article, sprite section):
- A sprite's first line appears on raster line **Y+1**.
- Once a sprite has been displayed, moving its Y to a later line displays
  it again there, and X, colour and data pointer can change too. At most 8
  sprites can be on any one raster line.

**Recipe (PAL, default YSCROLL 3):**
- Upper set at sprite Y 50..124, so the last upper line is raster 145.
- Split IRQ at raster **146** copies the lower set's X/Y, `$D010` and
  colours from a precomputed shadow, with straight-line `lda abs / sta abs`.
  About 250 cycles plus IRQ entry, and line 147 is a bad line, so it's done
  around line 151 (estimated, not measured).
- Lower set at sprite Y ≥ 155 (first line raster 156): about 4 lines of
  margin. No torn edges in VICE or on hardware.
- A second IRQ at raster **251**, below the window, puts the upper set
  straight into the registers, computes the lower set into the shadow, runs
  the frame logic, and re-arms the split.
- Change X and colour only after every upper sprite has *finished*: they
  take effect while the sprite is drawn, so changing them mid-sprite
  recolours or shears its bottom lines. Changing Y mid-sprite is harmless.

**Keep it simple: no sprite crosses the split.** Sprites that move freely
over the whole screen ("general" multiplexing) need sorting by Y every
frame and moving IRQ lines, several times the work. Both kinds are
explained in c64doc `c64-ml-tutorials`,
`Ml tutorials/Html tutorials/CovertBitOps/sprite.htm` (Lasse Öörni, Covert
Bitops), which calls the fixed-zone kind "boss enemy" multiplexing.

**Cost**: about 110 lines of asm on top of a single 8-sprite carousel.

**Language**: the split handler has to be asm. A cc65 C interrupt handler
is too slow and its timing too variable, and BASIC can't run code on a
raster interrupt at all (reasoned, not tested).

## BASIC 2.0 performance

Measured in VICE by bracketing code with `t=ti` … `print (ti-t)/<count>`.
TI counts emulated jiffies, so warp mode doesn't distort the result. Time
setup stages separately (`t1=ti`, `t2=ti`, …) to find the slow one. If
sprites are on, `poke 53269,0` before printing so none covers the result.

- **Numeric literals are re-parsed every time a line runs.** Moving four
  constants out of a 64-pass loop into variables cut that stage from 6.6 s
  to 4.1 s, which mattered far more than halving the trig calls.
- **Integer variables (`A%`) aren't faster.** BASIC computes in floating
  point and converts on every read and store. Integer *arrays* do save
  memory (2 bytes per element instead of 5).
- **Variables are found by linear search in creation order**, so create
  the ones used in hot loops first.

Source for the integer and search-order points: c64doc
`c64-mapping-the-64-html`, the variable-storage text under `$2D`/`$2E`
("they do not offer a speed advantage either, and in many cases will
actually slow the program down").

## LZSS compression for C64 assets, with a working 6502 decompressor

Closes the "design a screen live on hardware, read it back, compress it"
idea noted in README.md's "Next up" (commit `d680663`) — done and working
end to end on real hardware by `cbm-joy`: screen hand-drawn on
`u64elite`'s keyboard, peeked back over WiFi, compressed, embedded in a
build, decompressed and redisplayed, verified byte-for-byte via `ru64
peek`.

**Format**: for C64 assets (screen/color RAM dumps, ~1000 bytes each,
heavy on repeated runs), a byte-oriented LZSS variant strikes the right
balance — cheap to decode on 6502 (no bit-level match/offset packing,
just a per-token flag bit) while still compressing character-graphics
screens to roughly 15-35% of raw size and near-solid color RAM to ~3%.
`[2-byte LE uncompressed length][token groups]`. Each group = 1 control
byte (8 flag bits, LSB-first) + up to 8 tokens. Flag bit `1` = 1 literal
byte follows. Flag bit `0` = a 2-byte match follows: `[offset][length]`,
distance = `offset+1` (1-256, fits the whole window in one byte), length
= the `length` byte directly (2-255). Decompression stops once the
length-prefixed byte count is produced (trailing unused flag bits in the
final control byte are simply never read). Compression cost doesn't
matter (runs once, on the dev machine) — a brute-force longest-match
search over the whole 256-byte window is fine for ~1-2KB assets.
Reference implementation with round-trip self-verification:
`cbm-joy/tools/lzss.py` (also emits ca65 `.byte` lines via `--asm
<label>`).

**6502 decompressor gotcha — overlapping matches need a *forward* copy
loop**: the natural/fast 6502 idiom for copying N bytes is a backward
countdown (`ldy #N-1` / `dey` / `bpl`), since it avoids a separate
counter compare. This is **wrong** for LZ-style matches where distance <
length (e.g. distance=1, length=200 for "repeat the last byte 200
times") — each newly-written destination byte is itself a valid source
for a later byte in the *same* copy, and only forward order (low index
to high) produces that correctly; backward order reads still-
uninitialized destination bytes and corrupts the output. Long same-byte
runs are exactly the common case for screen/color RAM (background-color
or blank-cell regions), so this isn't an edge case to skip — it's hit
immediately on real data. Correct shape: `ldy #0` / `lda (src),y` / `sta
(dst),y` / `iny` / `cpy length` / `bne loop`, then a single 16-bit
pointer/remaining-count adjustment by the full match length afterward
(not per-byte), to keep the common case fast despite the per-byte
compare.

## VIC-II screen-pointer double buffering: instant, tear-free screen swaps (character grid only — color RAM has no equivalent)

Decompressing straight into the live `$0400`/`$D800` causes visible
tearing (VIC-II is scanning it out while the CPU is mid-write); even a
raw block-move-to-live-memory approach (see the fast-copy technique
below) is faster than decompressing live but still can't outrun the
raster beam for a full ~1000-byte screen, so it still tears slightly.

**Full fix for the character grid** (not color): `$D018`'s upper bits
pick which of several possible screen-matrix locations the VIC treats as
"live" (see C64-REFERENCE.md's `$D018` entry for the exact bit layout
and worked examples). Decompress the *next* screen into a second,
currently-inactive valid screen location, then swap which one is
displayed with a single `$D018` write — genuinely instant, nothing for
the raster beam to catch mid-update.

- **Avoid bank-relative `$1000`-`$1FFF` for screen-matrix placement**
  when the VIC is in bank 0 or bank 2 — that range shows the built-in
  character-generator ROM to the VIC regardless of underlying RAM
  content on real hardware (a well-known VIC-II quirk). Not yet confirmed
  whether the shadow applies per access-type (only CB-selected character
  fetches) or per raw address range (any VIC access, including
  VM-selected screen-matrix fetches) — `cbm-joy` didn't need to resolve
  that ambiguity, just picked a screen location outside the range
  entirely (`$2400`). Worth pinning down precisely if this becomes a
  recurring technique.
- 16 possible `$D018` screen locations exist per 16KB VIC bank (`$0000`,
  `$0400`, ... `$3C00`, each `$400` apart); minus the 4 in the char-ROM
  shadow range, minus whatever the program's own code/data/sprites
  occupy, there's comfortably room for several simultaneous screen
  buffers in one bank (e.g. pre-staging all 4 directional-neighbor
  screens for a non-scrolling 2D game — an idea worth revisiting, not yet
  built).
- **Color RAM has no equivalent double-buffer in hardware** — it's a
  single physical 1000-nibble SRAM chip, always at `$D800`, no bank/
  pointer to flip. Any actual color change on screen-swap still needs a
  real copy, no matter how many screen-matrix buffers are pre-staged —
  the one part of a screen transition that can still show minor tearing.

Downstream project: `cbm-joy`.

### Fast fixed-size 6502 block copy (e.g. the color-RAM blit above, or any known-size buffer-to-buffer move)

Standard shape for copying N bytes where N > 255: Y-register
page-wraparound addressing (`ldy #0` / `lda (ptr1),y` / `sta (ptr2),y` /
`iny` / `bne loop`) so only the pointers' *high* bytes need incrementing
— once per 256 bytes — rather than a 16-bit increment-with-carry-branch
on every single byte. For a fixed 1000-byte copy: 3 full 256-byte pages
via that loop, then a final 232-byte tail with a plain `cpy #232` bound.
Wrapping the actual live-memory copy in `SEI`/`CLI` (cc65: `<6502.h>`'s
`SEI()`/`CLI()` macros, see CC65-TOOLCHAIN.md) keeps its duration
deterministic by preventing the KERNAL's ~60Hz IRQ (keyboard scan etc.)
from stretching it out mid-copy with unrelated work.

## Host selection convention (this repo)

No Ultimate64 IP is hardcoded anywhere committed to git — there are two
physical units on this LAN and which one is "current" is picked
per-session, not fixed. See `tools/u64-hosts.txt` (name → IP map),
`tools/select-u64.sh <name>` (writes the pick to the gitignored
`.ultimate_host` statefile), and the Makefile's `check-host`/`host`
targets. `ULTIMATE_HOST=<ip>` on the command line overrides for one
invocation without touching the saved selection.

### Using this from another project

This repo (`~/src/cbm/c64home`) is meant to stay the single source of truth
for the device list — sibling projects under `~/src/cbm/` should
reference `../c64home/tools/select-u64.sh` and
`tools/u64-hosts.txt` by relative path rather than copying them, so there's one
place to add a device or fix a bug. Each project's own `Makefile`/build layout will naturally be
project-specific regardless, and can still read whatever `.ultimate_host`
statefile it wants (own copy, or point at this repo's) — the two aren't
coupled. If a project ever needs the selector itself to behave
differently, fork a local copy then; these are small scripts, so that's a
cheap, reversible decision to defer rather than commit to upfront.

## Real 1541/1571 drives from the Mac (opencbm + xum1541)

From the xum1541 (Diskmasher) project, 2026-11-25: an xum1541 USB adapter,
opencbm from Homebrew, two 1571s (devices 8 and 9) run in 1541 mode. The
details and tested tool behaviour are in `../xum1541/opencbm-tools.md` and
its `CLAUDE.md`; `../xum1541/drive/erase.s` is a 71-byte example of code
run inside the drive.
Since then also a plain 1541 and a VIC-1541; `../xum1541/HARDWARE-TESTS.md`
has the per-drive coverage matrix.

### The bus

- **Keep one drive on the IEC bus for timing or reliability work.** A second
  device made every full `d64copy` read about 75 % slower (1541: 158 s vs
  87 s; 1571: 92 s vs 52 s, each measured two or three times with the disks
  swapped). `d64copy --help` says `serial2` "won't work if more than one
  device is connected"; whether `auto` falls back because of it is
  unverified. Both early `d64copy` stalls were with two drives on the bus;
  one 1541 alone did 30 full reads in a row (82–83 s each, all images
  identical), and since then 10 rounds of writing an image (102 s) and
  reading it back (82–84 s), every sector identical: 40 full transfers, no
  stall. So "two devices cause stalls" is supported, not proven (the 1571
  alone hasn't had its long run yet).
- **Two drives on one unit number** answer together: a 1541 and a 1571 both
  on 8 gave ` 8: *unknown*, footprint=<@B@@>`. An unknown model with a
  footprint hints at a unit clash.
- **`cbmctrl detect`'s model can be several words:** a 1541 or a VIC-1541
  shows as ` 8: 1540 or 1541`. Parsers must not keep only the first word.

### Running your own code in the drive (no C64 needed)

- **Job queue:** job codes at `$00–$05` (one per buffer), track/sector for
  job n at `$06+2n`. Buffer 2 is `$0500`, its job byte `$02`, its header
  `$0A/$0B`. Codes: `$80` read sector, `$90` write sector, `$B0` seek, `$C0`
  bump, `$E0` execute (runs the code in that job's buffer once the head is
  on the track). The result replaces the code: `$01` OK, `$08` write
  protected, `$0F` drive not ready; `$02–$0B` map to DOS errors 20–29.
- **From the Mac:** `cbmctrl upload <unit> 0x500 code.bin`, then write the
  header and the job byte with `upload`, and poll the job byte with
  `cbmctrl download <unit> 0x2 1 -` until bit 7 clears (about 0.1 s a call).
- **Order:** a `$C0` bump first (after a reset the controller doesn't know
  where the head is), then a `$B0` seek to track 18 before sector jobs: the
  seek teaches the drive the disk ID; without it reads fail with 29.
- **1571:** send `U0>M0` (1541 mode) first, and leave an execute job through
  `JMP $F969`, the job-exit address in both the 1541 ROM and the 1571's
  1541-mode ROM. Assemble with ca65 + ld65.
- **Write-protect sense:** `$1C00` bit 4 (0 = protected), readable with
  `cbmctrl download <unit> 0x1C00 1`.
- **Why a damaged header hides an intact sector**
  (c64-inside-commodore-dos p.405–409, checked against ROM 325302-01 +
  901229-05 read off a 1541, identical to VICE's): before a job the
  controller's SEAK (`$F3B1`) reads whichever header passes first and fails
  the job with `$09` (27) if its checksum is bad; the read job's SRCH
  (`$F510`) compares the whole GCR header, checksum and ID included (`$02`
  otherwise). With retries `d64copy` gets past a bad passing header; a
  single job doesn't.
- **Reading damaged sectors with your own drive code:** find the header by
  its sector and track GCR bits only (mask the checksum bits; the first
  header GCR byte is `$52`), then read the data block's 326 GCR bytes
  undecoded as the ROM does (256 to a buffer, 70 to `$01BA–$01FF`) and decode
  on the host. On a damaged disk with known content this read everything
  `d64copy` with retries did, plus one more sector, including a whole track
  whose headers had bad checksums. Works the same on a 1571 in 1541 mode.
- **The ROM's SYNC (`$F556`) times out after 20 ms**, so looping it to find a
  header fails with `$03` when a job starts inside a longer sync-free
  stretch. Wait a few revolutions yourself (65536 × 11 cycles ≈ 0.7 s);
  then "no sync" really means a blank track.
- **The 1-byte XOR checksum passes garbage about 1 in 256 times** (one
  damaged sector "passed" across retries): also require every 5-bit GCR code
  to be valid.
- **A checksum-failed sector is right up to some byte and wrong from there
  on**, at the same byte on every read and with every method in one drive
  (the read losing step at a defect, it seems). Another drive breaks it
  elsewhere: one damaged disk differed in 17 sectors between a 1541 and a
  1571. So retries in one drive don't help; read in several drives and merge
  the best of each.
- **Check the ROM before uploading code:** the bytes such routines rely on
  (`$F556` 24 bytes, `$F969` 16 bytes) are identical in the 1540, 1541,
  1541-II, 1570 and both 1571 ROMs VICE 3.9 ships, and an M-R takes a
  fraction of a second. **In a public repo keep SHA-256 sums of those
  regions, not the bytes: the ROM is Commodore's.** Of 47 drive ROMs checked,
  the regions also match in JiffyDOS, DolphinDOS, SpeedDOS and TurboAccess
  (not TurboTrans), but speeders change the code around them (the job loop
  `$F2B0–$F3B0` by 8–31 bytes, the job exit by 1–41): checking only entry
  points lets them through; a check of the job loop would refuse them.

### Drive behaviour

- **74,DRIVE NOT READY can be the head's position, not the disk.** After a
  reset or disk change the DOS checks readiness by reading one header on
  whatever track the head is on (1541 ROM `LC63D` → `LD00E`). On a blank or
  unreadable track it answers 74 until `I`, even after the head is back on a
  good track. Fix: bump, seek 18, `I`. (74's documented meaning:
  drive-1571-users-guide-1985 p.110.)
- **The 1571's write-protect sensor is optical:** clear tape over the notch
  lets light through and the disk stays writable. Use opaque tape.
- **The disk ID lives in two places:** the BAM (18/0 `$A2–$A3`, what a
  listing shows) and every sector header, written only by a format.
  Sector-level copies (`d64copy`) write the BAM, not the headers. To see the
  header ID: `I`, then `cbmctrl download <unit> 0x12 2` (`$12/$13` the ID
  learnt from the headers, `$16/$17` the last header read;
  c64-anatomy-of-the-1541 p.111). The ID is any two characters, not hex
  (drive-1571-users-guide-1985 p.18).
- A drive that keeps spinning after a knock (probably seen as a disk
  change) stops with `cbmctrl reset`.
- **Reading track 36 of a 35-track disk leaves the head there**, so after
  the next reset the DOS answers 74 (the rule above). The 40-track check
  below triggers it: run bump, seek 18, `I` after it. Tested on a 1571.
- **The drive's own Copy and Rename (`C0:`/`R0:`) leave the next `cbmwrite`
  failing with `71,DIR ERROR`** until `cbmctrl reset` (`I` doesn't help), on
  a 1541 and a 1571. Each failed write leaves a 1-block directory entry whose
  block the BAM doesn't count, so the next save can cross-link two files (a
  test disk got one). Reset after C/R; `V` removes the stray entry. Cause
  unchecked.
- **After a scratch, `cbmwrite` failed with `74,DRIVE NOT READY,18,00` on a
  1541** too, so the 1571's 2 MHz state (below) isn't the whole story;
  possibly the fast-transfer code `cbmread` leaves in drive RAM (unchecked).
  Safe rule: `cbmctrl reset` before any file write that follows other DOS
  activity.
- **The 1571's `FILES SCRATCHED` count is unreliable for long scratches:**
  `22` for 6 files, `42` for 10, `5;` for 13, though every scratch was
  complete; a 1541 counted 13 correctly. Check the directory, not the count.
  (A reused counter at `$86`, per c64-anatomy-of-the-1541 p.144, is a guess.)
- **After a reset the drive learns the disk ID from the track under the
  head.** A 35-track format (ID `36`) over an older 40-track one (ID `40`):
  with a reset before each one-track `d64copy`, reads beyond 36 alternated
  between fine and `[Fatal] 29, DISK ID MISMATCH,18,00`, because each read
  of the other ID leaves that ID learnt and the next failure leaves the head
  on 18. Fix: seek 18 and `I` before each read beyond track 36. Reproduced by
  hand on a 1541.
- **A 35-track format leaves an old 40-track format's tracks 36–40 alone even
  with cbmforng's demagnetize (`-c`)**, with their own ID (the trap above).
  Only erasing 36–40 removes them. A leftover shows as tracks 36–40 reading
  fine while 18/0 has no extended BAM (nothing at `$C0–$D3` SpeedDOS style or
  `$AC–$BF` DolphinDOS style): a 35-track disk, not a 40-track one.
- **A surface mark costs a sector or two per track,** at different sector
  numbers on each track since sectors don't line up across tracks: a
  new-old-stock disk with what looked like a fingerprint failed 21 sectors
  over tracks 19–35, and 6 after cleaning with isopropanol (tested once).
  **A scratch is not dirt:** two bad sectors on tracks 1–2 under a real
  scratch stayed after cleaning, and came back as 3 on the next format.
  Cleaning helps with what sits on the surface, not damage to the coating.
- **A disk marked bad may only have had a bad format.** Of four flippy sides
  marked bad, three read perfectly (all 768 sectors) after an erase, a
  40-track format with the head bump and a track-by-track read; the fourth
  had a real scratch. Earlier `-n` formats (below) may explain some such
  marks (a hypothesis).
- **Editing 18/0 with sector jobs (e.g. renaming a disk) needs `I`
  afterwards:** the DOS keeps the BAM in drive RAM and writes that copy back
  with the next save, which would undo the edit. (Tested that the rename
  with `I` works on a 1541; the undo without it wasn't tried.)
- **An empty 1541:** `cbmctrl dir` answers `74,DRIVE NOT READY,00,00`;
  after `I`, `21,READ ERROR,18,00` (2–3 s of retries with head movement);
  later `dir` calls answer 74 at once until `I` or a disk change. A 1541
  can't sense a disk, so an unformatted disk looks the same.
- **Noticing a disk change:** a drive can't signal the host on the serial
  bus, so the host must poll. The DOS's WPSW flag at `$1C` ("a change in the
  write protect status", c64-inside-commodore-dos p.219; last state LWPT
  `$1E`) is set by the ROM's END routine (`$F99C`) on every change of the
  sensor and zeroed when the DOS reads the BAM (p.281). `cbmctrl download 8
  0x1c 3` reads it without the motor; once a second is cheap. A drive reset
  makes the DOS report a change by itself.
- **The 1541's write-protect sensor, step by step:** a disk going in or out
  always passes through "blocked" (`$1C00` bit 4 = 0), protected or not; an
  empty drive reads 1, like a seated write-enabled disk (drive-sams-cd4-1541
  p.17 agrees); the lever isn't sensed. So `$1C` catches every swap but can't
  tell in from out. Old write-protect tabs can let light through: opaque tape
  plus black marker worked.
- **After disk swaps the DOS can keep the old disk's ID** and answer
  `29, DISK ID MISMATCH,18,00` (then `18,01`) to a listing until `I`.
- **A 1571 can fail to read a disk right after insertion** (no sync for
  three turns, 3 of 4 insertions of one flippy side, while another 1571 read
  it every time): likely the disk not gripped or turning. Reinsert.

### What's on a disk besides its files

- **Games and demos with their own loader keep data that no file owns**,
  loaded by track and sector: sectors the BAM marks used that no directory
  chain reaches, and sectors on track 18 outside the directory chain. A
  file-by-file copy or rebuild (c1541 `-write` of each file into a fresh
  image) breaks such disks; a sector copy (`d64copy`, a `.d64`) keeps them.
  Non-blank sectors the BAM marks *free* are normally leftovers of scratched
  files. General C64 knowledge, not yet tested on a real game disk.
- **Two directory entries at the same start sector** with the same type and
  size are one file under two names (a common trick, e.g. a `*` entry); with
  a different type they are damage, a cross-link (seen after the Copy/Rename
  `71` failure above: a SEQ and a USR file both at 2/0).

### opencbm tools: tested quirks

- **Exit codes lie:** `cbmread`/`cbmwrite` exit 0 on failure. Judge by the
  output (`[Fatal] ...`, a DOS status other than 00) and, for reads, that the
  file exists. `d64copy` creates the image at full size before reading, so
  only its final `N blocks copied.` proves a complete read.
- **`cbmctrl reset` + 2 s before every `d64copy`:** right after
  `cbmread`/`cbmwrite` it can stall (once leaving the drive dead until a
  power cycle).
- **Reset after every `d64copy` on a 1571:** it can leave the drive at 2 MHz
  under its 1541-mode DOS (VIA 1 `$1801` bit 5, PA5, still set: the 1/2 MHz
  select, per drive-1571-service-manual-1986 p.6 memory map and p.32
  schematic; p.12 describes the line). Directory reads work, but every file write fails
  with `74,DRIVE NOT READY,18,00` until a reset.
- **One opencbm process at a time:** a second fails at once with
  `LIBUSB_ERROR_ACCESS`, so stop a running `d64copy` before resetting.
- **Stop tools with SIGTERM, never SIGKILL first:** `d64copy` exits on
  SIGTERM within a second and the bus stays usable; SIGKILL mid-transfer is
  the suspected cause of xum1541 lockups that needed a USB replug. So no
  `subprocess.run(timeout=…)` (it SIGKILLs), yet a hung `cbmctrl` never
  returns, so always run probes with a timeout of your own.
- `cbmforng` uppercases its NAME,ID argument; `cbmctrl dir` prints names in
  lowercase.
- **`cbmread` also leaves a 1571 at 2 MHz** (`$1801` `$99` after a reset,
  `$38` after one `cbmread`); reads stay fine and DOS commands run about
  twice as fast.
- **`cbmwrite` takes the file type from the local name cut to 16
  characters**, even with `-o`: `abcdefghijkl.usr` was written as USR,
  `abcdefghijklm.usr` as PRG. Pass `-f P|S|U|D` explicitly.
- **`cbmread` opens files as PRG:** SEQ and USR need `name,s` / `name,u`, or
  it fails with `64, FILE TYPE MISMATCH`.
- **`cbmctrl command` sends its text raw** (no PETSCII conversion), so file
  names in DOS commands must be uppercase ASCII. A lowercase `S0:name`
  matches nothing and still answers `01, FILES SCRATCHED,00`.
- **`cbmforng -r 2` prints the measured RPM** (e.g. `|297.31|`) while
  formatting: a free speed check (stock drives here: 300.5–301.3).
- **On a damaged disk, read track by track, never the whole disk at once.**
  A whole-disk `d64copy -r 0` hung after track 17 heading into unformatted
  tracks, and the drive then answered nothing (`detect` empty,
  `cbmctrl status 8` → `unknown status value: 170`) until a power cycle. One
  track at a time (`d64copy -s T -e T -r 0 -E always`, a reset before each)
  never took the drive down: unformatted tracks gave up in 5–7 s, and the
  odd single-track hang (no output for 30 s) cleared with a reset.
- **A one-track read returns a full-size image plus a per-sector error
  table** in job-code terms: 1 = OK, 3 = no sync, 5 = data checksum; the rest
  of a track after a no-sync sector comes back as 0 (not read).
- **Retries off (`-r 0`) shows marginal sectors,** and repeatably: two
  sectors failed once in a full read but read fine track by track; two
  reads of one format gave exactly the same 21 bad sectors.
- **`cbmforng -n` (no head bump) is safe only with the head known to be on
  track 1.** Used once with the head left on 18, it took 24 s instead of
  15–17 with the head rattling against the stop, the real track 18 kept its
  old format (though the listing showed the new name), and tracks 24–30 had
  errors on their last sector. Best reading: it took track 18 for track 1.
  **The formatter's own "OK" proves nothing after `-n`:** it reported
  success, and the listing showed the new name until a reset recalibrated
  the head. Others report the same (web-sourced, found by Pete, unchecked:
  a Lemon64 thread "Open CBM disk write errors", 2024-06-12,
  lemon64.com/forum/viewtopic.php?t=84838: `-n` formats right after
  power-on failed, starting at a wrong physical track and writing track
  numbers that don't match their place). OpenCBM's own docs only warn about
  misaligned drives. After any doubtful format: erase, format with the bump,
  read back track by track.
- **`cbmforng` on an empty drive exits 0** and prints `00, OK,00,00` plus a
  statistics line for track 1: check a format with a listing, never by exit
  code.
- **`d64copy` reads track 18 through the DOS before every transfer**
  (inferred: every one-track read on an empty drive failed after 4.4 s with
  `[Fatal] 21,READ ERROR,18,00`, whatever track was asked). A disk with a
  dead track 18 gives `d64copy` nothing; drive code (above) still can.
- **`d64copy -r 5` rode out a disk pulled out twice mid-read** (682/683
  sectors) and reported nothing; the `$1C` flag would show it, but a reset
  at the end clears it.
- **`LIBUSB_ERROR_ACCESS` from `cbmctrl detect` means another opencbm
  process holds the adapter,** not "no drive": wait and ask again.

### 40-track disks

- `cbmforng -x` formats 40 tracks and writes a SpeedDOS-style extended BAM
  at 18/0 `$C0–$D3`; the stock DOS still reports 664 blocks free, so a
  listing never shows a 40-track disk. Only reading track 36 does
  (`d64copy -s 36 -e 36`, about 3 s: 17/17 sectors = 40-track, none =
  35-track, some = a decayed 40-track disk).
- A 35-track format leaves an earlier 40-track format's tracks 36–40
  readable, data and all. Writing $55 over them in write mode (code in the
  drive, above) is the way back to a true 35-track disk without a degausser.
- The stock DOS refuses a file whose chain reaches track 36
  (`67,ILLEGAL TRACK OR SECTOR,36,00`).
- A 40-track image needs a disk formatted to 40 tracks; onto a 35-track
  format, tracks 36–40 give seek errors.
- VICE's `c1541` edits files on tracks 1–35 of a 40-track image and leaves
  36–40 and the extended BAM (SpeedDOS or DolphinDOS style) byte-identical,
  but never writes beyond 35 (664 free; when full,
  `67, ILLEGAL SYSTEM T OR S, 36, 01`).

### VICE and real drives

- **VICE with a real drive (OpenCBM device) on macOS doesn't work yet.** The
  official VICE 3.9 build has hardened runtime and won't load Homebrew's
  libopencbm; an ad hoc re-signed copy loads it, but `LOAD"$",8` gave
  `?DEVICE NOT PRESENT`. Parked in `../xum1541/OPEN.md`.
- **Testing hardware tools without hardware:** xum1541's `tests/` puts fake
  opencbm tools on `PATH` (`tests/fake_opencbm.py`: simulated drive memory
  and job queue running sector jobs against a real `.d64`, canned output
  from real runs, a `.d64` builder). The pattern suits any project that
  drives hardware through command-line tools.
- **A no-progress watchdog instead of a timeout:** stop a tool only when it
  has printed nothing for N seconds (45 s for opencbm); a slow tool that
  still prints is crawling, not stalled. Retry once, after a reset, only
  repeatable operations (reads, full image writes, formats), never a partial
  file write, and show every stall and retry to the user. (`stream_cmd` and
  `stream_retrying` in `../xum1541/diskmasher.py`.)
- **Hardware test practice** used there (`../xum1541/HARDWARE-TESTS.md`,
  "Strategy"): confirm the disk in the drive is the agreed test disk before
  any write or format; batch each drive's tests to save the flimsy 6-pin DIN
  connectors; prefer worn disks; keep a per-drive coverage matrix and mark
  cells stale when the code changes; run long unattended read loops with a
  watchdog.
- **Quick disk health test: erase, format, then a track-by-track read with
  retries off** (about 7 minutes on a 1541). Writing five patterns ($00,
  $FF, $55, $AA, random) to every sector and reading each back twice (24
  minutes) found nothing more, on two disks. Code: `check_disk_health` in
  `../xum1541/diskmasher.py`; prototypes in `../xum1541/tools/trackread.py`
  and `tools/health.py`.
- **Undo a directory rewrite by reordering, never by writing the old bytes
  back.** A saved directory goes stale as soon as anything is saved or
  scratched; written back, it points at reused sectors and cross-links them.
  Instead compare the current entries (type, start sector, name, size) with
  the backup's as a multiset, refuse if they differ, otherwise only reorder
  the current entries (`undo_rearrange` in `../xum1541/diskmasher.py`,
  tested on a 1541, refusals included).
