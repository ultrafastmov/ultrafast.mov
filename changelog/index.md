# Changelog · ultrafast release notes

> Every ultrafast release and what it changed, newest first, with the numbers measured. Latest: 0.6.3, large scenes export faster.

URL: https://ultrafast.mov/changelog/

Changelog

# Every release, what changed.

What each ultrafast release changed, newest first, with the numbers measured. The same notes are on [GitHub releases](<https://github.com/ultrafastmov/ultrafast/releases>).

  1. **0.6.3** Large scenes export faster
  2. **0.6.2** Films with groups in groups are fast again
  3. **0.6.1** Commands end cleanly, deep scenes in one go
  4. **0.6.0** Whole scenes drawn in one go
  5. **0.5.0** Figures that walk, sit and hold things by themselves
  6. **0.4.3** Less GPU memory for crowds of layers
  7. **0.4.2** Raymarch glass rims as lines
  8. **0.4.1** uf edit saves the document
  9. **0.4.0** Close-up hands, figures that sit like people, cuts where they're written
  10. **0.3.0** Illustrated films, and exports that go on
  11. **0.2.3** Shared layers stay sharp, less GPU memory
  12. **0.2.2** Beats that keep to the music, SVGs as a browser shows them, and batches that catch typos
  13. **0.2.1** Fixes found converting Lottie files
  14. **0.2.0** Smaller files, sooner
  15. **0.1.1** Every deliverable from one document
  16. **0.1.0** The first release

0.6.3

26 December 2026Latest

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.6.3>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.6.2...v0.6.3>)

## Large scenes export faster

Large scenes export faster, the largest several times, on a Mac too; check takes a fraction of the time on long films; and copies of a layer are whole and sharp.

**Faster**

  * **Large scenes export faster, the largest several times.** The GPU used to draw the pictures a frame is made of one after another, each waiting for the one before. It now draws side by side what doesn't need another's picture, and what stands still isn't drawn or worked out again. Five of the largest scenes tried, 8 seconds each at 1080p60 with motion blur on an RTX 5090: 13 s instead of 66, 21 instead of 99, 5.3 instead of 33, 3.4 instead of 14 and 4.0 instead of 15. One second of the same kind at 4K60: 4.3 s instead of 10.3. Scenes that were quick to draw take as long as before.
  * **On a Mac too.** Half a second of 24 large scenes on an M4, at 1080p60 with motion blur: 65 s in all instead of 93. As drafts at 900p, 28 scenes: 50 s instead of 82, the best in 44% of the time.
  * **Drafts gain as well.** Half a second of 101 large scenes as drafts at 540p, on an RTX 5090: 21.5 s in all instead of 27.8, the best in 45% of the time. A film of 40 cards, each with a shadow of its own, exports as a 1080p draft at 520 frames a second instead of 205.
  * **`check` is several times faster on long films.** It laid every twenty seconds of a film out three times, one after another. Now it does so once, up to four stretches side by side where cores and memory allow. On a computer with 32 threads and an RTX 5090, a film of 12 minutes took 35 s instead of 186, with the same report.

**Fixes**

  * **Copies (`instances`) show the whole layer, and are sharp.** A copy is stamped from one picture of the layer. For a layer that glows, casts light, throws sparks, is displaced, outlined or cut out by brightness, that picture ended at the frame's edges: what the layer draws above or to the left of its (0, 0) was missing from every copy. Other copies were blurry, because something that never shows or lies far away had made the picture much too large, and under a lamp close by a copy could have its dark edge on the wrong side. All of that is fixed; copies in finished films can look different for that reason.
  * **A warp by`twirl` over a still scene shows its edges in time.** This was the first known issue of 0.6.2.
  * **A very wide blurred shape no longer loses its right end.** This was the second one.
  * **`{"do": "bring", "to": [560, 520]}` and `touch` move a hand in every film.** A place in pixels was ignored unless something in the film had a name or was stuck to something else. `check` now also says when such a place is out of reach.
  * **For programs that use the crates:** renderers on several threads that share one `Device` could draw wrong pictures with some graphics drivers. The `ultrafast` program doesn't do that and wasn't affected.

**Good to know**

  * **Pictures.** Where a glow or a wide blur fades out, a color can differ by one level of 255 from 0.6.2's. Copies can differ by more, as said above. Everything else is the same.
  * **Memory.** Scenes in which much stands still can keep more on the GPU: of seven large ones at 4K, one took 1.2 GiB more (16.2 instead of 15.0), and two took 2 and 8 GiB less. `check` of a long film needs more of the computer's memory while it runs: 6.7 GB instead of 3.6 for the 12 minutes above. With less to spare it looks at fewer stretches at once.

**Not tested**

  * **Windows on a real computer.** The code compiles for it.
  * **Intel graphics and separate AMD cards.** On Linux, 0.6.3 was tested on an NVIDIA RTX 5090, on the graphics built into an AMD processor, and with drawing on the processor alone.
  * **Macs other than an M4 with 16 GB.**

**Different from 0.6.2**

  * The Python and npm SDKs stay at 0.1.10.

0.6.2

26 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.6.2>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.6.1...v0.6.2>)

## Films with groups in groups are fast again

Films with many groups in one another export fast again, drafts of large films take a fraction of the time, large scenes no longer run a Mac out of memory, and compiled kernels stay within 4 GB on disk.

