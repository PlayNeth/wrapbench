# Changelog

## 1.1.1
- **2d-8bit no longer measures its own arithmetic.** It worked out each of the screen's 307,200
  bytes with a division, more than half of its frame with a fast wrapper; the rows are now
  copied from one made beforehand. **2d-8bit's results can't be compared with 1.1.0's** (they
  are much higher). d3d7-tl's and d3d7-colorkey's vertices take less of a frame too (SSE2):
  both rise a little with a fast wrapper. The pictures are the same. wrapbench now needs a
  processor with SSE2.
- **Fixed:**
  - 2d-window ran in whatever size a wrapper had left the window at after the fullscreen
    tests, rather than in the size asked for.
  - A test that didn't flip could carry the note of a forced vsync from the test before it.
  - With `-repeat`, a round skipped at once (Esc) threw away that test's other rounds.
  - `-w` and `-h` have a smallest size (`-w 64` crashed), and a name `-only` doesn't know is
    reported at the end of the results.
  - Closing the window (Alt+F4) stops the run as Q does, with the results so far.
- **A test that can't be set up says at which step more often:** textures, colour keys, Z
  buffers, lights, materials, matrices and execute buffers are now named with their error.

## 1.1.0
- **Seven new tests (14-20)**, each a path where wrappers differ and that no test measured:
  - **2d-window:** a game in a window: frames drawn into an offscreen surface and blitted onto
    the primary through a clipper, in the desktop's mode.
  - **d3d7-lock:** the 3D frame locked between EndScene and Flip, read and written to (a HUD
    or effect drawn in software over 3D): a wrapper's read-back of the GPU's image and its
    way back up.
  - **d3d7-texupload:** four 256x256 video-memory textures rewritten every frame (video,
    animated surfaces drawn through Direct3D).
  - **d3d6-tablefog:** d3d6-mesh with linear table fog.
  - **d3d7-lights:** d3d7-mesh with 12 lights, more than Direct3D 9's fixed pipeline lights
    at once.
  - **d3d7-colorkey:** 2000 colour-keyed quads through COLORKEYENABLE.
  - **d3d7-palette:** an 8-bit palettized texture whose palette changes every frame.

  Tests 01-13 are unchanged: their results compare with 1.0.2's. The name column is two
  characters wider for the new names.
- **`-repeat n`:** every test n times, the tests taking turns (a round of all of them, then
  the next), and each test's line the run with the median average, with every run's average
  and how far apart they are. A test whose result moves with the machine (a run of d3d7-vb
  read 18% low in one full run, and not when run again) shows it.
- **The results are listed by test number** at the end of the run, whatever order the tests
  ran in.

## 1.0.2
- **The tests' own arithmetic no longer takes most of a frame.** d3d7-tl moved its 20,000
  triangles with 160,000 sines and cosines a frame: about 4 ms on a 2.7 GHz Xeon under Wine,
  of frames that took 4 to 4.5 ms with the wrappers compared, so the test measured itself
  and little of the wrapper. 2d-sprites and 2d-8bit spent 4,000 and 1,000 a frame the same way
  (about a tenth of a fast wrapper's 2d-sprites frame), d3d7-states 3,000. Each angle is now
  the sum of a part that changes with time (a few sines a frame) and a part from a table made
  once: d3d7-tl's vertices take 0.2 ms a frame on the same machine. The pictures move as
  before (within 0.0002 of a pixel). **d3d7-tl's results can't be compared with 1.0.1's**
  (they are much higher); 2d-sprites, 2d-8bit and d3d7-states rise a little with a fast
  wrapper.

## 1.0.1
- **A coarse clock is also found from frames longer than its step.** 1.0.0 noticed a clock
  moving in steps (3.9 ms on some Wine setups) only where frames measured no time at all. A
  test whose frames took longer than a step (d3d7-tl: 4.5 ms a frame) measured each frame
  as one or two whole steps, so its median and 1% low were the clock's steps (256.0 and
  128.0 fps). Now a test whose frame times are nearly all a few values, a step apart, takes
  its median and 1% low over runs of frames too, and says so. The average was right and is
  unchanged.

## 1.0.0
The first release.

- **13 fullscreen tests:**
  - 2D: colour fills, colour-keyed sprites, stretched blits, Lock, GDI text, an 8-bit mode
    with an animated palette.
  - Direct3D 7: transformed triangles, lit meshes from memory and from a vertex buffer, state
    changes.
  - The same meshes through Direct3D 6 (IDirect3DDevice3), Direct3D 5 (IDirect3DDevice2) and
    Direct3D 1–3 execute buffers.
- **A frame counter** in each test, drawn through the API under test.
- **Results:** average, median, 1% low and worst frame. The median and 1% low are taken over
  runs of frames where the clock is coarse. Results are appended to `wrapbench.txt` with the
  `ddraw.dll` that was loaded.
- **Failures are named:** a setup step or drawing call that fails is named with its error
  code, and so is a Flip that refuses `DDFLIP_NOVSYNC`.
