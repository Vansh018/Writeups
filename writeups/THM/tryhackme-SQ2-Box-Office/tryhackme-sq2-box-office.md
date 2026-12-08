# TRYHACKME - SQ2: BOX OFFICE (AOC 2026 SIDEQUEST)

## 1. The brief

SQ2 - Box Office is a holiday-themed sidequest from TryHackMe's Advent of Code 2026 track. The framing: a five-player team is stuck on Mt. Ransommit, and the antagonist ("the Bandit Yeti") taunts them with a short rhyming video after they beat some earlier stage of the event. The task text is blunt: find the code hidden in the tape, and you move 100m up the mountain.

The only artefact handed over is a single `.mp4` - a looping animated Yeti head with a TTS voiceover reading an eight-line poem. No hash, no second file, no further hints. Everything has to come out of that one video.

## 2. First pass: is it in the video itself?

Start with the obvious channels before assuming anything is layered on top.

```bash
ffprobe -v quiet -print_format json -show_format -show_streams -show_chapters video.mp4
ffmpeg -i video.mp4 -vf fps=1 frames/frame_%03d.png
```

The frames are a single static illustration (a grinning Yeti head) with a subtle breathing/glow animation - no flashed text, no QR code, no single-frame insert. A mean-brightness diff across every extracted frame (not just the 1fps sample) confirms the only outliers are the fade-in/fade-out at the very start and end.

Audio next. Pulled it out as PCM, then checked the usual steganography hiding spots:

```bash
ffmpeg -i video.mp4 -vn -acodec pcm_s16le -ar 48000 -ac 1 audio.wav
```

- Spectrogram up to 24 kHz (Nyquist for a 48 kHz file) - looked for an Aphex-Twin-style image hidden in the high end. Nothing; the track just rolls off cleanly above ~18 kHz, consistent with a lossy source re-encoded to PCM.
- Left/right channel diff - the stereo track turned out to be a duplicated mono source (diff was encoder noise, not a hidden signal).
- Waveform envelope across the full 46 seconds - continuous speech the whole way through, no isolated morse/DTMF segment tacked on the end.
- Offline ASR (`pocketsphinx`, since the sandbox had no path to a hosted Whisper model) - transcribed the poem reasonably well, which only confirmed the audio *is* just the poem being read aloud. Nothing hidden in the delivery.

Conclusion: the video track is flavour, not the payload. Whatever "look deep within it" means, it isn't a media-steganography trick on the visible stream.

## 3. Container forensics: there's more after `mdat`

No code in the media streams means the next place to look is the container itself. MP4 is just a sequence of length-prefixed boxes (`ftyp`, `moov`, `mdat`, ...), so it's quick to walk by hand instead of trusting a single tool's summary:

```python
import struct

with open('video.mp4', 'rb') as f:
    data = f.read()

pos = 0
while pos < len(data):
    size = struct.unpack('>I', data[pos:pos+4])[0]
    boxtype = data[pos+4:pos+8].decode('ascii', errors='replace')
    print(pos, boxtype, size)
    pos += size
```

Output:

```
0       ftyp   32
32      moov   36417
36449   free   8
36457   mdat   9809438
9845895 free   7487
```

That trailing `free` box is the tell. `free`/`skip` atoms are just padding - a player is supposed to ignore them - and 7,487 bytes of padding tacked onto the very end of the file, after all real media data, is not something an encoder produces by accident. Classic place to smuggle a payload inside a container that still opens and plays normally in any video player.

## 4. The second riddle, and the polyglot trick

Dumping the box's payload (past its 8-byte header) turns up plain ASCII at the start, then binary:

```python
chunk = data[9845895:9845895+7487]
payload = chunk[8:]
print(payload[:335].decode('ascii'))
```