**Fixes**

  * **Films with groups in groups are fast again under motion blur.** 0.6.1 draws deeper scenes in one go than 0.6.0 did, but a few parts of each frame then took a slow path. A large film was slower with it if many of its groups lie in one another, each faded, masked, blended or recolored as one, or if it shows a scene in two versions over one another, such as day fading into evening. Of 390 scenes timed on an RTX 5090, 43 took over 10% longer with 0.6.1 than with 0.6.0, 13 of them more than twice as long, and the worst 13 times. Next to nothing takes the slow path now. The three scenes in 0.6.1's known issue, one second each at 4K60: 1.6 s with 0.6.0, 6.8 s with 0.6.1 and 1.2 s now; 2.1, 4.8 and 0.8 s; 6.3, 14.0 and 2.5 s. The one on an M4, 60 frames at 1080p: 14.3, 16.2 and 12.5 s. No scene is slower than with 0.6.1, and one is slower than with 0.6.0 (6.6 ms a frame at 4K instead of 4.8; 0.6.1 took 123). Most pictures are the same as 0.6.1's to within one level of 255; a few scenes differ by more at some edges.
  * **Pictures that change at every step of the motion blur no longer slow the whole frame down.** Where a scene showed more of them than the GPU reads at once, all of it was drawn layer by layer. It is now drawn in one go at each step. One such scene, half a second at 4K60: 5.7 s with 0.6.0, 32.1 s with 0.6.1 and 26 GiB of GPU memory, 4.1 s and 8 GiB now.
  * **A large scene with hundreds of pictures no longer runs a Mac out of memory.** On a Mac, ultrafast kept each buffer to 256 MB, too little for such a scene from 1080p on. The scene was then drawn layer by layer, and the export could end for lack of memory. A buffer can now be as large as Metal allows, up to 4 GB. Two such scenes on an M4 with 16 GB, 30 frames each at 1080p: 0.6.1 ran out of memory in both, 0.6.0 in one of them. They now take 12.4 s with 4.0 GiB and 14.4 s with 3.2 GiB.
  * **Compiled kernels no longer fill the disk.** They were kept without a limit, and with an NVIDIA driver each pipeline took 2 MB: heavy work could add 100 GB in a day. A pipeline now takes some 80 KB, and all of them stay within 4 GB; what was used in the last seven days stays beyond that, up to 20 GB. `ULTRAFAST_KERNEL_CACHE_GB` sets another limit, `0` none. Files kept by older versions go first.
  * **`match-font` finds the font on a computer with many of them.** It drew only the 400 faces that came closest by their widths and could miss the right one; now it draws up to 4,000. On a computer with 3,114 faces, a line set in Liberation Sans Bold came back as Comfortaa before, and as Liberation Sans Bold now, in about 3 s. `reconstruct` finds its fonts the same way.

**New**

  * **Drafts of large films with motion blur take a fraction of the time.** `--quality draft` leaves motion blur out, and such a film was then drawn one path at a time, which could take longer than the film itself. A draft is now drawn in one go, as its film is: typically 2 to 4 times faster. The first minute of a large film took 5.0 s at 540p instead of 39.5 s on an RTX 5090, and 20 s of another one 18.4 s instead of 126.7. Finished exports don't change by this. A few things to know: edges in a draft can differ very slightly from those in an earlier version's; a draft with many separately shadowed cards can be slightly slower (0.41 s instead of 0.38 s for 40 of them); the first draft on a computer can take a few seconds longer, once, while kernels compile; and some drafts use more graphics memory, others less (the two above: 5.3 GiB instead of 4.0, and 4.6 instead of 13.7).
  * **A component can know how large it is seen.** One with a param called `scaled_by` (default 1) is told how much the cameras and transforms over it enlarge it. A face can have dots for eyes across a street and whole ones in a close-up: `"opacity": {"expr": "smoothstep(1.5, 2, $scaled_by)"}`.

**Known issues**

  * **A warp by`twirl` can show the edge of a still scene late.** In films with motion blur, a still scene of 128 shapes or more that is warped by `twirl`, under a camera that zooms out, can show what comes into view at the right or lower edge up to 64 pixels late. 0.6.0 and 0.6.1 do it too; `ULTRAFAST_CANVAS=0` avoids it. Fixed in 0.6.3.
  * **A very wide blurred shape can lose its right end.** In long films with very wide blurred shapes, some frames can show such a shape or shadow cut off at the right, mostly in 4K exports. 0.6.0 and 0.6.1 do it too; `ULTRAFAST_CANVAS=0` avoids it, but scenes with many groups in one another then export far more slowly. Fixed in 0.6.3.

**Not tested**

  * **Windows on a real computer.** The code compiles for it, and the tests of what is new in the kernel cache pass under Wine.
  * **Intel graphics and separate AMD cards.** On Linux, 0.6.2 was tested on an NVIDIA RTX 5090, on the graphics built into an AMD processor, and with drawing on the processor alone.
  * **Macs other than an M4 with 16 GB.**

**Different from 0.6.1**

  * The Python and npm SDKs stay at 0.1.10.

0.6.1

25 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.6.1>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.6.0...v0.6.1>)

## Commands end cleanly, deep scenes in one go

check and estimate no longer crash at the end on Linux with an NVIDIA GPU, the deepest scenes draw in one go too, and a film with a part tied to a place by its name can be exported and edited.

**Fixes**

  * **`check` and `estimate` no longer crash or hang at the end on Linux with an NVIDIA GPU.** A film with an image sequence could print its report and then crash (signal 11): a thread was still decoding the coming frames while the graphics driver shut down under it. `check` of a film with a WebP sequence did so in 37 of 40 runs of 0.6.0, of one with PNGs in 4 of 40; 0.3.0 did it too. In rare cases `check` printed its report and then never ended. A renderer now waits for the images it is still decoding, and a command that is done ends at once: it skips the steps that shut the driver and the shader compiler down piece by piece, where such crashes happen. It skips them on macOS too. No crash at exit ever came up in the tests there, so this isn't a confirmed fix for one.
  * **A shape a film uses only to cut, blend or fade is no longer drawn on the figure it is tied to.** A `snap` line that sticks something to a hand puts it among the figure's own drawings, under the fingers. In 0.6.0 that also happened to a shape that was only a mask's matte, or that the film blended, blurred or faded by itself: it showed as a black or white patch on the figure, or the mask did nothing, or a whole layer went missing. Such a shape now stays in its own layer. What a hand holds or a head wears is drawn on the figure as before, and `check` again says when a thing in a hand behind the body is drawn over it.
  * **A film with a part tied to a place by its name can be exported and edited.** `"to": "hook.top"` gives a component the name of a place, and a formula inside it reads where that is (`$to.x`): a rope to a hand, a wire between two posts. `check` and `render` took such a film, but `export` stopped with "`$to` is the text "hook.top", not a number", also when the film has no sound, and so did `uf edit` and the MCP edit tool on every edit that adds or removes something. On 0.5.0 and 0.6.0, `--no-audio` gets the export through. A sound whose own numbers go by such a place still stops the export, now with a message that says so.
  * **The deepest scenes draw in one go too.** A scene of groups in groups in groups could come past what the fast drawing of 0.6.0 holds, and was then drawn layer by layer. Three such scenes, one second each at 4K60 with motion blur on an RTX 5090: 56 s is now 2.6 s, 23 s is 4.0 s and 16 s is 3.1 s, with about half the GPU memory. Other nested scenes can be slower: see the known issue below.
  * **A gradient or shader stretched until a frame shows one color keeps that color under motion blur.** While the camera zoomed or moved fast, a sky could come out up to 20 levels (of 255) too dark.
  * **A small picture of a large scene under a wave or a displacement is whole.** Below 720p, a part of it could be missing.
  * **On a virtual Mac, a frame is never the one before.** Reading a finished picture back from the GPU of a virtual Mac, such as GitHub's macOS runners, now and then gives what was there before: 3 of 1.6 million reads, in 0.6.0 and earlier too. There the GPU now copies the picture into a buffer first, and none of 1.4 million reads was wrong. A real Mac never did it in 1.4 million reads, and reads as before.
  * **Films with many`instances` nodes open faster.** Which cameras show a crowd was looked up in the whole film again for each crowd. With 837 crowds, `check --no-gpu` takes 7 s instead of 91, and an export's first frame comes after 3.6 s instead of 46. The pictures are the same.
  * **The docs show a moving`shift` the way it is written:** `{"expr": ["26 * cos(t * 6)", "6 * sin(t * 6)"]}`. They had a plain list of formulas, which `check` refuses.

