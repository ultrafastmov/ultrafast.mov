# Op reference · all 106 ops · ultrafast docs

> Every ultrafast op with its ports, params, types and defaults: text, paths, video, captions, blocks, 3D, particles, fluid, shaders, transitions and looks.

URL: https://ultrafast.mov/docs/ops/

Docs

# 106 ops

Every op with its ports, params, types and defaults. `uf ops` prints the same as JSON.

## Start

  * [Quickstart](<https://ultrafast.mov/docs/>)
  * [The document](<https://ultrafast.mov/docs/documents/>)
  * [Templates](<https://ultrafast.mov/templates/>)

## Guides

  * [Render video from JSON](<https://ultrafast.mov/guides/render-video-from-json/>)
  * [Personalized videos from a CSV](<https://ultrafast.mov/guides/personalized-videos-from-csv/>)
  * [Videos from n8n](<https://ultrafast.mov/guides/n8n-video-automation/>)
  * [Make a video with Claude Code](<https://ultrafast.mov/guides/claude-code/>)
  * [Make a video with Codex](<https://ultrafast.mov/guides/codex/>)
  * [Make a video with Antigravity CLI](<https://ultrafast.mov/guides/antigravity/>)
  * [Lottie to MP4, WebM or ProRes](<https://ultrafast.mov/guides/lottie-to-mp4/>)
  * [Animated captions from Whisper or SRT](<https://ultrafast.mov/guides/animated-captions/>)
  * [Motion graphics with code](<https://ultrafast.mov/guides/motion-graphics-with-code/>)
  * [Animated chart videos from a CSV](<https://ultrafast.mov/guides/animated-chart-video/>)
  * [Animate an SVG logo](<https://ultrafast.mov/guides/animate-svg-logo/>)
  * [A film of a GitHub repo](<https://ultrafast.mov/guides/github-repo-video/>)

## Learn

  * [Video rendering without a browser](<https://ultrafast.mov/learn/gpu-video-rendering/>)

## Reference

  * [Ops](<https://ultrafast.mov/docs/ops/>)
  * [CLI](<https://ultrafast.mov/docs/cli/>)
  * [MCP server](<https://ultrafast.mov/docs/mcp/>)
  * [HTTP API](<https://ultrafast.mov/docs/api/>)

## For agents

  * [llms.txt](<https://ultrafast.mov/llms.txt>)
  * [This page as Markdown](<https://ultrafast.mov/docs/ops/index.md>)

**Groups**

  1. Sources (14)
  2. Compositing (8)
  3. Color (8)
  4. Geometry and warps (8)
  5. 3D (5)
  6. Simulation and particles (4)
  7. Footage, sound and captions (4)
  8. Blocks (1)
  9. Shaders (1)
  10. Scenes, shots and cameras (6)
  11. Things stuck to things (2)
  12. Figures and light (6)
  13. Sky, weather, fire and water (22)
  14. Looks (17)

Params marked animatable take a constant, `{"keys": [...]}`, `{"expr": "..."}` or a driver (see [params and animation](<https://ultrafast.mov/docs/documents/#params>)). Ports are the node's `inputs`.

## Sources

### solid

flat color

color| color| fill color · default `#000000`  
---|---|---  
  
### gradient

linear, radial or conic gradient

kind| enum(linear | radial | conic)| gradient shape · default `linear`  
---|---|---  
a| color| start color (with b: a two-stop gradient)  
b| color| end color  
stops| text | number[]| "0:#ff0000, 1:#0000ff" or [pos,r,g,b,a,...], up to 8  
space| enum(linear | srgb)| interpolation space; srgb matches CSS/Figma · default `linear`  
start| vec2| linear: start point px · default `[0,0]`  
end| vec2| linear: end point px · default `[0,h]`  
center| vec2| radial/conic center px · default `frame center`  
radius| number| radial radius px · default `max(w,h)/2`  
angle| number| conic start angle, degrees · default `0`  
steps| number| 2+: that many flat bands instead of a smooth blend · default `0`  
  
### shape

analytic rectangle / rounded rect / ellipse (SDF, antialiased)

kind| enum(rect | ellipse | circle)| shape · default `rect`  
---|---|---  
color| color| fill (or stroke) color · default `#ffffff`  
center| vec2| center px · default `frame center`  
size| vec2| width and height px · default `[w/4,w/4]`  
radius| number| corner radius px · default `0`  
rotation| number| degrees · default `0`  
scale| number | vec2| scale about the center (size, corners and stroke) · default `1`  
opacity| number| 0..1, fades the shape · default `1`  
stroke| number| outline width px; 0 fills · default `0`  
softness| number| edge softness in output pixels · default `1`  
tones| text| under `toon`: its own base, shade and lit colors instead of the mood's, "#a5543d #62304a #ffaa6e"  
tones_in| enum(day | morning | golden | dusk | fire | cave | night | flat)| the mood its `tones` were mixed for: under another each of them changes as a color does; left out, they stay the same in every mood  
warm_shade| bool| under `toon`: its shade turns no further than a warm brown (gold, brass, straw, bread), where a yellow's turns to brick red on its way to the mood's violet · default `false`  
toon| bool| false: no light falls on it · default `true`  
limb| text| under `toon`: paths with one name are shaded as one outline, so joints show no seams  
lit_width| number| under `toon`: width of its lit edge px · default `the light's`  
shade_width| number| under `toon`: width of its shaded edge px · default `the light's`  
  
### checker

checkerboard

a| color| first cell · default `#333333`  
---|---|---  
b| color| second cell · default `#666666`  
size| number| cell px · default `32`  
  
### noise

fractal simplex noise between two colors

a| color| low color · default `#000000`  
---|---|---  
b| color| high color · default `#ffffff`  
scale| vec2 | number| px per noise cell · default `[200,200]`  
offset| vec2| pan px · default `[0,0]`  
evolution| number| third noise dimension; animate it · default `0`  
octaves| number| 1..8 · default `4`  
  
### image

still image or image sequence

src| text| file path relative to the document; {frame} / {frame:05} for sequences  
---|---|---  
fit| enum(contain | cover | fill | none)| placement in the frame, or in `rect` (cover there by default); only fill stretches · default `contain`  
rect| vec4| [x,y,w,h] px box the picture goes in, by `fit`; it keeps its aspect ratio  
opacity| number| 0..1 · default `1`  
space| enum(linear | srgb)| interpolation space when scaled; srgb filters the encoded values as browsers do · default `linear`  
fps| number| sequence frame rate · default `document fps`  
first_frame| number| sequence frame number at local time 0 · default `0`  
  
### video

video clip, hardware decoded

src| text| file path  
---|---|---  
fit| enum(contain | cover | fill | none)| placement in the frame, or in `rect` (cover there by default); only fill stretches · default `contain`  
rect| vec4| [x,y,w,h] px box the footage goes in, by `fit`; it keeps its aspect ratio  
opacity| number| 0..1 · default `1`  
space| enum(linear | srgb)| interpolation space when scaled; srgb filters the encoded values as browsers do · default `linear`  
start| number| source seconds at local time 0 · default `0`  
speed| number| playback rate · default `1`  
loop| bool| wrap at the clip's end (else hold the last frame) · default `false`  
time| number| explicit source time (animate for time remapping)  
  
### path (fill)

vector path (SVG data or preset), GPU exact-coverage raster; `fill` paints it with any node, in the path's own space

to| text| SVG path data to morph toward; several separated by | to morph through each in turn. Written with the same commands as `d`, each piece becomes the one at its place in there; else pieces are paired so that they move least, or by size  
---|---|---  
morph| number| 0 = this path, 1 = `to` (with several targets, 2 = the second, ...); animate it · default `0`  
mix| text| other states of this outline (a mouth open, a smile, a cheek puffed), | between them: `d` with its points moved, the same commands in the same order; `mix_by` adds any of them together  
mix_by| number[]| how much of each shape of `mix`: 0 none, 1 all of it; animate it, or a formula for each · default `0`  
d| text| SVG path data  
kind| enum(star | polygon | circle | line | polyline | polygon_points)| preset instead of d  
center| vec2| preset center · default `frame center`  
radius| number| preset radius · default `h/4`  
sides| number| star points / polygon sides · default `5 / 6`  
inner_radius| number| star inner radius · default `0.45 r`  
points| number[]| flat [x0,y0,x1,y1,...] for line/polyline/polygon_points  
color| color| paint · default `#ffffff`  
opacity| number| 0..1, fades the whole node (animate for fades) · default `1`  
fill_rule| enum(nonzero | evenodd)| fill rule · default `nonzero`  
trim_start| number| 0..1 of length · default `0`  
trim_end| number| 0..1 of length (animate for draw-on) · default `1`  
stroke_color| color| with `stroke`: fill with `color` and outline in this  
rough| vec2 | number| an uneven, hand-cut edge: [how far px, how long each unevenness is px] · default `0`  
boil| number| times a second a rough edge is drawn anew · default `0`  
feather| number| softens the edge px, sized with the path like its outline · default `0`  
texture| enum(none | paper | grain | brush | hatch | stipple | mottle | weave | fur | halftone)| marks that shade the paint and move, turn and zoom with the shape · default `none`  
texture_amount| number| 0..1, how strong · default `0.35`  
texture_scale| number| size of the marks · default `1`  
texture_angle| number| degrees: which way strokes, threads and hairs run · default `0`  
texture_color| color| color of the marks (else darker and lighter paint)  
stroke| number| stroke width px; 0 fills · default `0`  
join| enum(miter | round | bevel)| stroke joins · default `miter`  
cap| enum(butt | round | square)| stroke caps · default `butt`  
dash| number[]| dash pattern [on, off, ...] px  
dash_offset| number| dash phase px · default `0`  
position| vec2| where the anchor lands, px · default `[0,0]`  
anchor| vec2| pivot in the node's own space, px · default `[0,0]`  
scale| vec2 | number| scale around the anchor · default `[1,1]`  
rotation| number| degrees, clockwise · default `0`  
tones| text| under `toon`: its own base, shade and lit colors instead of the mood's, "#a5543d #62304a #ffaa6e"  
tones_in| enum(day | morning | golden | dusk | fire | cave | night | flat)| the mood its `tones` were mixed for: under another each of them changes as a color does; left out, they stay the same in every mood  
warm_shade| bool| under `toon`: its shade turns no further than a warm brown (gold, brass, straw, bread), where a yellow's turns to brick red on its way to the mood's violet · default `false`  
toon| bool| false: no light falls on it · default `true`  
limb| text| under `toon`: paths with one name are shaded as one outline, so joints show no seams  
lit_width| number| under `toon`: width of its lit edge px · default `the light's`  
shade_width| number| under `toon`: width of its shaded edge px · default `the light's`  
  
### text

shaped text, GPU exact-coverage raster

text| text| content; \n breaks lines; *word* is emphasis (em_ params), [words]{color=#ffd23f highlight=#ff4d6d} styles a span  
---|---|---  
font| text| family name or font file path · default `Helvetica Neue`  
weight| number| 100..900 · default `400`  
style| enum(normal | italic)| style · default `normal`  
size| number| px · default `64`  
color| color| paint · default `#ffffff`  
opacity| number| 0..1, fades the whole node (animate for fades) · default `1`  
align| enum(left | center | right)| horizontal anchor of each line · default `left`  
valign| enum(top | middle | baseline | bottom)| vertical anchor of the block · default `top`  
width| number| wrap width px  
line_height| number| multiple of size · default `1.2`  
tracking| number| extra px between glyphs · default `0`  
features| text| OpenType features, e.g. "liga=0,ss01"  
variations| text| variable-font axes, e.g. "wdth=80, opsz=144" (weight drives wght; opsz follows size unless set)  
axis_<tag>| number| one variable-font axis, animatable: axis_wdth, axis_SOFT · default `axis default`  
stagger| number| seconds between glyphs for the glyph_* animators · default `0`  
stagger_order| enum(forward | reverse | center | random)| which glyphs go first · default `forward`  
glyph_offset| vec2| per-glyph offset px, keyed in glyph time (t - stagger * order) · default `[0,0]`  
glyph_scale| vec2| per-glyph scale about the glyph's center, glyph time · default `[1,1]`  
glyph_rotation| number| per-glyph rotation degrees, glyph time · default `0`  
glyph_opacity| number| per-glyph opacity, glyph time · default `1`  
reveal| number| glyphs visible (fractional fades) · default `all`  
reveal_softness| number| glyphs the reveal fade spans · default `1`  
reveal_offset| vec2| offset of not-yet-revealed glyphs px · default `[0,0]`  
fill_rule| enum(nonzero | evenodd)| fill rule · default `nonzero`  
skim| bool| glanced at, not read (code, data labels): ultrafast review skips its reading-time check · default `false`  
markup| bool| parse inline styling in text: *emphasis* and [words]{color=#ffd23f weight=800 font="ultrafast:serif" style=italic size=80 highlight=#ff4d6d underline=4 underline_color=#fff rise=10 draw=1} · default `true`  
em_color| color| color of *emphasis* · default `text color`  
em_font| text| face of *emphasis* (e.g. ultrafast:serif for a serif accent) · default `font`  
em_weight| number| weight of *emphasis* · default `weight`  
em_style| enum(normal | italic)| style of *emphasis* (italic is synthesized for faces without one) · default `italic when no em_ param is set`  
em_size| number| size px of *emphasis* · default `size`  
em_highlight| color| marker box behind *emphasis* · default `none`  
em_underline| number| underline thickness px under *emphasis* · default `0`  
em_underline_color| color| underline color · default `em_color`  
em_rise| number| baseline shift px of *emphasis* (up) · default `0`  
em_draw| number| share of the emphasis highlights and underlines drawn, 0..1, one stroke across lines in reading order (animate it) · default `1`  
on_path| text| SVG path data the text follows (closed paths wrap: circular badges); align picks start, middle or end  
path_offset| number| px along the path; animate it to run text along · default `0`  
number| number| show this value instead of text (animate it: counters)  
decimals| number| digits after the point for number · default `0`  
thousands| text| group separator for number ("" for none) · default `,`  
prefix| text| before number, e.g. $  
suffix| text| after number, e.g. % or k  
scramble| number| decoding text: animate 0 (all random) to 1 (the text)  
scramble_chars| text| characters the undecoded ones cycle through · default `A-Z, 0-9, symbols`  
stroke| number| stroke width px; 0 fills · default `0`  
join| enum(miter | round | bevel)| stroke joins · default `miter`  
cap| enum(butt | round | square)| stroke caps · default `butt`  
dash| number[]| dash pattern [on, off, ...] px  
dash_offset| number| dash phase px · default `0`  
position| vec2| where the anchor lands, px · default `[0,0]`  
anchor| vec2| pivot in the node's own space, px · default `[0,0]`  
scale| vec2 | number| scale around the anchor · default `[1,1]`  
rotation| number| degrees, clockwise · default `0`  
  
### svg

an SVG file (logo, icon, illustration) as vector paths: fills, strokes, gradients, blend modes, and text as outlines in the fonts the text op finds; `ultrafast import-svg` gives the same as editable nodes. It composites in sRGB, like a browser: put it on the film with an `over` in `srgb` space to match one there too

src| text| .svg file (relative to the document)  
---|---|---  
size| vec2 | number| fit inside [w, h] px, keeping its aspect · default `the SVG's own size`  
position| vec2| where the anchor lands, px · default `[0,0]`  
anchor| vec2| pivot in the artwork's px (after size) · default `[0,0]`  
scale| vec2 | number| scale around the anchor (stays vector-sharp) · default `[1,1]`  
rotation| number| degrees, clockwise · default `0`  
opacity| number| 0..1 · default `1`  
  
### lottie

a Lottie (Bodymovin) animation as editable ultrafast nodes: shape layers become paths with Lottie's keyframes, transforms stay vector; loops by default

src| text| Lottie .json file  
---|---|---  
size| vec2 | number| fit it into this box px · default `the animation's size`  
loop| bool| repeat over its duration · default `true`  
position| vec2| where its top-left (or anchor) lands px · default `[0,0]`  
anchor| vec2| pivot px in its fitted space · default `[0,0]`  
scale| vec2 | number| scale · default `[1,1]`  
rotation| number| degrees · default `0`  
opacity| number| 0..1 · default `1`  
  
### code

source code in a panel: syntax-highlighted, optionally typed on with a caret, line numbers, highlighted lines, window chrome

code| text| the source (\n between lines; tabs become 4 spaces)  
---|---|---  
language| enum(rust | python | js | ts | json | bash | go | swift | c | cpp | slang | sql | css | html | text)| how to color it · default `text`  
theme| enum(ultrafast | paper | mono)| colors (paper is light) · default `ultrafast`  
title| text| file name in the title bar  
window| bool| title bar with three dots · default `true`  
background| bool| the panel and its shadow · default `true`  
line_numbers| bool| gutter numbers · default `true`  
highlight| text| lines to mark, e.g. "3" or "2,5-7"  
highlight_at| number| when the marked lines light up · default `0`  
type_speed| number| characters per second typed on (0: all shown) · default `0`  
at| number| when typing starts · default `0`  
caret| bool| a blinking caret while and after typing · default `true`  
font| text| a monospaced face · default `ultrafast:mono`  
size| number| px · default `30 at 1080p`  
line_height| number| multiple of size · default `1.55`  
padding| number| px inside the panel · default `1.4 x size`  
radius| number| panel corner radius px · default `0.55 x size`  
width| number| panel width px · default `fits the longest line`  
position| vec2| top-left of the panel · default `centered`  
opacity| number| 0..1 · default `1`  
  
### marble

flowing marble/ink generator (half resolution by default)

filaments| number| default `0.8`  
---|---|---  
resolution| number| default `0.5`  
veins| number| default `1.0`  
  
### starfield

drifting starfield generator

speed| number| default `0.3`  
---|---|---  
travel| number| default `0.0`  
  
## Compositing

### over (fg, bg)

fg over bg (Porter-Duff); or `inputs` as a list of layers, bottom first, each over the ones before it

opacity| number| fg opacity · default `1`  
---|---|---  
space| enum(linear | srgb)| blend space · default `linear`  
  
### blend (fg, bg)

blend modes (W3C)

mode| enum(normal | multiply | screen | overlay | darken | lighten | color_dodge | color_burn | hard_light | soft_light | difference | exclusion | hue | saturation | color | luminosity | add | subtract | divide)| mode · default `normal`  
---|---|---  
opacity| number| fg opacity · default `1`  
space| enum(linear | srgb)| blend space · default `linear`  
  
### composite (fg, bg)

Porter-Duff operators, and multiply: each channel and the alpha of fg times bg's (shows only where both are)

operator| enum(in | out | atop | xor | plus | over | multiply)| operator · default `over`  
---|---|---  
  
### mask (source, matte)

track matte

mode| enum(alpha | alpha_inverted | luma | luma_inverted)| matte channel · default `alpha`  
---|---|---  
  
### mix (a, b)

crossfade

t| number| 0 = a, 1 = b · default `0.5`  
---|---|---  
  
### opacity (source)

multiply alpha

opacity| number| 0..1 · default `1`  
---|---|---  
  
### stack (in0, in1, in2, in3, in4, in5, in6, in7, in8, in9, in10, in11, in12, in13, in14, in15)

lays its inputs (in0, in1, ...: text, path, shape, svg or stack) out in a column or row by their measured bounds

direction| enum(column | row)| stack downward or rightward · default `column`  
---|---|---  
at| number| seconds at which children are measured (when their entrances have landed) · default `0`  
gap| number| px between children · default `24`  
align| enum(start | center | end)| children across the stack · default `start`  
position| vec2| where the block's anchor goes · default `[0,0]`  
anchor| enum(top_left | top | top_right | left | center | right | bottom_left | bottom | bottom_right)| which point of the block sits at position · default `top_left`  
  
### transition (a, b)

from shot `a` to shot `b` over `duration` s starting `at`: only a renders before, only b after

kind| enum(crossfade | dip | wipe | push | slide | iris | zoom | dissolve | glitch | blur)| how: dip goes through `color`; wipe/push/slide move along `direction`; iris opens from `center`; dissolve burns through noise · default `crossfade`  
---|---|---  
at| number| start, seconds · default `0`  
duration| number| seconds · default `0.8`  
direction| number| degrees: 0 moves rightward, 90 downward · default `0`  
softness| number| edge softness (blur: strength) · default `per kind`  
color| color| dip color; wipe and dissolve edge glow color (dissolve: ember #ff9a4a) · default `#000000`  
glow| number| edge glow strength · default `0 (dissolve 2)`  
center| vec2| iris and zoom center px · default `frame center`  
grain| number| dissolve noise size px · default `160`  
ease| text | number[]| progress easing: a name (in_out_cubic) or [x1, y1, x2, y2] · default `per kind`  
  
## Color

### adjust (source)

exposure, contrast, saturation, hue, brightness, gamma; keeps light past white, and glows

exposure| number| stops (linear light) · default `0`  
---|---|---  
contrast| number| around mid grey · default `1`  
saturation| number| 0 = grey · default `1`  
hue| number| degrees · default `0`  
brightness| number| offset · default `0`  
gamma| number| gamma · default `1`  
  
### levels (source)

input/output levels with gamma; keeps light past white, and glows

in_black| number| default `0`  
---|---|---  
in_white| number| default `1`  
gamma| number| default `1`  
out_black| number| default `0`  
out_white| number| default `1`  
  
### color_matrix (source)

4x5 matrix on straight linear RGBA

matrix| number[]| 20 numbers, row-major · default `identity`  
---|---|---  
  
### lut (source)

3D LUT color grade (.cube)

src| text| .cube file (3D LUT)  
---|---|---  
amount| number| 0..1 mix with the ungraded image · default `1`  
space| enum(srgb | linear)| what the LUT expects as input (most grading LUTs: srgb) · default `srgb`  
  
### invert (source)

invert colors

amount| number| 0..1 · default `1`  
---|---|---  
  
### tint (source)

map luminance between two colors

dark| color| shadows · default `#000000`  
---|---|---  
light| color| highlights · default `#ffffff`  
  
### threshold (source)

luminance threshold

level| number| default `0.5`  
---|---|---  
softness| number| default `0.01`  
  
### grade (source)

color grade looks 0..4 (look, amount)

amount| number| default `1.0`  
---|---|---  
look| number| default `0.0`  
  
## Geometry and warps

### crop (source)

keep a rectangle

rect| vec4| [x,y,w,h] px · default `frame`  
---|---|---  
softness| number| edge px · default `1`  
  
### transform (source)

2D transform (absorbed into paths/text for sharpness)

position| vec2| where the anchor lands · default `frame center`  
---|---|---  
anchor| vec2| pivot · default `frame center`  
scale| vec2 | number| scale · default `[1,1]`  
rotation| number| degrees · default `0`  
skew| number| degrees · default `0`  
  
### corner_pin (source)

perspective: map the frame (or source_rect) to four corners; only that shows, inside them

corners| number[]| [tl, tr, br, bl] as 8 numbers · default `frame corners`  
---|---|---  
source_rect| vec4| [x,y,w,h] of the source mapped · default `frame`  
  
### wave (source)

sine displacement

amplitude| number| px · default `10`  
---|---|---  
wavelength| number| px · default `100`  
phase| number| degrees · default `0`  
direction| number| degrees · default `0`  
  
### twirl (source)

swirl around a center

center| vec2| default `frame center`  
---|---|---  
radius| number| default `min(w,h)/2`  
angle| number| degrees · default `90`  
  
### tile (source)

repeat a region

origin| vec2| default `[0,0]`  
---|---|---  
size| vec2| default `frame`  
  
### displace (source, map)

displace source by a map's red/green

amount| vec2| px · default `[20,20]`  
---|---|---  
  
### blur (source)

gaussian blur

radius| number| sigma px · default `8`  
---|---|---  
  
## 3D

### mesh (texture)

3D mesh (scene object for render3d); with items, thousands of blocks in one (buildings, roofs, columns)

primitive| enum(cube | plane | sphere | cylinder | cone | torus | text | path)| unit-sized primitive, or extruded text / SVG path; with items, what each is unless it says · default `cube`  
---|---|---  
text| text| primitive text: content  
font| text| primitive text: family or file · default `Helvetica Neue`  
weight| number| primitive text: weight · default `400`  
style| enum(normal | italic)| primitive text: style · default `normal`  
size| number| primitive text: size in world units · default `1`  
align| enum(left | center | right)| primitive text: alignment · default `center`  
tracking| number| primitive text: extra spacing (px at 100 px/unit) · default `0`  
line_height| number| primitive text: multiple of size · default `1.2`  
d| text| primitive path: SVG path data  
units| number| primitive path: path px per world unit · default `100`  
depth| number| extrusion depth, world units · default `0.25`  
bevel| number| text/path: 45-degree chamfer on both rims, world units · default `0`  
src| text| .gltf/.glb file instead of a primitive  
segments| number| tessellation · default `32`  
position| vec3| default `[0,0,0]`  
rotation| vec3| degrees, X then Y then Z · default `[0,0,0]`  
scale| vec3 | number| default `[1,1,1]`  
color| color| base color · default `#cccccc`  
metallic| number| 0..1 · default `0`  
roughness| number| 0..1 · default `0.5`  
emissive| color| emitted light · default `#000000`  
transmission| number| glass: 0..1 of the scene behind seen through it (refracted) · default `0`  
ior| number| glass: index of refraction (water 1.33, glass 1.5, diamond 2.4) · default `1.45`  
thickness| number| glass: how far refracted rays travel inside, world units (more bends more) · default `0.5`  
dispersion| number| glass: color splitting (try 1..2) · default `0`  
opacity| number| 0..1 · default `1`  
  
### light

3D light (scene object)

kind| enum(directional | point)| default `directional`  
---|---|---  
direction| vec3| toward the light (directional) · default `[0.4,0.8,0.6]`  
position| vec3| point light position · default `[0,2,2]`  
color| color| default `#ffffff`  
intensity| number| default `3`  
  
### camera

3D camera (scene object)

position| vec3| default `[0,0,5]`  
---|---|---  
orbit| vec3| [azimuth, elevation, distance] around target (overrides position)  
target| vec3| default `[0,0,0]`  
projection| enum(perspective | orthographic)| orthographic: no perspective, what is far is as large as what is near · default `perspective (orthographic with `view`)`  
view| enum(isometric | dimetric | top | front | side)| look from a usual side; `orbit` still turns it  
height| number| orthographic: world units the frame's height shows (animate it to zoom) · default `10`  
up| vec3| default `[0,1,0]`  
fov| number| vertical, degrees · default `45`  
near| number| default `0.1`  
far| number| default `1000`  
  
### render3d (*)

renders connected meshes/lights/camera (any port names; camera on `camera`)

shading| enum(standard | toon)| toon: three flat tones by the first light, the moods of `toon`, flat shadows · default `standard`  
---|---|---  
mood| enum(day | morning | golden | dusk | fire | cave | night | flat)| toon: how a color splits into base, lit and shade · default `day`  
mood_b| enum(day | morning | golden | dusk | fire | cave | night | flat)| toon: the mood `mood_mix` blends toward · default `day`  
mood_mix| number| toon: 0 = mood, 1 = mood_b; animate it to relight · default `0`  
lit_above| number| toon: faces turned to the light this much are lit (cosine of the angle) · default `0.5`  
shade_below| number| toon: and turned less than this are in shade · default `0.1`  
shadow_color| color| toon: color of shadows, its alpha their strength · default `#33264280`  
ambient| number| hemisphere light intensity · default `0.35`  
sky| color| ambient from above · default `#e6f2ff`  
ground| color| ambient from below · default `#5a4d47`  
background| color| clear color · default `transparent`  
shadows| bool| the first directional light casts a shadow map · default `true`  
shadow_strength| number| 0 = no darkening, 1 = full · default `0.85`  
shadow_bias| number| depth bias in shadow-map texels (raise if surfaces self-shadow) · default `1`  
environment_intensity| number| scale of the image on the `environment` port (equirectangular; lights and reflects) · default `1`  
environment_rotation| number| turns the environment around +y, degrees · default `0`  
fog| vec2| [start, end] distance from the camera where surfaces fade into fog_color  
fog_color| color| fog color · default `background`  
aperture| number| depth of field: blur radius px far from focus (0 = off) · default `0`  
focus| number| depth of field: in-focus distance, world units · default `camera to target`  
  
### raymarch (in0, in1, in2, in3)

3D as a signed-distance scene marched per pixel: write float2 map(float3 p) -> (distance, material id); soft shadows, occlusion, a reflection bounce, environment and antialiasing come with it

scene| text| Slang: float2 map(float3 p) (+ optional void material(float id, float3 p, float3 n, inout float3 albedo, inout float metallic, inout float roughness)); helpers sdSphere, sdBox, sdCylinder, sdTorus, sdCapsule, sdBand, sdPlane, smin, opU, rotX/Y/Z, fbm3, knob(i), layerDistance + extrude (any ultrafast layer as a 3D solid), presetMaterial (ids 0 matte, 1 brass, 2 polished brass, 3 steel, 4 gold, 5 copper, 6 black lacquer, 7 ceramic, 8 rubber, 9 clear glass, 10 chrome; metallic < 0 makes glass); input(i, px) reads in0..in3  
---|---|---  
orbit| vec3| camera [azimuth, elevation, distance] around target, degrees and world units · default `[30,20,8]`  
target| vec3| what the camera looks at · default `[0,0,0]`  
fov| number| vertical, degrees · default `35`  
light| vec3| point light position (casts soft shadows) · default `[-4,5,4]`  
light_color| color| light color · default `#fff2e0`  
light_intensity| number| inverse-square intensity · default `40`  
environment| enum(studio | room | night | sky | lightbox | horizon)| what reflections and ambient light see (lightbox: bars of light, made for glass and chrome) · default `studio`  
background| text| environment, transparent (to composite over 2D), or a color · default `environment`  
background_level| number| brightness of an environment background · default `0.35`  
exposure| number| before tone mapping · default `1`  
samples| number| rays per pixel (1..8), jittered; a pixel that meets glass takes 16, and the export's quality level sets both (draft: as asked, high: 8 and 64, master: 32 and 256) · default `2`  
bounce| bool| trace one reflection bounce for glossy surfaces · default `true`  
ior| number| glass index of refraction (materials with metallic < 0, preset 9) · default `1.5`  
dispersion| number| glass color splitting (0 none, 2 strong) · default `1`  
max_distance| number| rays stop here · default `80`  
k0| number| k0..k4: free knobs read as knob(0..4) in the scene (animatable)  
resolution| number| render scale · default `1`  
  
## Simulation and particles

### swarm

particles that assemble into text (or a path) and scatter: progress 0..1

text| text| what the particles form (or `d`)  
---|---|---  
d| text| SVG path data to form instead of text (offset by position)  
font| text| font family or file · default `Helvetica Neue`  
weight| number| font weight · default `400`  
style| enum(normal | italic)| font style · default `normal`  
tracking| number| extra px between glyphs · default `0`  
variations| text| variable-font axes, as on text  
axis_<tag>| number| one variable-font axis, as on text · default `axis default`  
size| number| text size px · default `64`  
position| vec2| text position (as `text`) · default `[0,0]`  
align| enum(left | center | right)| text alignment · default `left`  
valign| enum(top | middle | baseline | bottom)| vertical alignment · default `top`  
count| number| particles · default `4000`  
progress| number| 0 scattered, 1 formed; animate it · default `1`  
stagger| number| spread of arrival times (fraction of progress) · default `0.5`  
scatter| number| how far particles start from home, px · default `700`  
origin| vec2| start every particle from this point instead  
turbulence| number| drift amplitude while away from home, px · default `40`  
particle_size| vec2| size scattered and formed, px · default `[2,3]`  
color| color| color when formed · default `#ffffff`  
color_scatter| color| color when scattered · default `color`  
shimmer| number| 0..1 twinkle · default `0`  
stretch| number| streak along travel while moving · default `0`  
seed| number| random seed · default `1`  
blend| enum(over | add)| how particles combine · default `over`  
  
### particles (sprite)

deterministic particle system (closed form: scrub anywhere), drawn as sprites

seed| number| random seed · default `1`  
---|---|---  
rate| number| particles emitted per second; key it for bursts · default `60`  
max| number| cap on particles alive · default `5000`  
life| vec2| lifetime range, s · default `[1.5,2.5]`  
position| vec2| emitter center px; as it moves, what it threw stays behind · default `[960,540]`  
emitter_size| vec2| emitter rectangle px · default `[0,0]`  
emitter| text| SVG path data to emit along instead (moved by `position`: set that to [0,0] to use it as drawn)  
emitter_fill| bool| emit inside `emitter`, not along it · default `false`  
direction| number| degrees (-90 = up) · default `-90`  
spread| number| cone angle, degrees · default `30`  
speed| vec2| initial speed range, px/s · default `[200,400]`  
gravity| vec2| px/s^2 · default `[0,300]`  
drag| number| linear drag, 1/s · default `0`  
size| vec2| size at birth and death, px (of a sprite with a `box`: its longer side) · default `[8,2]`  
size_jitter| number| 0..1 random size reduction · default `0.3`  
rotation| vec2 | number| how one is turned at birth, degrees: [least, most], or one for all · default `[0,360]`  
spin| vec2| rotation speed range, deg/s · default `[0,0]`  
color_start| color| color at birth · default `#ffffff`  
color_end| color| color at death · default `color_start`  
fade_in| number| fraction of life fading in · default `0.1`  
fade_out| number| fraction of life fading out · default `0.3`  
shape| enum(circle | square | spark | sprite)| sprite uses the `sprite` input · default `circle`  
box| text | vec4| the part of the sprite's layer a particle shows, in its shape: "picture" (all that is drawn) or [x,y,w,h] px. Without it a particle is a square of the layer with room around it, so smaller than its `size`  
stretch| number| spark stretch along velocity · default `0`  
blend| enum(over | add)| how particles combine · default `over`  
emit_start| number| emission start, s (negative pre-warms) · default `0`  
emit_end| number| emission end, s · default `forever`  
ground| number| y where particles land, px  
landing| enum(stop | bounce | vanish | splash)| what they do at `ground`; splash throws up droplets · default `stop`  
bounce| number| 0..1, speed kept by a bounce · default `0.45`  
  
### fluid (dye, stir)

ink/smoke simulation: `dye` pours color in, `stir` pushes it around; stepped once per frame (exact on export, seekable)

start| number| local time the simulation starts (blank before) · default `0`  
---|---|---  
emit| number| how fast `dye` replaces the fluid where it is, per s · default `6`  
dissipation| number| dye fade per s · default `0.15`  
velocity_dissipation| number| motion fade per s · default `0.4`  
vorticity| number| keeps eddies curling (0 = silky, 10+ = churning) · default `4`  
turbulence| number| curl-noise stirring, px/s^2 (try 400..3000) · default `0`  
turbulence_scale| number| size of the noise eddies, px · default `260`  
wind| vec2| drift of everything, px/s · default `[0,0]`  
buoyancy| number| dye rises (smoke), px/s^2 per unit alpha · default `0`  
stir| number| push away from the edges of the `stir` image · default `2500`  
swirl| number| spin around the edges of the `stir` image · default `0`  
resolution| number| velocity grid, fraction of the frame · default `0.25`  
dye_resolution| number| dye grid, fraction of the frame · default `0.5`  
pressure_iterations| number| incompressibility solver iterations · default `24`  
substeps| number| steps per frame (1..8) · default `1`  
seed| number| turbulence pattern · default `1`  
  
### feedback (in0, in1, in2, in3)

agent Slang stepped once per frame on its own previous result: float4 update(float2 pos, float px) with prev(pos), input(i,pos), dt(), step_index()

code| text| Slang source defining update()  
---|---|---  
start| number| local time the simulation starts (blank before) · default `0`  
resolution| number| state grid, fraction of the frame · default `1`  
substeps| number| updates per frame (1..64) · default `1`  
u| number[]| up to 16 values, param(i)  
u0| number| u0..u15 individually (animatable)  
  
## Footage, sound and captions

### clip_camera

video framed on its speaker: faces are tracked from the footage (or given), then a follow camera with dead zone and eased pans, cuts on shots and speaker changes, scope zoom, protect mode (blurred cover behind the contained frame)

src| text| source video  
---|---|---  
faces| text| face tracks, inline as JSON text or a file: {sourceWidth, sourceHeight, fps, frames: [{frame, faces: [{id, x, y, w, h, talk, focus}]}], shots: [{startFrame, endFrame, protect, cinematicScope}]}; omit it and the clip's faces, who is talking and its cuts are tracked from the footage (`ultrafast faces` writes the same) · default `tracked from src`  
start| number| source seconds where the clip begins · default `0`  
duration| number| clip seconds · default `document duration`  
tuning| text| camera tuning overrides as JSON  
opacity| number| 0..1 · default `1`  
  
### captions

animated captions from word timings (karaoke, pop, reveal): pages laid out to fit, every word its own text node

src| text| transcript: Whisper/word JSON, .srt or .vtt  
---|---|---  
words| text| inline instead: lines of `start end word`, SRT text or JSON  
style| enum(karaoke | pop | reveal | plain)| karaoke lights the spoken word; pop pops each word on; reveal fades them on · default `karaoke`  
font| text| family or file · default `Helvetica Neue`  
size| number| px · default `6.5% of the short side`  
weight| number| 100..900 · default `800`  
color| color| words not yet spoken · default `#ffffff`  
highlight| color| the word being spoken · default `#ffd23f`  
spoken| color| words already spoken · default `color`  
highlight_background| color| a rounded pill behind the spoken word  
background| color| a rounded box behind each page  
uppercase| bool| set in capitals · default `false`  
tracking| number| extra px between glyphs · default `0`  
width| number| line width px · default `82% of the width`  
max_lines| number| lines per page · default `2`  
line_height| number| multiple of size · default `1.18`  
position| vec2| center of the caption block (moved into `safe` if it would cross it) · default `[w/2, 0.72 h]`  
align| enum(left | center | right)| line alignment · default `center`  
safe| enum(auto | social | margin | none)| area pages stay inside: auto is clear of the social apps' buttons and captions on a vertical frame (what `review --safe social` checks) and a 4% margin otherwise; none places them exactly at position · default `auto`  
linger| number| seconds a page stays after its last word · default `0.6`  
opacity| number| 0..1 · default `1`  
  
### audio

sound mixed into exports

src| text| any media file with audio  
---|---|---  
start| number| source seconds playing at local time `from` · default `0`  
gain| number| linear, animatable · default `1`  
from| number| local seconds the sound starts at (silent before) · default `0`  
duration| number| seconds it plays from `from` (0: until the source ends) · default `0`  
rate| number| playback speed with the pitch kept (time stretched) · default `1`  
at| number| the same as `from`; seconds, or a word cue · default `0`  
gain_db| number| dB louder or softer, animatable · default `0`  
fade_in| number| seconds it rises over · default `0`  
fade_out| number| seconds it falls over, to where it ends · default `0`  
bus| text| the group of the document's `mix` it belongs to  
  
### chroma_key (source)

keys out a green (or any) screen: key color r, g, b (sRGB 0..1), tolerance, softness, spill

b| number| default `0.25`  
---|---|---  
g| number| default `0.69`  
r| number| default `0.0`  
softness| number| default `0.08`  
spill| number| default `0.8`  
tolerance| number| default `0.12`  
  
## Blocks

### block

a ready-made animated block in one house style: title, lower_third, quote, stat, chapter, end_card, and charts: bar_chart, line_chart, donut (place it in time with a timing offset)

kind| enum(title | lower_third | quote | stat | chapter | end_card | bar_chart | line_chart | donut)| which block · default `title`  
---|---|---  
title| text| title / chapter / end_card / charts (above the chart)  
kicker| text| title, charts: small line above  
subtitle| text| title: line below  
number| text| chapter: its number, e.g. 01  
name| text| lower_third  
role| text| lower_third  
quote| text| quote  
author| text| quote  
value| number| stat: counts up to it · default `0`  
prefix| text| stat, bar and line values  
suffix| text| stat, bar and line values  
decimals| number| stat, bar and line values · default `0`  
label| text| stat  
tagline| text| end_card  
cta| text| end_card: a pill button  
logo| text| end_card: SVG file  
values| number[]| charts: the data, e.g. [24, 31, 58, 265]  
labels| text| charts: one per value, comma separated (or | when labels hold commas)  
highlight| number| charts: index of the value set in the accent and called out (-1: none) · default `bar, donut: the largest; line: the last`  
height| number| charts: plot height px · default `34% of the height`  
max| number| bar, line: the value at the top of the plot · default `largest value`  
min| number| line: the value at the baseline · default `0 or the smallest`  
color| color| bar: other bars; line: the line · default `muted (line: accent)`  
area| bool| line: fill under the line · default `true`  
draw_time| number| line: seconds the line takes to draw · default `1.6`  
colors| text| donut: segment colors, comma separated · default `accent, then a palette`  
radius| number| donut: outer radius px · default `fits the plot`  
thickness| number| donut: ring thickness px · default `30% of radius`  
number_font| text| stat, donut: the big number's face · default `ultrafast:wide`  
title_font| text| end_card: the title's face · default `ultrafast:wide`  
duration| number| seconds before it exits (end_card stays) · default `3.5 (lower_third 4, quote 5, chapter 2.5, charts 5)`  
ink| color| type color · default `#f6f3ee`  
muted| color| secondary type · default `ink at 72%`  
accent| color| rules, bars, quote mark, pill · default `#ff5c7a`  
display_font| text| headline face · default `ultrafast:display`  
text_font| text| body face · default `ultrafast:sans`  
mono_font| text| labels · default `ultrafast:mono`  
align| enum(left | center)| alignment (end_card is centered) · default `left`  
position| vec2| title/quote/stat: top of the block; lower_third: bottom-left; end_card: center · default `per kind`  
width| number| wrap width px · default `80% of the width`  
scale| number| size multiplier (sizes follow the frame) · default `1`  
opacity| number| 0..1 · default `1`  
  
## Shaders

### shader (in0, in1, in2, in3)

agent-written Slang: float4 shade(float2 pos, float px)

resolution| number| render at this fraction of the frame size and upscale (soft, costly looks; write shaders with pos/size()) · default `1`  
---|---|---  
code| text| Slang source defining shade(); `static const` tables of 64+ numbers are read from the params (editing their values compiles nothing)  
u| number[]| up to 16 values, param(i)  
u0| number| u0..u15 individually (animatable)  
motion_blur| bool| true: the format's motion blur samples its clock and animated u values (a shader that moves things); otherwise it holds at the frame's time · default `false`  
  
## Scenes, shots and cameras

### scene2d

a world of flat layers at different depths, listed back to front, for `camera2d` to look at

### camera2d (scene)

a camera over a `scene2d`: layers slide and zoom by their depth, paths stay sharp, shaders follow; a cut-in is one more camera on the same scene

look| vec2| the world point at the frame's center px · default `frame center`  
---|---|---  
zoom| number| keys of it move by ratio, so a push feels even · default `1`  
roll| number| degrees · default `0`  
drift| number| slow wander px, keeps a still shot alive · default `0`  
shake| number| handheld or impact shake px; animate it down to 0 · default `0`  
seed| number| another drift and shake · default `1`  
haze| color| air: layers farther than the subject fade toward it  
haze_amount| number| 0..1, how far the farthest fades · default `0.35`  
focus| number| the depth that is sharp · default `1`  
aperture| number| blur px per unit of depth away from `focus` · default `0`  
  
### sequence

shots one after another, each on a clock that starts at 0: moving a shot moves all of it, sounds too; cuts land on whole frames

### group (source)

part of a picture on its own clock: its `timing` (window, offset, speed, loop) reaches everything under it

### pin3d (source, scene)

a 2D layer pinned to a point of a 3D `scene`: a label that follows a building, a drawn figure that stands in a street

at| vec3| the point it is pinned to · default `[0,0,0]`  
---|---|---  
anchor| vec2| the layer's point that lies there (a figure's feet) px · default `[0,0]`  
offset| vec2| px it is moved by in the frame · default `[0,0]`  
units| number| px of the layer that are one world unit, so it is as large as what is around it; 0 keeps its size · default `0`  
behind| bool| what of the scene stands in front of it hides it (a person behind a house); a label isn't hidden · default `true when it has `units``  
  
### instances (source, behind)

many copies of a layer: crowds, herds, grass, stars, streets. One still path is merged into one drawing; anything else is stamped from a few moments of it. Copies lower down are drawn in front; `behind` hides them where it is

scatter| vec4| [x,y,w,h] px: `count` copies spread over it  
---|---|---  
inside| text| SVG path data: `count` copies inside it  
grid| vec2| [columns, rows], `spacing` apart from `position`  
along| text| SVG path data: copies `spacing` apart along it, moving at `speed`  
points| number[]| [x0,y0,x1,y1,...] places of your own  
count| number| copies · default `40 (along: as many as fit)`  
most| number| no more copies than this, where a formula or a setting says how many · default `20000`  
spacing| vec2 | number| grid, along: px between copies · default `100`  
position| vec2| grid: the first copy px · default `[0,0]`  
speed| number| along: px/s; round again at its end · default `0`  
face| bool| along: copies face the way they go · default `true`  
turn| bool| along: copies turn with the line · default `false`  
anchor| vec2| the source's point that lands on each place (its feet) px · default `[0,0]`  
jitter| vec2 | number| px each is moved at random · default `0`  
scale| vec2 | number| size, or [least, most] · default `1`  
depth| number[]| [y far, scale there, y near, scale there]: copies farther up are smaller  
rotation| vec2 | number| degrees, or [least, most] · default `0`  
flip| number| 0..1, share that face the other way · default `0`  
clock| vec2 | number| [least, most] s each copy is ahead, so they don't move as one (inside a component, what it is given is read on the component's clock) · default `0`  
moments| number| how many different starts there are (fewer when they don't fit) · default `8`  
colors| text| "#eadcc0 #b44a3e": each copy is multiplied by one of them  
opacity| number| 0..1 · default `1`  
sort| bool| draw by height, the lowest in front · default `true`  
box| vec4| [x,y,w,h] px: the part of the source to copy · default `all of it`  
seed| number| another arrangement · default `1`  
  
## Things stuck to things

### snap

things that stay where they touch, a line each: a point of one stuck to a point of another (a cup in a hand, a foot on a rung, a shadow under its owner, a camera's look on a hoof) through any camera, depth and blur; a hand that takes or leaves a thing gets there by itself, and doesn't swing while it holds; nothing reads it

### touch

points that should meet, a line each: moves nothing, `check` says where and when one misses and by how many px; nothing reads it

## Figures and light

### rig

a person or animal with bones, drawn once at rest around its feet at (0, 0), facing right: poses, joints, steps that don't slide, hands that reach, things it does (walks to a place, sits, picks up, throws, climbs), cloth, breath, blinks, speech. Items are its bones, back to front, its poses, and what it does

position| vec2| where it stands px, or a point's name (`yard.gate`); before it walks anywhere · default `[0,0]`  
---|---|---  
scale| number| size · default `1`  
flip| bool| it faces left (one that walks to a place faces the way it goes; with no `flip` one that sits on a seat with a back faces away from that) · default `false`  
rotation| number| degrees all of it is turned about where it stands, clockwise · default `0`  
view| enum(side | front | behind)| how it is drawn: from the side, facing right; from the front; or from behind (its feet around (0, 0), a leg and an arm to each side). From the front it walks toward us, down the picture, and gets bigger; from behind it walks away (`{do: walk, to: [900, 1000], at: 4}`; or `gait: walk` and `position` and `scale` keyed). It sits, kneels, squats, leans, takes, holds and brings things as one from the side does; it doesn't lie down or turn round. A seat is drawn after one seen from behind, what it takes from the ground after one seen from the front · default `side`  
gait| enum(none | idle | walk | run | trot | gallop)| how its legs step as it travels (`{do: walk, to: house}` needs neither): as fast as `travel` goes and its legs are long, as people and animals do (its steps, arm swing, rise and fall, lean); idle: feet stay where they stand; none: legs are joints like any others · default `none`  
travel| number| px it has gone the way it faces; animate it and it steps as fast as it goes, feet staying where they land (a walk: about 0.75 of its height a second; ease where it sets off and stops; stopped anywhere it finishes its step; under way at 0, it is shown walking) · default `0`  
in_place| bool| it steps, and `travel` does not move it · default `false`  
stride| number| px a stride (two steps) takes it, before `scale`; leave it out: it steps as people do at that speed · default `as fast as it goes`  
lift| number| px feet lift · default `by its steps`  
tall| number| metres it stands (four legs: at the shoulder), for how quickly it steps: a child about 1.2 · default `1.7 (four legs: 1.2)`  
planted| number| 0..1, how much feet keep to the ground (0: legs as posed) · default `1`  
pose_*| number| pose_<name>: 0..1, how much of a pose; several add up · default `0`  
turn_*| number| turn_<bone>: degrees on top of its poses · default `0`  
long_*| number| long_<bone>: how long it looks, of its length: less for one that points toward us or away (an arm held out to us: .5); a pose may say it too · default `1`  
move_*| vec2| move_<bone>: px, with all it holds · default `[0,0]`  
reach_*| vec2| reach_<bone>: the point of the scene the arm or leg that starts with it reaches, px  
reach_mix_*| number| reach_mix_<bone>: 0..1, how much it reaches · default `1`  
reach_at_*| vec2| reach_at_<bone>: the point of the limb that gets there, px as drawn at rest; on its last bone, or the one named · default `where the limb ends`  
lean| number| 0..1, how much its body leans, and its knees bend, when a hand reaches further than its arm · default `1`  
stretch| number| how much longer than drawn an arm may get for what is a little out of reach, before the body leans; people: 1.15 · default `1`  
rise| number| 0..1, how much a shoulder goes up with an arm that is up, and out after a hand; people: 1 · default `0`  
elbows| enum(back | free)| back: they bend one way, as drawn; free: to the side that suits where the hand is (they hang below an arm held out ahead or behind), and come round toward us from one to the other · default `back`  
elbow_near| number| the side of the near arm its elbow is on: 1 as it is drawn, 0 toward us, -1 the other; animate it · default `by `elbows``  
elbow_far| number| the same of the far arm · default `by `elbows``  
tilt_near| number| degrees clockwise that its near hand leans what it keeps upright (a broom, a cup, a tray) · default `0`  
tilt_far| number| the same of its far hand · default `0`  
aim_near| vec2| the way its near hand points the working end of a tool it has, whatever its arm does (a ladle into a pot, a trowel into the ground, a torch at a wall): degrees (0 ahead, 90 down, -90 up), and how much, 0..1 · default `[0,0]`  
aim_far| vec2| the same of its far hand · default `[0,0]`  
layer| number| what of it is drawn: 0 all, 1 all but its near arm and what that has, 2 that arm alone. For an arm over a table or a counter that hides the rest: the same figure again with `layer` 2, drawn after the table · default `0`  
grip_*| number| grip_<bone>: 1 shows its `with`, 0 its own art; by itself while something is stuck to it · default `by itself`  
look| vec2| the point of the scene its head and eyes turn to, px  
look_amount| number| 0..1 · default `1`  
breathe| number| how much it breathes; 1 is calm · default `0`  
blink| number| 1: it blinks now and then · default `0`  
talk| number| 0..1, how much its mouth chatters · default `0`  
dangle| number| 0..1: its legs swing where they hang from a seat that is high for it (nowhere else) · default `0`  
mouth| number| 0..1, how open its mouth is; drive it with {"audio": ...} to follow a voice · default `0`  
seed| number| other blinks and chatter · default `1`  
  
### hand (sleeve)

a close-up hand drawn as one shape from a posed 3D skeleton (wrist, palm, three bones a finger, a thumb), turned and seen as the camera sees it: one outline under a `toon`, fingers always joined to the palm, lines where fingers touch, nails that face the camera. Items move it between poses, press its fingers and put a fingertip on a point. The names `point` takes are its points to stick things to (`hand.grip`), each facing its way for `turn`. For hands bigger than about 60 px; people's own hands at a distance stay as they are

side| enum(right | left)| which hand · default `right`  
---|---|---  
size| number| px a millimetre: a hand is about 180 mm long, so 2 draws it about 360 px long · default `2`  
position| vec2| where its `point` is px (with `touch` items and none: where they put it) · default `[0,0]`  
point| enum(wrist | palm | grip | pen | thumb | index | middle | ring | little)| the point of the hand `position` puts: its wrist, the middle of its palm, inside a closed hand, where it holds a pen (between the tips of its thumb and index), or a fingertip · default `wrist`  
yaw| number| degrees it turns on the screen, clockwise. All 0: the fingers point right and the back of the hand faces the camera (a right hand's thumb up, a left hand's down) · default `0`  
pitch| number| degrees the fingers tip away from the camera, into the picture · default `0`  
roll| number| degrees it turns about the forearm: 90 the thumb side to the camera, 180 the palm · default `0`  
pose| enum(rest | type | point | press | flat | grip | fist | pinch | write | hold | open)| its pose until an item says another; a closed pose's thumb rests on its finger · default `rest`  
pose_*| number| pose_<name>: 0..1, how much of another pose it has over that (`pose_fist`); several share the hand · default `0`  
index| number | number[]| the index on top of the pose: one number bends it further (1: a key pressed to its bottom), four numbers are its angles: three bends toward the palm (degrees) and how far it spreads (-1..1). Also `middle`, `ring`, `little`; `thumb` takes five: radial, palmar, toward, and its two bends  
middle| number | number[]| as `index`  
ring| number | number[]| as `index`  
little| number | number[]| as `index`  
thumb| number | number[]| as `index`, five angles  
wrist| vec2| [degrees it bends back, degrees it bends to the side] · default `the pose's`  
arm| number| mm of forearm drawn back from the wrist · default `230`  
young| number| 0 a grown person's hand .. 1 a small child's: its fingers shorter and fuller (give it a child's `size` too) · default `0`  
arrive| number| s it takes to come from `position` to its first `touch` · default `0.35`  
skin| color| its skin · default `#d09a78`  
nail| color| its nails · default `#f1c9b8`  
line| color| the lines where fingers touch · default `#6e3a30`  
dim| number| 0..1: darker, as a figure's far hand is (0.2) · default `0`  
limb| text| on a drawn arm: the `limb` of the forearm's path, so the toon lights arm and hand as one, with no edge at the wrist  
tones| text| under `toon`: the skin's own base, shade and lit colors instead of the mood's, as a path's `tones`: "#c98a6a #8c4f33 #e6ad8a"  
tones_in| enum(day | morning | golden | dusk | fire | cave | night | flat)| the mood its `tones` were mixed for: under another each of them changes as a color does; left out, they stay the same in every mood  
lit_width| number| px of its lit edge under a `toon` · default `2.5`  
shade_width| number| px of its shaded edge under a `toon` · default `5`  
sleeve| color| a sleeve in this color from just short of the wrist on past the elbow and out of the frame (none: a bare arm). Or draw your own and give it as the `sleeve` input: drawn in mm with the wrist at (0, 0) and the forearm toward -x (it is about 56 mm across at the wrist), long enough to leave the frame, it rides the forearm  
cuff| color| a band at the sleeve's end in this color  
layer| enum(all | behind | in_front)| for a hand round a thing it holds: two `hand` nodes alike but for this, the thing between them; `in_front` draws only the pieces `in_front` names · default `all`  
in_front| text| the pieces in front of a held thing: arm, carpal, meta_<finger>, hypo, thumb_0, web, thumb_1, thumb_2, <finger>_0.._2, or a finger's name for all of it · default `thumb_1 thumb_2`  
  
### toon (source)

flat light on every path and shape under it: a base, a lit edge toward the light and a shaded edge away from it, right as shapes turn; the nearest one to a shape lights it

kind| enum(direction | point)| light from far away, or from a point · default `direction`  
---|---|---  
angle| number| direction: where the light comes from, degrees (-90 above, 0 right) · default `-120`  
light| vec2| point: where the light is, px · default `frame center`  
reach| number| point: the lit edges fade out by this far from it, px; 0 = never · default `0`  
flicker| number| 0..1, how much the lit edges waver · default `0`  
mood| enum(day | morning | golden | dusk | fire | cave | night | flat)| how a color splits into base, lit and shade · default `day`  
mood_b| enum(day | morning | golden | dusk | fire | cave | night | flat)| the mood `mood_mix` blends toward · default `day`  
mood_mix| number| 0 = mood, 1 = mood_b; animate it to relight · default `0`  
lit_width| number| width of lit edges px, in each shape's own space · default `6.5`  
shade_width| number| width of shaded edges px · default `12`  
lit| number| 0..1, strength of the lit edges · default `1`  
shade| number| 0..1, strength of the shaded edges · default `1`  
  
### relight (source)

everything under it fades toward a color, as a scene does at night; its darks and lights stay apart

color| color| the color it fades toward · default `#1c2456`  
---|---|---  
amount| number| 0 = as it was, 1 = all that color; animate it · default `0.5`  
  
### light_pool

light on the ground in flat bands, brightest in the middle

center| vec2| its middle px · default `frame center`  
---|---|---  
radius| number| its outer edge px · default `400`  
steps| number| bands, 1..16 · default `5`  
squash| number| height over width: 1 a circle, less lies flatter on the ground · default `0.31`  
color| color| the light's color; its alpha is the middle's strength · default `#ff9a4a`  
flicker| number| 0..1, how much its size wavers · default `0`  
  
### cast_shadow (source)

the flat shadow its source casts on the ground (the shadow alone: lay it under the source)

foot| vec2| where the source stands px: the shadow starts there · default `[w/2, 0.8h]`  
---|---|---  
light| vec2| the light on screen px: the shadow falls away from it · default `[w/4, 0.6h]`  
length| number| shadow length over the source's height · default `0.5`  
color| color| shadow color, its alpha the strength · default `#1b0d2080`  
  
## Sky, weather, fire and water

### sky

a sky in smooth bands of color, by palette or your own colors, with a sun in flat steps; animate `mix` to turn day to night

palette| enum(day | morning | dawn | predawn | sunset | dusk | night | deep_night | winter_night | winter_day | city_night | overcast | storm)| its colors · default `day`  
---|---|---  
palette_b| enum(day | morning | dawn | predawn | sunset | dusk | night | deep_night | winter_night | winter_day | city_night | overcast | storm)| the palette `mix` blends toward · default `palette`  
mix| number| 0 = palette, 1 = palette_b · default `0`  
colors| text| your own colors in place of `palette`, top to horizon: "#0c081e #6a3f5a #ffae68"  
horizon| number| y where the last color sits px · default `0.62h`  
sun| vec2| the sun's center px · default `[0.7w, 0.45h]`  
sun_radius| number| the sun's size px; 0 = no sun · default `0`  
sun_color| color| the sun · default `#fff8e2`  
sun_glow| color| the light around it · default `#ffd292`  
grain| number| 0..1, a faint mottle that hides banding · default `0.02`  
  
### clouds

flat drawn clouds that drift, lit from above, in three rows

top| number| y of the highest row px · default `0.06h`  
---|---|---  
bottom| number| y of the lowest row px · default `0.3h`  
size| number| 1: about 250 px wide · default `1`  
density| number| 0..1, how many · default `0.6`  
speed| number| drift of the nearest row, px/s · default `12`  
color| color| lit side · default `#fffaf2`  
shade| color| underside · default `#d9cfe0`  
opacity| number| 0..1 · default `0.95`  
seed| number| another sky of clouds · default `1`  
shade_width| number| how much of each is shade · default `1`  
  
### stars

a still starry sky on nothing, to lay over a `sky`: three sizes, twinkling

opacity| number| 0..1 · default `1`  
---|---|---  
density| number| 0..1, how many · default `1`  
size| number| of each star · default `1`  
twinkle| number| 0..1 · default `0.6`  
turn| number| degrees turned about `pole`; animate it as the night passes · default `0`  
pole| vec2| what they turn about px · default `[0.5w, -0.8h]`  
horizon| number| y they fade toward px; 0 = none · default `0`  
seed| number| another pattern · default `0`  
  
### moon

a flat moon with a phase and two rings of light, on nothing

center| vec2| px · default `[0.25w, 0.2h]`  
---|---|---  
radius| number| px · default `40`  
phase| number| 0 full, 0.5 half, 1 new · default `0`  
tilt| number| degrees its lit side is turned · default `-20`  
color| color| moon color · default `#faecd0`  
halo| number| 0..1, rings of light around it · default `1`  
opacity| number| 0..1 · default `1`  
  
### milky_way

the band of the milky way with dust lanes: adds light to the `sky` under it

center| vec2| px · default `[0.62w, 0.12h]`  
---|---|---  
angle| number| degrees · default `31`  
width| number| px · default `170`  
strength| number| how bright · default `1`  
color| color| faint parts · default `#463c78`  
color_bright| color| bright parts · default `#aa96c8`  
horizon| number| y it fades toward px; 0 = none · default `0`  
turn| number| degrees turned about `pole`, as `stars` · default `0`  
pole| vec2| what it turns about px · default `[0.5w, -0.8h]`  
  
### aurora

curtains of northern lights in flat steps: adds light to the `sky` under it

y| number| y of its lower edge px · default `0.35h`  
---|---|---  
height| number| px · default `170`  
strength| number| how bright; animate it · default `1`  
speed| number| how fast it moves · default `1`  
color| color| low color · default `#6effbe`  
color_mid| color| middle color · default `#3cd6c4`  
color_top| color| high color · default `#8c64e2`  
steps| number| flat levels; 0 = smooth · default `6`  
seed| number| another pattern · default `0`  
  
### rain

one depth of rain: streaks with fading tails. Use two or three nodes between the layers of a scene

angle| number| degrees from straight down · default `12`  
---|---|---  
speed| number| px/s · default `1450`  
density| number| 0..1 · default `0.5`  
length| number| of a streak px · default `78`  
thickness| number| of a streak px · default `2.1`  
opacity| number| 0..1; animate it as rain starts and stops · default `0.42`  
color| color| streak color · default `#c9e3f0`  
spacing| number| px between columns of streaks · default `22`  
seed| number| another pattern · default `0`  
  
### snowfall

one depth of falling snow, already in the air

size| number| largest flakes px · default `6`  
---|---|---  
speed| number| px/s · default `90`  
density| number| 0..1 · default `0.5`  
wind| number| px/s to the right · default `40`  
sway| number| px each flake wanders · default `10`  
color| color| flake color · default `#e6eeff`  
opacity| number| 0..1 · default `0.9`  
spacing| number| px between flakes · default `70`  
softness| number| 0..1, of their edges · default `0.2`  
seed| number| another pattern · default `0`  
  
### spindrift

snow blown along the ground in streaks

top| number| y where it begins px · default `0.65h`  
---|---|---  
bottom| number| y where it ends px · default `0.85h`  
speed| number| px/s to the right · default `420`  
color| color| snow color · default `#c8dcff`  
opacity| number| 0..1 · default `0.5`  
steps| number| flat levels; 0 = smooth · default `4`  
seed| number| another pattern · default `0`  
  
### lightning

forked bolts at given times, each with a weaker flicker after it, a glow and a flash

at| number | number[]| when, s: one time or several · default `0`  
---|---|---  
start| vec2| where it starts px · default `[0.55w, 0]`  
end| vec2| where it strikes px · default `[0.5w, 0.7h]`  
forks| number| branches · default `4`  
thickness| number| px at its start · default `8`  
flash| number| 0..1, how much the whole frame lights up · default `0.35`  
color| color| bolt color · default `#f4f7ff`  
glow_color| color| color of its glow and the flash · default `#9fb6ff`  
seed| number| another bolt · default `1`  
  
### mist

a band of drifting mist in flat levels

top| number| y where it begins px · default `0.5h`  
---|---|---  
bottom| number| y where it ends px · default `0.8h`  
color| color| mist color · default `#9fb8c8`  
opacity| number| 0..1 · default `0.25`  
speed| number| drift · default `18`  
steps| number| flat levels; 0 = smooth · default `3`  
seed| number| another pattern · default `0`  
  
### frost

ice that grows in from the edges of the frame, corners first

amount| number| 0..1, how far it has grown; animate it · default `1`  
---|---|---  
reach| number| px it grows in · default `260`  
color| color| ice color · default `#e4f0ff`  
opacity| number| 0..1 · default `0.9`  
seed| number| another pattern · default `0`  
  
### fire

flat flames in four colors that stand on `position`, with light around them

position| vec2| the foot of the flames px · default `[0.5w, 0.75h]`  
---|---|---  
height| number| how high they burn: 0.3 embers, 1.2 flaring; animate it · default `1`  
size| number| 1: about 130 px wide and 250 px high · default `1`  
seed| number| another pattern · default `0`  
color| color| outer flame · default `#ed5429`  
color_mid| color| middle · default `#ff9429`  
color_inner| color| inner · default `#ffd64d`  
color_core| color| core · default `#fffae0`  
glow| number| light around it; 0 = none · default `1`  
glow_color| color| color of that light · default `#ff7333`  
lean| number| -1..1, wind · default `0`  
  
### torch

one small flame: a torch, lamp or candle, with light around it

position| vec2| the foot of the flame px · default `[0.5w, 0.6h]`  
---|---|---  
height| number| px · default `60`  
sway| number| how much it flickers · default `1`  
lean| number| -1..1, wind, or the way it is carried · default `0`  
color| color| outer flame · default `#fa7329`  
color_inner| color| inner · default `#ffc74d`  
color_core| color| core · default `#fff7d9`  
glow| number| light around it; 0 = none · default `1`  
glow_color| color| color of that light · default `#ff7333`  
seed| number| another pattern · default `0`  
  
### embers

sparks that rise from a fire and die

position| vec2| where they rise from px; as it moves they stay behind · default `[0.5w, 0.7h]`  
---|---|---  
rate| number| sparks per second · default `22`  
size| number| of the sparks and how far they go · default `1`  
lean| number| degrees from straight up · default `0`  
color| color| at birth · default `#fff1b0`  
color_end| color| at death · default `#ff5a24`  
seed| number| another pattern · default `4`  
  
### smoke

flat puffs that rise from `position`, spread and fade

position| vec2| where it rises from px · default `[0.5w, 0.7h]`  
---|---|---  
size| number| of the puffs and how far they go · default `1`  
lean| number| px to the side by the time they fade · default `150`  
rise| number| px up by the time they fade · default `430`  
color| color| smoke color · default `#78578c`  
opacity| number| 0..1 · default `0.16`  
warm| number| 0..1, lit from below near its foot · default `0`  
warm_color| color| color of that light · default `#ffb06e`  
speed| number| how fast it rises · default `1`  
seed| number| another pattern · default `0`  
puffs| number| 1..24 · default `9`  
  
### steam

light puffs over a pot, a bath or breath on a window

position| vec2| where it rises from px · default `[0.5w, 0.6h]`  
---|---|---  
size| number| of the puffs and how far they go · default `0.5`  
lean| number| px to the side by the time they fade · default `40`  
rise| number| px up by the time they fade · default `300`  
color| color| steam color · default `#fff6ea`  
opacity| number| 0..1 · default `0.3`  
warm| number| 0..1, lit from below near its foot · default `0`  
warm_color| color| color of that light · default `#ffd9a0`  
speed| number| how fast it rises · default `1.3`  
seed| number| another pattern · default `0`  
puffs| number| 1..24 · default `7`  
  
### breath

steam from a mouth or muzzle in the cold

position| vec2| the mouth px; as it moves the puffs stay behind · default `[0.5w, 0.4h]`  
---|---|---  
direction| number| degrees (-90 = up) · default `-20`  
rate| number| puffs per second; animate it to breathe · default `7`  
size| number| of the puffs · default `1`  
color| color| steam color · default `#dfe8ff`  
opacity| number| 0..1 · default `0.44`  
seed| number| another pattern · default `3`  
  
### water

a flat drawn water surface from `horizon` down: marks of light and dark that flow, larger toward the viewer. Mask it, or use it as a path's `fill`

horizon| number| y of its far edge px · default `0.5h`  
---|---|---  
color| color| far color · default `#7fb6c8`  
color_near| color| near color · default `#2c6a8c`  
light| color| light marks · default `#e8f6f4`  
dark| color| dark marks · default `#1d4a6b`  
chop| number| how rough; 0 = calm · default `1`  
flow| number| px/s to the left, for a river · default `30`  
view| number| px below the horizon where marks are a tenth of their size near the viewer; more looks down on it · default `60`  
sparkle| number| 0..1, strength of the light marks · default `0.85`  
seed| number| another pattern · default `0`  
sun_x| number| x of the sun or moon whose path lies on it px · default `0`  
sun_width| number| how wide that path is px; 0 = none · default `0`  
  
### ripples

rings that spread on a water surface (mask it to the water's shape, or use it as a path's `fill`)

spacing| number| px between drops · default `60`  
---|---|---  
squash| number| height over width of the rings · default `0.3`  
radius| number| of a ring at its largest px · default `26`  
rate| number| rings per second at each place · default `1.2`  
thickness| number| px · default `2`  
color| color| ring color · default `#d8eef6`  
opacity| number| 0..1 · default `0.55`  
seed| number| another pattern · default `0`  
  
### splashes

droplets that jump off a line where rain lands

start| vec2| one end of the line px · default `[0, 0.8h]`  
---|---|---  
end| vec2| the other end px · default `[w, 0.8h]`  
depth| number| px the line is thick · default `6`  
rate| number| droplets per second · default `260`  
height| number| how high they jump · default `1`  
size| number| px · default `3.2`  
color| color| droplet color · default `#d6ecf5`  
seed| number| another pattern · default `1`  
  
### drip_curtain

water that pours off an edge (a cave's lip, a roof) and splashes on the ground

d| text| SVG path data of the edge  
---|---|---  
ground| number| y where it lands px · default `0.8h`  
rate| number| drops per second for each px of the edge · default `1.6`  
size| number| px · default `4.2`  
color| color| drop color · default `#cfe6f2`  
seed| number| another pattern · default `3`  
  
## Looks

### drop_shadow (source)

soft shadow under the source (color, opacity, offset, radius)

color| color| default `#000000`  
---|---|---  
offset| vec2| default `[8.0,8.0]`  
opacity| number| default `0.6`  
radius| number| default `12.0`  
  
### glow (source)

soft colored glow around the source

intensity| number| default `1.0`  
---|---|---  
radius| number| default `16.0`  
  
### vignette (source)

darkened edges (inner, outer colors)

inner| color| default `#00000000`  
---|---|---  
outer| color| default `#000000b0`  
  
### stroke_outline (source)

solid outline around the source's shape (color, width px)

color| color| default `#ffffff`  
---|---|---  
width| number| default `4.0`  
  
### bloom (source)

light bleeding from bright areas (threshold, radius, intensity, wide)

intensity| number| default `0.6`  
---|---|---  
radius| number| default `32.0`  
threshold| number| default `0.75`  
wide| number| default `0.3`  
  
### grain (source)

animated film grain (amount)

amount| number| default `0.07`  
---|---|---  
  
### aberration (source)

chromatic fringes toward the edges

amount| number| default `8.0`  
---|---|---  
  
### repeater (source)

count copies, each moved by (dx, dy), turned by rotate degrees and scaled by scale about (cx, cy), fading by fade: trails, radial arrays, tunnels

count| number| default `6.0`  
---|---|---  
cx| number| default `0.0`  
cy| number| default `0.0`  
dx| number| default `0.0`  
dy| number| default `0.0`  
fade| number| default `1.0`  
rotate| number| default `0.0`  
scale| number| default `1.0`  
  
### halftone (source)

riso halftone dots of one ink (cell, angle, r, g, b): sized by the source's coverage, or with tone 1 by how dark it is (to screen footage)

angle| number| default `15.0`  
---|---|---  
b| number| default `0.69`  
cell| number| default `9.0`  
g| number| default `0.28`  
r| number| default `1.0`  
seed| number| default `1.0`  
tone| number| default `0.0`  
  
### glitch (source)

digital glitch: slices, offsets, color splits

amount| number| default `0.5`  
---|---|---  
roll| number| default `0.35`  
tracking| number| default `0.3`  
  
### crt (source)

CRT screen: curvature, scanlines, aperture grille

phosphor| number| default `0.9`  
---|---|---  
  
### dot_matrix (source)

LED dot-matrix resampling

b| number| default `0.61`  
---|---|---  
cell| number| default `11.0`  
g| number| default `1.0`  
r| number| default `0.49`  
  
### glass_pane (source)

frosted, refracting glass pane over what is beneath

bend| number| default `36.0`  
---|---|---  
bevel| number| default `34.0`  
frost| number| default `26.0`  
gain| number| default `0.92`  
height| number| default `400.0`  
lift| number| default `0.06`  
light| number| default `1.0`  
radius| number| default `48.0`  
width| number| default `600.0`  
x| number| default `540.0`  
y| number| default `540.0`  
  
### lens_flare (source)

lens flare from a light at (x, y)

b| number| default `0.6`  
---|---|---  
g| number| default `0.82`  
intensity| number| default `1.0`  
r| number| default `1.0`  
x| number| default `1400.0`  
y| number| default `300.0`  
  
### light_leak (source)

warm film light leaks drifting over the frame

b| number| default `0.18`  
---|---|---  
g| number| default `0.45`  
intensity| number| default `0.6`  
r| number| default `1.0`  
speed| number| default `1.0`  
  
### film_look (source)

lens and film over the source: red halation, a hair of softness, grit, lifted blacks, grade, fringes, vignette, grain (hides the tells of plain 3D)

aberration| number| default `0.8`  
---|---|---  
grain| number| default `0.09`  
grit| number| default `0.35`  
halation| number| default `0.9`  
lift| number| default `0.03`  
saturation| number| default `0.82`  
softness| number| default `0.55`  
vignette| color| default `#000000b0`  
  
### engrave (source)

copperplate engraving: tone to hatching, contours inked, dark backdrop left as paper (spacing, backdrop, ink_*, paper_*)

backdrop| number| default `0.3`  
---|---|---  
ink_b| number| default `0.04`  
ink_g| number| default `0.07`  
ink_r| number| default `0.12`  
paper_b| number| default `0.76`  
paper_g| number| default `0.88`  
paper_r| number| default `0.93`  
spacing| number| default `6.0`