```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.

7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

Two things jump out. First, `7f454c46` is the ELF magic number (`\x7fELF`) - the hex string is a 64-byte blob, exactly the size of an ELF64 header. Second, the riddle is describing the exploit in-world: *"strike the head from the reel, sixty-four runes overwrite"* = overwrite the first 64 bytes with this header; *"the elf beneath wakes"* = underneath is an ELF binary.

The twist is in where that header's fields point. Parsing the 64 bytes gives `e_phoff` (offset to the program header table) of **9,846,238** - and that number isn't relative to the small binary blob sitting after the poem. It's the *absolute byte offset inside the original `.mp4`* where the rest of this `free` box's payload lives (`free`-box start `9845895` + 8-byte box header + 335-byte poem/hex text = `9846238`, to the byte).

That only makes sense one way: the ELF header isn't meant to be prepended to the trailing binary blob in isolation. It's meant to be written over the **first 64 bytes of the entire `.mp4` file**. Do that, and the whole file becomes a polyglot - still a playable MP4 (nothing in the middle changed), but also a valid ELF64 executable, because every offset in that planted header was pre-computed against the full file's byte layout.

## 5. Building the polyglot

Patch the real ELF header over the first 64 bytes of the original file, in place:

```python
with open('video.mp4', 'rb') as f:
    data = bytearray(f.read())

header_hex = '7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000'
data[0:64] = bytes.fromhex(header_hex)

with open('polyglot.elf', 'wb') as f:
    f.write(data)
```

```bash
file polyglot.elf
# polyglot.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header

readelf -l polyglot.elf
# Program Headers:
#   LOAD  0x0000000000000000  ...  covers the whole file, mapped at 0x400000
```

It parses clean - one `PT_LOAD` segment spanning essentially the entire file, mapped at `0x400000`, entry point deep inside what used to be the `mdat` box. `chmod +x` and it runs.

One practical snag worth flagging: the binary has no section headers and draws a continuously animated terminal UI, so naive `./polyglot.elf > out.txt` style capture under a shell `timeout` hangs or gets killed outright - it never stops drawing on its own. Driving it needed a real pty (Python's `pexpect`) with bounded, timed reads rather than blocking reads-to-EOF.

## 6. Running it: an ANSI terminal game appears

Under `pexpect` with a sized pty (`dimensions=(40,100)`), the binary draws a bordered terminal screen: a pixel-art "RANSOMMIT" banner, then a small walled room with a player (`@`), four crates (`A B C D`), and a row of letter tiles above them. Static instructional text underneath spells out the rules directly:

```
To get the flag, push crates A B C D onto letter tiles.
Their final positions must ascend from left to right.
For example, the flag could read:   ACB  FCHDJ

↑↓←→/wasd move   u/z undo   r reset   q quit