**Known issue**

  * **Some scenes of groups in groups export slower than with 0.6.0 when the film has motion blur.** Three of them take 2 to 4 times as long on an RTX 5090: one second at 4K60 takes 6.8 s instead of 1.7, 4.8 s instead of 2.2, and 13.8 s instead of 6.3. On an M4, another one takes 10% longer (60 frames at 1080p, 18.5 s instead of 16.8). The pictures are right, and the other films timed take as long as before. Fixed in 0.6.2.

**Different from 0.6.0**

  * The Python and npm SDKs are 0.1.10: the same types, one description corrected.

0.6.0

25 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.6.0>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.5.0...v0.6.0>)

## Whole scenes drawn in one go

Films of many drawn layers with motion blur render many times faster, exports use the whole GPU without being told to, and everything that moves is blurred as it moves.

**New**

  * **Films of many drawn layers render many times faster.** Scenes of paths and text are drawn in one go, all samples of the motion blur at once, where each layer used to be drawn on its own. A 20-second film of 3,000 shapes and words moving under a camera, in 4K at 60 frames a second with motion blur, exports in 3.6 s on an RTX 5090; 0.5.0 took 63 s. Resolution, blur and encoder settings stay what the film asks for. This is for films with motion blur that have 128 paths and texts or more; others are drawn as before.
  * **An export uses the whole GPU without being told to.** H.264 and HEVC at constant quality on an NVIDIA GPU have up to eight workers when `--workers` is left out, as many as there is memory for. The file is the same, byte for byte, however many there were.
  * **GPUs that can't draw whole scenes keep the old way by themselves.** Before the first one, a small scene is drawn both ways in a process of its own. A GPU that draws it wrong or too slowly, or that is part of a processor, draws layer by layer as before, and so does any frame there is no memory for. `ULTRAFAST_CANVAS=0` asks for the old way.

**Better**

  * `check` also reports on people in scenes with a second light, such as an evening laid over the day.
  * Footage, 3D, particles, shaders and blurs of several layers mix with drawn scenes as before: each is a layer of its own, and the scene shows its picture.

**Fixes**

  * Handing something to somebody works however it is written.
  * What moves is blurred as it moves. Layers that moved with one another, slow drifts and pictures moved by a camera could be left sharp.
  * Soft, feathered and textured shapes keep their light up to the frame's edge, and wide soft ones are whole wherever the frame cuts them.
  * What lies left of or above the frame shows on quads that bring it in, and what only a camera brings into the frame has its shadow, glow or blur.
  * Copies of a grain are as fine as the grain itself, and thin feathers as wide as they were asked for.
  * Light added to a layer until it is more than opaque hides no more than all that lies below it.
  * Text that names a font family is set in the same font in every frame. Where a film named a file of that family for other text, it hung on which of the two was drawn first.
  * Several workers that need a new Google font wait for one download. Each fetched its own before, which could end the export.
  * A frame is the same to the last bit whichever frames were drawn before it.

**Different from 0.5.0**

  * The fixes above change the pictures of films that have such things in them.
  * The first export after an update of ultrafast or of the GPU's driver takes about five seconds longer, once: more of the kernels are compiled ahead.
  * `uf live` draws layer by layer, as before.
  * For programs that build on the Rust crates: a document's nodes, and a component's, are `Nodes`, a map that is copied for next to nothing.
  * The Python and npm SDKs are 0.1.9; the types are the same.

0.5.0

25 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.5.0>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.4.3...v0.5.0>)

## Figures that walk, sit and hold things by themselves

Figures walk to places, sit down, pick things up and hold them when told to by name, from the side, the front and behind, and see-through art no longer flickers under motion blur.

**New**

  * **Figures do what they are told by name.** A `rig` takes `do` lines with the moment by which each is done: `{ "do": "walk", "to": "house", "at": 4 }` walks or runs to a place, a thing or somebody and stands there; `sit` (a chair, the floor, its heels, legs out), `kneel`, `squat`, `lie`, `turn`; `pick_up`, `hold`, `bring` (`"to": "mouth"`: it drinks), `touch` and `put_down`. The name of one of its own poses works too. The moments may be cues.
  * **Things know how they are held.** A component says what it is held as (`cup`, `bag`, `staff`, `page`, `tray`, `load`, `pen`, `tool`, `shield`) and where its `grip` and `foot` are, and any figure holds it with no numbers: it is made to fit the hand, a cup stays upright and tips at the mouth, a bag bends the elbow before it drags, a staff stands on the ground. Taking, handing over and leaving a thing no longer make it jump.
  * **Figures seen from the front and from behind.** `view` says that a figure is drawn from the front or from behind: it walks toward the camera or away, sits and holds things, and an arm or a leg that points at the camera looks as short as it should.
  * **More say over arms and legs.** `elbows` picks the side they bend to (`elbow_near`, `elbow_far` one by one), `tilt_near` and `aim_near` turn what a hand holds, `long_*` shortens a bone in perspective, `dangle` swings legs that hang from a seat, and `layer` draws a figure in two parts with a table between them.
  * **`path`: `mix`** blends several shapes of the same outline at once, each by its own amount (a mouth open, a smile, a cheek puffed). `warm_shade` keeps the shade of gold, brass and straw warm under `toon`, and `tones_in` says which light a path's own tones were mixed for.
  * **`hand`** can hold some of several poses at once (`pose_*`), has an age (`young`), writes (`write`), and can be drawn as the end of a drawn arm (`limb`).
  * **`particles`** can show a part of a picture (`box`) and be turned at birth (`rotation`); **`instances`** take a `most`, the largest number of copies a formula may ask for.

**Better**

  * **Walking and sitting look more natural.** A trailing leg bends as it lifts, a runner bounces and points its toes, feet find the ground a chair stands on, feet that hang droop. Hands hang in a deep bow and rest on the lap when seated.
  * **Cloth, sticks and swords stay out of the ground.** Long skirts and cloaks lie on it as a figure sits or kneels, a skirt meets the lap without a fold, a staff slides up through the hand.
  * **A component's setting can name a place** , and its formulas read where that is (`$to.x`, `$to.y`): one drawing spans from a hand to a kite, or from a jug to a cup.
  * **`uf check` says more** about figures: a hand that can't reach, a thing that isn't there, a `do` in the wrong place, the points a place has.

**Fixes**

  * **See-through art no longer flickers under motion blur.** Every other frame could be darker or show a piece of another layer, when a group at full opacity or at rest was read by a later step of the frame.
  * Copies under a zooming camera no longer show ghosts in single frames.
  * Particles that carry a picture are the same size however large the film is rendered, and a soft-edged ground many frames wide is whole when seen small.
  * What a film keys on `instances` happens to all copies at once, also with a `clock` of their own: lamps lit at 6 s burned from 4 s on, one after the other.
  * Cues are heard inside components.
  * A group whose layers are all hidden no longer stops a film with "missing required input".
  * A figure told to do something it can't stands there without it; it used to vanish.

**Different from 0.4.3**

  * Everybody who walks or runs moves a little differently (the trailing leg, the feet, a runner's bounce), and hands hang in deep bows.
  * Without `flip`, who sits faces away from the seat's back; on a bench without `along` they sit right behind where they stood.
  * Cloth that drapes keeps the light of its limb: the dark band at the waist of a seated figure in a skirt is gone.
  * The pieces of a morph go to the ones written in the same order; they were paired by size once two outlines had different numbers of curves.
  * The Python and npm SDKs are 0.1.8, with types for the new settings.

0.4.3

18 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.4.3>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.4.2...v0.4.3>)

## Less GPU memory for crowds of layers

A frame gives each layer's texture back once nothing more reads it, soft edges on wide paths stay under a pan, and grain shown big is smooth.

**Fixes**

  * **A frame gives a layer's texture back once nothing more reads it.** Every vector layer, blur and off-frame composite kept its texture until the frame was done, so a camera close on a crowd of drawn figures, hundreds of large parts, needed more GPU memory than a 32 GB card has: a 4K shot of a low camera moving past a crowd's legs was estimated at 28 GiB a frame. Now a layer's texture goes back to the pool as soon as what reads it has run, and later layers draw into it. That shot exports at 4K with a peak of 13.8 GiB, as fast as before and with the same pictures. Layers that hold still are kept from frame to frame as before.
  * **A soft edge on a wide path stays as a camera pans along it.** A path more than three frames wide with a soft edge (a soft-edged ground, say) was cut back to the frames around where the camera was, and about two frames into a pan the part the camera looked at was no longer drawn: the ground vanished. Smaller sizes (previews) lost it sooner.
  * **Grain shown bigger than it is drawn is smooth, not squares.** A part drawn small and shown larger, or a large `texture_scale`, made each grain speck more than two pixels wide on screen, and the grain showed as a mosaic of squares. From two to four pixels a speck now turns into smooth noise of the same size and strength. Grain at its own size is unchanged.

**Different from 0.4.2**

  * `uf estimate --memory` finds lower peaks for films with many moving layers, and names a layer let go of during the frame "while drawn".
  * Grain whose specks show more than two pixels wide, and soft edges on wide paths under a pan, look as above. Every other picture compared with 0.4.2's is the same.
  * The Python and npm SDKs stay at 0.1.7: nothing in them changed.

0.4.2

17 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.4.2>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.4.1...v0.4.2>)

## Raymarch glass rims as lines

Raymarch glass rims are drawn as lines, not rows of dots, and the export's quality level sets how many rays a raymarch takes.

**Better**

  * **Raymarch glass rims are drawn as lines** (by Anton Breslavsky). Light that leaves thin glass by its rim draws lines much thinner than a pixel, and 2 or 3 rays a pixel caught them at intervals: each line came out as a row of white dots that crawled as the camera moved. A pixel whose rays meet glass anywhere, directly, at its edge or in a reflection, is now drawn again with 16 rays; every other pixel keeps `samples`. On a 1280x720 test frame of three thin lenses, the pixels more than 40 levels off a 256-ray render went from 963 to 163.
  * **The export's quality level sets a raymarch's rays** , as it sets motion blur's samples: `draft` takes what the film asks, `standard` (and every frame looked at: `uf render`, sheets, review) 16 where a pixel meets glass, `high` at least 8 a pixel and 64 on glass, `master` 32 and 256. A film can't set them, and a raymarch inside a component takes them too.

**Different from 0.4.1**

  * Raymarch glass looks different at every quality level but `draft`, and takes longer: on an Apple M-series test frame with five glass elements, `standard` took 0.32 s where 0.4.1 took 0.12 s. Frames without glass take no longer.
  * `high` and `master` exports of films with a raymarch take at least 8 and 32 rays a pixel everywhere, so those frames take longer too.
  * The Python and npm SDKs are 0.1.7: the raymarch `samples` description says the above. Nothing else in them changed.

0.4.1

16 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.4.1>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.4.0...v0.4.1>)

## uf edit saves the document

uf edit saves the edited document, as ultrafast_edit does, instead of only saying what kind of change it was.

**Fixes**

  * **`uf edit` saves the document.** `uf edit film.json edits.json` printed the kind of change and exited 0, but saved nothing unless given `--out`, so the skill's own way to change a film from the command line changed nothing and said nothing. It now saves film.json, as `ultrafast_edit` does, and says where: `Structure -> film.json`. `--out other.json` saves the result there instead and leaves film.json as it was. A batch that fails still saves nothing. The skill says so too, and that 0.4.0 and older need `--out film.json`.