See you in the next challenge.  Or not...
```

So it's Sokoban, with a twist in how the solved board gets read back out - covered in section 10.

## 7. Reconstructing the board - colour, not glyphs

To solve this programmatically I needed the wall map, not just a screenshot. First attempt: a small terminal emulator that tracks cursor-positioning escapes (`\x1b[row;colH`) and writes characters into a 2D grid. That reproduces the visible layout, but it under-specifies the room: walls and open floor *both* render as a plain space character, so a naive glyph-only grid can't tell them apart - and that distinction is exactly what determines which pushes are legal.

The fix was to also track SGR truecolour state (`\x1b[38;2;R;G;Bm` foreground, `\x1b[48;2;R;G;Bm` background) per cell, parsing both components out of each escape sequence instead of overwriting one "last colour seen" field. With that in place the distinction falls out immediately:

| Cell type | Background RGB |
| --- | --- |
| Wall | `58,58,70` |
| Floor / tile (empty) | `18,18,24` |
| Crate (any letter) | `176,120,48` |

Reconstructed room (rows 11-17, cols 33-44; `#` wall, blank floor, letters as drawn):

```
############
##BCD#FGHIJ#
#  #      ##
# B C#D##A #
# #        #
#   #@ #####
############
```

Row 12 is the tile row: `B C D` then a wall column, then `F G H I J` - three tiles, a wall, five tiles. Row 14 holds the four crates at the start. Rows 13 and 15 are open floor that bridges *around* the row-12/row-14 wall column, which turns out to matter a lot for solvability (section 9).

I validated this map against the real binary rather than trusting it blind: replayed a scripted key sequence through `pexpect`, and after every keystroke compared my simulator's predicted player + crate positions against positions decoded live from the actual screen (crate cells identified by that `176,120,48` background, to avoid confusing them with same-lettered tile labels on row 12). Every step matched - the mechanics are plain Sokoban: walls block movement, a crate can be pushed one cell if the cell beyond it is clear floor, and the player ends up where the crate was.

## 8. Modelling the puzzle

First instinct was a plain step-level BFS: state = (player position, crate positions), one move per edge, goal = "crates sorted by column read A, B, C, D." That's wrong in two ways that cost real time to find:

- **Too loose a goal.** Sorting purely by column lets two crates tie on the same column (one above the other, off the tile row entirely) and still satisfy a naive `sorted(..., key=column)` check. That produced a 28-move "solution" that looked right on paper and did nothing in the real game - no win state, because the crates weren't actually resting on tiles.
- **Too literal a notion of reachability.** Eyeballing the wall map, it looks like the four crates sit in three disconnected pockets (left group B/C, an isolated D, and A off to the right), which would make the stated goal (A leftmost, D rightmost) physically impossible. That's wrong too: row 13 is open floor that runs underneath the row-12/row-14 wall column, so a crate can be walked *around* the gap rather than through it. Proven empirically - a scripted push sequence moved crate A from its starting column (42) all the way to column 36, routed entirely through row 13.

Corrected model: goal state requires **every** crate to be on row 12 (i.e. actually resting on a tile - row 12 only has non-wall cells at the eight tile columns, so this is equivalent to "on a tile"), with their columns, read left to right, spelling A, B, C, D.

## 9. Solving it: push-based search

Even with the corrected goal, step-level BFS (branching on all four walk directions every move) blows past 2-3 million queued states with no solution in sight - the open floor in rows 13/15 gives the player huge freedom to wander, and nearly all of that freedom is irrelevant to the puzzle. The fix is to branch on **pushes**, not steps:

- A state is `(crate positions, the region the player can currently walk to)`, not `(crate positions, exact player cell)`. Two player positions that can reach each other without touching a crate are the same state - canonicalise by picking the smallest reachable cell as the representative.
- From each state, flood-fill the player's reachable region once, then for every crate and every direction, a push is legal only if the player can *reach* the cell on the opposite side of the crate, and the cell beyond the crate is clear floor (not a wall, not another crate).

```python
def reachable(player, crates):
    seen = {player}; q = deque([player])
    while q:
        cur = q.popleft()
        for dr, dc in DIRS.values():
            np = (cur[0]+dr, cur[1]+dc)
            if not is_wall(np) and np not in crates and np not in seen:
                seen.add(np); q.append(np)
    return seen

# for each crate, each direction:
#   push_from = crate - direction ; target = crate + direction
#   legal iff push_from in reachable(player, crates) and not is_wall(target) and target not in crates
```

This collapses the search from millions of step-states to roughly 300,000-400,000 push-states, and it terminates: a unique sequence of **32 pushes** satisfies the goal (crates ending on tile columns 37, 39, 42, 43 - reading A, B, C, D left to right).

The push list only gives *which* crate moves *where*; it still needs a walking path from the player's current cell to each push's launch cell, which I filled in with a plain per-push BFS over open floor (crates included as obstacles). Expanded out, the 32 pushes become **212 individual keystrokes**. Every single one was replayed against the actual running binary over `pexpect` and cross-checked frame-by-frame against the colour-based board decoder from section 7 - no divergence from the predicted state at any point, confirming both the wall map and the push mechanics were modelled correctly from the start.

## 10. Reading the code

This is the step that's easy to get backwards. The in-game example - `ACB  FCHDJ` - looks at first glance like "here's a sample flag, made of crate letters." It isn't. Dump its exact bytes and the spacing gives it away: there's a **double space** sitting at exactly the column where the wall is. The example isn't a flag string, it's a *picture of the tile row*, with each crate's letter drawn over the tile it's currently resting on and every untouched tile showing its own label.

Reading convention, walking left to right across row 12's eight tile columns and writing the wall as a hyphen, with made-up letters standing in for the room's actual ones:

```
tile:   P  Q  R  |  S  T  U  V  W
solved: P  Q  X  |  Y  T  U  Z  W
```

Tiles not covered by a crate keep showing their own letter; the four that got a crate show that crate's letter instead.

Since AoC 2026 is still a live, running event at the time of writing, the actual solved string / flag for this room isn't reproduced here - publishing it would hand the answer to anyone still working the sidequest. The method above is exact and reproducible: apply the same reading to your own solved board (section 9's 212 keystrokes reach it) and the code falls out directly.

Both readings of the in-game *example* happen to produce an 8-letter string, which is exactly what makes it a good trap - the letter content alone doesn't disambiguate the two interpretations. The layout does: three tiles, a wall, five tiles is the `ABC-DEFGH` shape, not four crate-pairs. Worth remembering for the next challenge that hands you a formatted example: check the raw bytes and spacing, not just the letters.