**Different from 0.4.0**

  * `uf edit` without `--out` writes the document it was given, and prints where after the kind of change.

0.4.0

16 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.4.0>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.3.0...v0.4.0>)

## Close-up hands, figures that sit like people, cuts where they're written

hand: close-up hands. uf estimate --memory. Figures sit, walk and hold things more like people. Less GPU memory. Cuts land where they are written.

**New**

  * **`hand`: close-up hands.** A hand drawn as one shape from a posed skeleton, with poses (`open`, `grip`, `point` and more), fingers you can key one by one, reaches that put a fingertip on a point, and points (`grip`, `palm`, each fingertip) that what it holds sticks to. Its `size` and `arm` can be keyed.
  * **`uf estimate --memory`** says how much GPU memory an export will take at its peak, and names the layers a frame holds as it begins. On a 4K test film with motion blur it said 20.0 GiB, and the export peaked at 20.0 GiB.
  * **Figures in films sit, walk and hold things more like people.** A figure steps as fast as it goes, both feet alike, and lands without dropping. A head eases between its look keys. A hand gets to what it takes, brings it where it is left and holds it still. A long skirt lies over the thighs when its figure sits or crouches; a coat's skirts hang as drawn.
  * **Seated figures keep their arms' poses.** Raised, crossed or bent arms stay as posed when a figure sits; only free hands rest on its legs. On a seat higher than its legs reach (a tall stool, a chair for a child) its feet hang, where before it stood in front of the seat.

**Better**

  * **Less GPU memory.** Motion blur holds a few textures a frame however many layers move (a 4K vertical test film went from out of memory on a 32 GB card to 5.5 GB). The shots on either side of a cut are no longer held at once (a 4K film's peak went from 26.3 to 20.0 GiB). A still soft-edged path holds only what it covers, not two whole frames: 40 feathered paths at 4K went from 5.6 to 0.7 GiB.
  * **Faster motion blur.** Blurred frames look each layer and camera up once for all their samples: a 1080p frame with 8 samples takes 22% less time.
  * **Long films** are planned twenty seconds at a time, and a frame does no work for the shots it doesn't show.
  * **`uf inspect` and `ultrafast_inspect` list what is on screen as it is painted**, the bottom first.
  * **A film's shots are found under grain or captions.** `--shot`, `uf look` and the shot list read the one sequence under the output, not only an output that is a sequence.
  * **Toon light keeps colors far from the light's own.** Warm light turned blue cloth's lit edge violet, teal a hard green, and jeans got a purple stripe by day; a lit tone now pulls a hue a quarter turn or more from the light's less, and one opposite it not at all. Shade tones are unchanged.
  * **Raymarch glass looks cut**. Light inside it reflects off each inner face by Fresnel and leaves through several, so a cut solid's facets show many paths, not one flat patch each; a color caught by total internal reflection no longer paints a facet one pure color; glass seen in a reflection is glass, not a dark solid; and it catches the light as a highlight.
  * **`uf check` says more:** motion blur of one sample is none, whatever `max_samples` says; a thing in a hand the body hides is drawn over that body; a figure can't reach what it is told to; keys are written out of time order. It no longer warns that a `toon` over a `hand` lights nothing.
  * Exports say how long recording a frame waited on the GPU.

**Fixes**

  * **Cuts land where they are written.** A sequence moved each cut to the nearest frame, so captions, cameras and keys timed at the cut disagreed with it for a frame. A frame now shows the shot that is on at its time.
  * **A shot is all there on its first frame under motion blur.** Half the samples of the first frame after a cut were read from before it, so a state keyed at the cut showed half there.
  * **Keys play in time order** however they are written; a list built out of order jumped between them.
  * **A soft shape a transform moves into place keeps all of it under motion blur.** A feathered part drawn around (0, 0) and moved by a transform lost three quarters of itself, or all of it, in blurred frames.
  * **A path's feather follows the path's own`scale`**, as its outline does: a path at scale 0.1 with feather 550 has a 55 px soft edge, not a faint smear.
  * **Exports match single-frame renders under motion blur.** A frame of an export could lose shapes the same frame rendered alone had: 9 of a 3,882-frame test film's frames.
  * **Raymarch edges brighter than white are antialiased**. A pixel's samples were averaged before tone mapping, so one sample on a surface brighter than 1 whitened the pixel: the edges of glowing parts and bright reflections stayed stair-stepped however many `samples` there were. Each sample is now tone-mapped first, and the samples spread over the pixel instead of a ring.
  * `hand`: what it holds in its `grip` stays there while its fingers tap and reach; a reach from 0 is in place on the first frame; `uf check` takes its `tones` and the fingers its pose items give.
  * A figure's arm told to bring a point on its elbow no longer panics.
  * A corner pin shows its source rect only, inside its quad, and draws in perspective wherever its horizon falls.
  * A path's fill leaves the path clear where the fill is clear.
  * A 3D object or a sound used as a picture is an error, not a crash.
  * A vector written as one formula is shown the list it takes.
  * On Metal, GPU memory is counted per device, as on Vulkan.

**Different from 0.3.0**

  * A cut not on a frame comes on the first frame after it, not the nearest; a cut-in's clock is no longer shifted to a frame.
  * Under toon light, lit edges of blue, teal and other colors far from the light's hue are drawn closer to their own color.
  * A path with `scale` other than 1 and a `feather` has a soft edge sized by that scale: a soft shadow or glow drawn as a scaled path comes out tighter.
  * Sizes print as KiB, MiB and GiB (the powers of 1024 they always were); JSON output is still in bytes.
  * `raymarch` with more than one sample draws edges a little differently, and its glass differently throughout.
  * A seated figure with a posed arm keeps it, and one on a high seat sits with its feet hanging.

**SDKs**

  * Python and TypeScript go to 0.1.6, with types for `hand` and the new description of a path's `feather`.

0.3.0

4 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.3.0>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.2.3...v0.3.0>)

## Illustrated films, and exports that go on

Illustrated films. Things stuck to things. uf look and uf preview. Exports go on where they stopped. The skill comes with the MCP server. Shorter documents.

**New**

  * **Illustrated films.** Ops for flat, drawn films: toon light, light pools and cast shadows, textured fills and rough outlines, skies, weather, fire and water, crowds, particles, flat 3D, and figures with bones that walk, reach, take, carry and throw things. `uf new illustrated` starts one.
  * **Things stuck to things.** A node can follow another's transform, a limb's reach, a param or a camera. `uf check` says where points that should touch don't, without a GPU.
  * **`uf look`** checks a film and shows it: a frame of every shot, chosen moments, or a movement frame by frame. `--changed` shows only what changed since the last look.
  * **`uf preview`** renders the whole film small and quick. After an edit it renders only the shots that changed.
  * **Exports go on where they stopped.** A stopped or crashed export keeps its frames, and the same command goes on from them, rendering only what is missing or changed (`--fresh` starts over). `--background`, `uf jobs`, `uf wait` and `uf stop` run and follow long commands.
  * **Several jobs can share a GPU.** With `--wait` (or `ULTRAFAST_GPU_LOCK`), they run one at a time.
  * **`--max-bitrate`** holds an export under a peak bitrate.
  * **The skill comes with the MCP server.** `uf mcp` and `uf serve` serve the ultrafast skill, through the `io.modelcontextprotocol/skills` extension and as `skill://` resources. `ULTRAFAST_MCP_SKILL=0` serves the tools alone.
  * **Shorter documents.** An `over` takes its layers as one list, keys can be written `[t, v]` or `[t, v, ease]`, and the `set_inputs` edit sets a node's inputs at once.
  * **`ultrafast_ops` starts with an index** of every op on one line, and `ops: [...]` returns only those ops' params. On the command line: `uf ops --index` and `uf ops text captions`.
  * **`clip_camera`** cuts between cameras in one room and finds the speaker in a two-shot and faces turned to the side. Its face detector is now YuNet.

**Better**

  * Out of GPU memory is an error, not a crash, and a parallel export goes on with fewer workers.
  * Motion blur and vector layers use less GPU work: only the lines that can reach the region being drawn go to the GPU.

**Different from 0.2.3**

  * `check` calls a value its param can't take an error, and a text size below 0. `uf check` exits with 1, `uf serve` answers `400 invalid_document`, and `uf batch` stops at that row.
  * `ultrafast_ops` with `ops` answers in Markdown, not JSON. For JSON, use `uf ops` or `uf schema`.
  * A frame with nothing see-through is an RGB PNG, not RGBA. With `--alpha` it stays RGBA.
  * H.264 exports through NVENC have no B-frames.
  * Motion blur is drawn differently and more exactly, so a re-export may not match a 0.2.3 render.
  * New size limits: a chart takes at most 10,000 values, a 3D scene 2,000,000 triangles, and a round solid 256 rings. A shape larger than a billion px is refused.

**SDKs**

  * Python and TypeScript go to 0.1.5, with types for an over's list of layers, keys as `[t, v, ease]`, and `max_bitrate`.

0.2.3

2 December 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.2.3>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.2.2...v0.2.3>)

## Shared layers stay sharp, less GPU memory

Fixed: edges at the frame's sides. Shared layers stay sharp. Less GPU memory. Fast motion looks different, and more exact. Very large films start slower.

**Fixed**

  * **Edges at the frame's sides.** A long slanted edge that left the frame was bent at the border. This painted a wedge there, about 30 px wide at 1080p, that moved with the camera.
  * **Shared layers stay sharp.** A vector layer used by two to eight cameras was drawn once and stretched, so zooms went soft. Each camera now draws its own copy.

**Better**

  * **Less GPU memory.** This applies to vector layers under a blur, bloom, camera or transition. Two 4K shots on an RTX 5090, one worker: 28.7 GB before and 12.9 GB now; 28.9 GB before and 13.5 GB now.
  * **`uf --version` names the commit:** `ultrafast 0.2.3 (69806b0a7)`.

**Different from 0.2.2**

  * **Fast motion looks different, and more exact.** With motion blur, overlapping shapes that move fast no longer have pale ghost edges. One fast frame was off by up to 67 of 255 levels from an exact render; now it is off by 3. A video rendered again with 0.2.3 won't match its older render in those places.
  * **Very large films start slower.** On a film with about 80,000 nodes at 4K, each command takes about 1 second longer to start (one frame: 2.8 s before, 3.7 s now). Exported frames take the same time as before, 0.120 s each.

**Same as before**

  * The document format, and the Python and TypeScript SDKs (0.1.3).

0.2.2

24 November 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.2.2>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.2.1...v0.2.2>)

## Beats that keep to the music, SVGs as a browser shows them, and batches that catch typos

Downbeats land on the one and the beat list starts at 0.0, SVG text, blend modes and translucency import as a browser shows them, `uf batch` stops on a misspelled param, end card titles wrap, `uf review` sees text that runs off the frame or sits under a card, and every `uf new` template reviews clean.

  * **`uf beats` follows the music.** Downbeats now land on the one. On generated drum tracks they mostly fell on the snare, and 24 of 224 were right; now 210 are. Beats are tracked through the whole song, where before one grid was fitted to its start and drifted. On four-on-the-floor tracks they no longer sit on the off-beats. Against the beat_this tracker on 23 CC-BY songs, the beat F-measure went from 0.38 to 0.69 and the downbeat F-measure from 0.05 to 0.39. Downbeats still assume 4/4, and a song whose off-beats outweigh its beats (strummed, or heavy on hi-hats) can still lock to the off-beat.
  * **A beat at 0.0.** When the music starts on a beat, the list now starts at 0.0. Before, a loop that opens on a kick listed its first beat at 0.5 s. **If your script adds 0.0 to the beats itself, stop:** with two cuts at 0.0, the first shot is empty and every later one comes a beat early. A set, like `sorted({0.0, *beats})`, is unaffected.
  * **`uf batch` stops on a misspelled param.** A column like `chart.valeus` (a real node, with a param it doesn't have) rendered every video with the template's values and said nothing. It now stops before the first frame, as a misspelled node already did: `Error: row 1: `chart.valeus`: `block` has no param `valeus` (did you mean `values`?)`. The same goes for a `set_param` in a row's `edits`, and for `ultrafast_batch` over MCP. `uf batch` also prints the warnings a row brings that the template doesn't have, once each with the first row that has it. For example, text in a number column gives `warning: row 1: node `line2`: param `size`: expected number, got "abc"`.
  * **Hand-thinned chart labels show.** With more than nine x labels, a chart shows every second or third one, and blank labels counted toward that. So `2015,,,,,2020,,,,,2025` (11 labels) lost 2020. Only labels with text count now, so that list shows all three. A full list thins as before.
  * **SVG text, blend modes and translucency as a browser shows them.** `<text>` in a font that isn't installed (Inter, Manrope, even `sans-serif`) imported as nothing, with no warning. It's now set from the faces the `text` op uses: installed ones, ultrafast's own, and Google Fonts, fetched the first time. A font none of them has is replaced, with a warning that names the face used. `mix-blend-mode` was ignored; it now becomes a `blend` with the same mode. Opacity and translucent fills inside an SVG now composite in sRGB, as browsers do: a red circle at 50 % over white is (255, 128, 128), not linear light's (255, 188, 188). Over your film, the `over` that places the SVG decides; give it `"space": "srgb"` to match a browser there too.
  * **End card titles wrap, and`uf review` sees a headline that doesn't fit.** The `end_card` block set its title and tagline on one line, so a 25-character title ran 330 px off each side of a vertical frame. They now wrap at the block's `width`, as the other blocks' text does. `review` had passed that title: text wider than the frame on both sides counted as texture (a marquee, a huge cropped word). Now only type that moves across the frame or is set huge counts as texture, and a still headline that runs off both edges is reported.
  * **`uf inspect` and `uf review` skip text that a card covers.** A word under an opaque card that cuts in over it stayed on `inspect`'s list of what is on screen. `review` kept measuring it too, and warned that it was hard to read (down to 1.5:1). Text now counts as on screen only where no opaque layer covers all of it. A card that is translucent, faded, blended or only partly covering still lets the text show. `inspect` and `pick` also leave out text that a crop removes.
  * **Starter templates start clean.** In `vertical`, the tops of the letters showed through the line masks for the first 0.4 s, and in `square` the word sat cut off at the bottom of the frame for 0.6 s before it rose. Both now enter from out of sight. `uf review` now passes all six templates: `product` sets its line and price in the name's ink (they read at 2.9:1 and 2.0:1 on the grey sweep), `square`'s blue is a shade deeper, and `promo`'s placeholder subtitle and quote are short enough to read while they're on screen. In `promo`, the stat and the end card now arrive with the push and the iris instead of after them, so neither transition opens onto an empty background. The usage line of `uf new` now lists `product`.
  * **Better suggestions in`uf check`.** Two swapped letters count as one edit, so `valeus` suggests `values` rather than `value`, and a misspelled component param gets a suggestion too. `check` no longer wrongly warns about the end card's `title_font`, which is now in the schema. Nor does it warn about a param an instance sets that its component uses as `$name` without declaring it.

The Python and TypeScript SDKs go to 0.1.3: their document types gain the end card's `title_font`.

0.2.1

24 November 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.2.1>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.2.0...v0.2.1>)

## Fixes found converting Lottie files

Layers that grow from nothing render, Lottie files match lottie-web more often, small videos export on NVIDIA, and `uf check` warns about text that never shows in full and keys written twice.

  * **Layers that grow from nothing render.** A `transform` whose scale is exactly 0 at some moment, the usual way to pop something in, stopped `check`, `render` and `export` with "transform is not invertible (zero scale)". At that moment the layer now shows nothing, and it grows as keyed. A `corner_pin` whose corners meet on a point or a line is treated the same way.
  * **Closer to lottie-web.** A Lottie stroke with a width of 0 was filled in the stroke's colour, and lottie-web draws nothing; ultrafast now draws nothing too. On lottie-android's 217 test files, compared with lottie-web 5.13.0 at five frames each, files whose worst frame differs by less than 1 % of pixels went from 118 to 132, and by less than 5 % from 172 to 182. The four files that wouldn't load now render, and no frame got worse.
  * **`uf check` no longer crashes after a failed render.** When the render failed while kernels were still compiling, `uf check` printed its report, then sometimes aborted or segfaulted on exit instead of exiting with 1.
  * **Small videos on NVIDIA.** NVENC refuses frames below a minimum size (145×49 for H.264 on an RTX 5090), and a 72×72 MP4 failed. Exports below the minimum now use a software encoder. When ffmpeg has no libx264 (Fedora's ffmpeg-free), H.264 is encoded with OpenH264.
  * **Clearer errors and warnings.** When a frame fails to render during an export, the error is the render's, not "ffmpeg failed". `uf check` now warns about a text whose `reveal` keys stop before its last glyph, as happens when a CSV row's text is longer than the template's, and about a key written twice in a document. `render`, `export` and `batch` print the reveal warning too, and `batch` says which row has it.
  * **`uf batch --docs DIR`** writes each row's document so its files resolve from `DIR`.

The SDKs stay at 0.1.2: nothing in their API changed.

0.2.0

23 November 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.2.0>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.1.1...v0.2.0>)

## Smaller files, sooner

On NVIDIA, exports come out a fifth to a half the size at the same picture, and in about a fifth less time end to end. First runs are quicker, every file says its colours, and the review follows the camera.

[Video: ultrafast 0.2.0: smaller files, sooner](https://ultrafast.mov/media/changelog/ultrafast-0.2.0.mp4)

The benchmark's captioned-footage scene as 300 prints, one per frame, each as thick as its bytes (1 cm = 1 MB). One ultrafast document, rendered by 0.2.0.

### File size at the same picture

  1. Title card: 2.72 MB in 0.1.1, 1.08 MB in 0.2.0.
  2. Chart: 0.73 MB in 0.1.1, 0.35 MB in 0.2.0.
  3. Captioned footage: 9.33 MB in 0.1.1, 2.93 MB in 0.2.0.
  4. Effects reel: 9.04 MB in 0.1.1, 1.59 MB in 0.2.0.

### Export time, end to end

  1. Title card: 0.88 s in 0.1.1, 0.68 s in 0.2.0.
  2. Chart: 0.88 s in 0.1.1, 0.70 s in 0.2.0.
  3. Captioned footage: 1.00 s in 0.1.1, 0.82 s in 0.2.0.
  4. Effects reel: 0.98 s in 0.1.1, 0.76 s in 0.2.0.

The four 10-second scenes of the [benchmark](<https://github.com/ultrafastmov/benchmarks>) (300 frames each), exported by 0.1.1 and 0.2.0 on the same RTX 5090 workstation with the same harness, at the standard quality. Times are end to end, from the command to the finished MP4, the median of warm runs.

  * **Files a fifth to a half the size, at the same picture.** On NVIDIA, `--crf` now means libx264's scale (libx265's for HEVC), so `--crf 18` makes the picture libx264 makes at CRF 18. 0.1.1 gave NVENC the number as it was, and its files came out 2 to 4.4 times the size of libx264's. Standard quality also encodes with B-frames and a key frame every 250 frames.
  * **Faster, end to end.** Each frame is encoded in strips across the GPU's encoder engines, the GPU starts with one queue instead of eight, and the encoder's driver starts while the GPU does. The benchmark's scenes export in 0.68 to 0.82 s, against 0.88 to 1.00 s for 0.1.1 on the same machine and harness; one still frame takes 0.20 s, from 0.35 s.
  * **Quicker first runs.** Commands that render and exit compile only the kernels their frames use: a first export after an install or an upgrade takes 1.8 to 2.2 s (2.5 to 2.7 s in 0.1.1).
  * **Colours tagged.** Every YUV export says it is BT.709, limited range, so players don't guess (FFmpeg-based ones guessed BT.601).
  * **`uf review` follows the camera.** Type under a `corner_pin` (a screen or a page in perspective) is measured where the pin puts it, at its size on screen; a label faded out far up a deep stack of layers is no longer reviewed as if it showed. On the SQL notebook example the false "never visible" findings went from 30 to 0.
  * **Fixes.** Two renderers starting at once in one process no longer crash on NVIDIA (the render service's workers could). On macOS, 29.97 fps exports put every frame at its exact time (they were rounded to 1/30 s steps).
  * **Packaging.** The release builds the Claude Desktop extensions and publishes to the MCP Registry from the tag. A `Dockerfile` at the root of the repository runs the MCP server over stdio, so MCP directories such as Glama can build it from the repository, and `plugin.json` and `mcp.json` at the root describe the plugin in the Agent Plugins format GitHub Copilot CLI reads.

The SDKs stay at 0.1.2: nothing in their API changed.

0.1.1

21 November 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.1.1>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/compare/v0.1.0...v0.1.1>)

## Every deliverable from one document

One document exports to every format a delivery asks for, at any size and frame rate, with one quality setting from draft to master.

  * **Formats and codecs.** H.264, HEVC and AV1 MP4s; ProRes from proxy to 4444 XQ; transparent ProRes 4444 and VP9 WebM (`--alpha`); GIFs; PNG and EXR sequences; and sound alone (WAV, MP3, M4A, FLAC, Opus). The format follows the file name.
  * **Quality levels.** `--quality draft|standard|high|master`: encoder quality, samples and motion blur in one setting. Draft is a fast preview; master is for delivery.
  * **Any size, sharp.** `--size 720p|1080p|4k|WxH` or `--scale`, for `export`, `render` and `frames`. The document is drawn at the new size, not upscaled, so a sharp 4K comes from the same 1080p document.
  * **Any frame rate.** `--fps`.
  * **Estimates as the export will render.** `uf estimate` counts the output size, frame rate and quality level.
  * **The same settings everywhere.** The MCP export tool, the `uf serve` HTTP API and the Python and TypeScript SDKs (0.1.2) take them. The SDKs now default to a local `uf serve`.
  * **Fixes.** Transparent EXR is premultiplied with every ffmpeg; sound-only and GIF outputs are named once; `uf ops | head` exits quietly.
  * **Releases.** crates.io, PyPI, npm, ghcr.io and the Homebrew tap all publish from the tag with trusted publishing.
  * **Claude Desktop and the MCP Registry.** Added to the release on 22 November: a `.mcpb` extension for Claude Desktop on each platform, and the listing `io.github.ultrafastmov/ultrafast` on the official MCP Registry.

```
uf export film.json film.mp4
uf export film.json overlay.mov --codec prores --alpha --size 4k
uf export film.json preview.gif --quality draft --size 480p --fps 15
``` 

0.1.0

21 November 2026

  * [GitHub release](<https://github.com/ultrafastmov/ultrafast/releases/tag/v0.1.0>)
  * [Every commit](<https://github.com/ultrafastmov/ultrafast/commits/v0.1.0>)

## The first release

The engine, its JSON document and the tools an agent uses to write, check, review and export video, on macOS and Linux.

  * **The engine.** Every frame is drawn on the GPU, with Metal on macOS and Vulkan on Linux and Windows (WSL2), and no browser in the loop. A video is one JSON document: a format, a graph of nodes, animated params and timing windows.
  * **70 ops.** Type with variable fonts, glyph animators and text on paths; vector paths, SVG and Lottie; images and video; Slang shaders; 3D with image-based light, shadows, depth of field and glass; particles, fluid and feedback simulations; masks, warps, 19 blend modes and looks such as grain, bloom and film looks. Sound is mixed into exports.
  * **The loop.** `uf new` starts from a template, `uf check` finds mistakes without rendering, `uf sheet` draws a contact sheet, `uf review` renders the film and lists text that is unreadable, clipped or on screen too briefly, and flashing, and `uf export` writes the file through the GPU's hardware encoder.
  * **Live.** `uf live` plays a document while an agent edits it over a socket; a parameter edit shows on the next frame.
  * **For agents.** `uf mcp` serves 20 MCP tools. A skill, a Claude Code plugin and a Gemini CLI extension teach the document and the loop.
  * **On your own GPU.** `uf serve` renders over HTTP with one API key, and the Python and TypeScript SDKs (`ultrafastmov` on PyPI and npm) talk to it.
  * **Installs.** Prebuilt archives for macOS on Apple silicon and Linux x86_64, `cargo install ultrafast`, the Homebrew tap and a Docker image on ghcr.io.

## Get the latest.

The install command fetches the newest release, and running it again upgrades. Or `brew upgrade ultrafast`.

`curl -fsSL https://ultrafast.mov/install.sh | sh` [Read the quickstart](<https://ultrafast.mov/docs/>)

Want it hosted? [Join the ultrafast Cloud waitlist](<https://ultrafast.mov/cloud/>).
