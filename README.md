# Pro Image Editor

Turn a plain request into a careful edit: look first, change only what was asked, check the result by eye, deliver a new file.

## Contents

- [When to use](#when-to-use)
- [Rules](#rules)
- [Setup](#setup)
- [Workflow](#workflow)
- [Which tool](#which-tool)
- [Reading the request](#reading-the-request)
- [Order of ops](#order-of-ops)
- [Coordinates](#coordinates)
- [Masks](#masks)
- [Common jobs](#common-jobs)
- [Generative edits](#generative-edits)
- [Checklist before delivering](#checklist-before-delivering)
- [People and honesty](#people-and-honesty)
- [Looks and recipes](#looks-and-recipes)
- [Generative edits in detail](#generative-edits-in-detail)
- [Export](#export)
- [Known limits](#known-limits)
- [Script source](#script-source)

## When to use

Edits existing photos and images to a professional standard from a plain-language request. Fixes exposure, white balance, colour, contrast, noise and sharpness; crops, straightens, resizes; removes or replaces backgrounds; removes objects and blemishes; recolours products; blurs backgrounds; adds text, logos and shadows; redacts private data; batch-edits folders; exports for web, print, marketplaces and social media. Use when the user gives an image (JPG, PNG, HEIC, WebP, AVIF, TIFF, RAW) and asks to edit, fix, enhance, retouch, clean up, brighten, crop, cut out, remove, recolour, resize, compress or convert it, or says things like "make this photo look better", "make it pop", "remove the background" or "make it look professional". For creating a new image from text alone, use an image generation skill instead.

## Rules

1. **Never overwrite the original.** Write `<name>-edited.<ext>` next to it unless told otherwise. Keep masks and drafts in a temporary folder.
2. **Look before and after.** Open the image with Read before planning, and open the result before saying it is done. Numbers alone do not show a bad edge.
3. **Always edit from the original.** To revise, change the op list and run it again. Editing an edited JPEG loses quality each time.
4. **Use pixel tools for pixel jobs.** A generative model redraws the whole frame: faces, text and logos drift. Use one only when new content must be invented, then protect the rest (see "Generative edits").
5. **Stay restrained.** When unsure, use half the strength. A professional edit is not noticed.

## Setup

1. Install `uv` (`brew install uv`). Python packages install by themselves on first run.
2. The scripts are at the end of this file. Write them to a folder once:

```bash
python3 - instruction.md ~/pro-image-editor <<'EOF'
import pathlib, re, sys
text = pathlib.Path(sys.argv[1]).read_text()
for name, code in re.findall(r"^### File: (\S+)\n\n````\w+\n(.*?)^````$", text, re.S | re.M):
    path = pathlib.Path(sys.argv[2]) / name
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(code)
    print("wrote", path)
EOF
```

3. Set these two lines in every Bash call, because shell variables do not persist:

```bash
DIR="$HOME/pro-image-editor"          # the folder used in step 2
IE="$DIR/scripts/imgedit.py"
```

`uv run "$IE" ops` lists every op with its parameters; `ops NAME` shows one.

## Workflow

**1. Look.** Run `info` (size, colour profile, clipping, cast, noise, GPS) and Read the image. For HEIC, TIFF or very large files, Read the output of `view` instead. Treat `hints` as hints: a sunset is meant to be warm, and a white product page is meant to be bright.

**2. Decide.** Turn the request into ops with the tables below. Do not ask about things with a sensible default; state the choice in the answer. Ask one question only when different readings would give clearly different pictures, such as "change the background" with no hint to what. If the image was only pasted into the chat and no file path is available, ask for the file.

**3. Mask, if the edit is local.** Build the mask, then Read its `.overlay.jpg` and fix it before using it. Most bad edits are bad masks.

**4. Edit.** Put all ops in one `edit` command so the file is encoded once.

**5. Check.** Run `compare`, Read it, then zoom with `view --box` into faces, edges and text. Work through the checklist below. Fix and re-run from the original, at most about three rounds, then show the best version and say what is still wrong.

**6. Deliver.** Give the file path, one line on what changed, and anything the user should know (detail that could not be recovered, guesses made).

## Which tool

| Request | Use |
|---|---|
| Light, colour, crop, size, sharpness, text, logo, format | `edit` ops |
| Cut out or isolate the subject | `mask --add subject` (macOS), or `ai_mask.py` elsewhere or for difficult hair |
| Change only one area | mask, then any op with `mask=` |
| Small spots, dust, pimples, thin wires (under about 40 px) | `heal` op |
| Remove an object, person in the background, or large mark | `ai_fill.py` |
| New content: another scene, new clothes, extend the frame, change season | generative editor, then `protect` |
| Same look on many photos | `edit --save-recipe`, then `batch` |

## Reading the request

| They say | Usually means | Start with |
|---|---|---|
| "make it better", "enhance" | Fix faults, add little | fix cast, exposure, `levels auto=0.2`, `vibrance 10`, `sharpen 40` |
| "brighter" | Lift the subject, keep highlights | `exposure 0.4`, `tone highlights=-20 shadows=15` |
| "make it pop" | Contrast and subject separation | `contrast 15`, `clarity 15`, `vibrance 18`, slight `vignette 10` |
| "professional" | Clean, neutral, straight, uncluttered | straighten, white balance, tighter crop, distractions removed |
| "cinematic" | Lower highlights, split tone, wide crop | `tone highlights=-25 blacks=-10`, `splittone 18`, `crop ratio=2.39:1` |
| "HD", "clearer" | Sharper, less noise | `denoise 30`, `clarity 12`, `sharpen 60`. Say plainly that lost detail does not come back |
| "natural" | Less of everything | halve all amounts |

More looks and full recipes by subject (portrait, product, food, landscape, document, old photo): [Looks and recipes](#looks-and-recipes).

## Order of ops

Ops run in the order given. Use this order, and leave out what is not needed:

1. `heal`
2. `wb`
3. `denoise`
4. `exposure`, then `levels` or `curve`, then `tone`, `contrast`, `clarity`
5. `vibrance`, `saturation`, `hsl`, `recolor`, `splittone`, `lut`
6. other masked ops: `lens_blur`, `soften`, local `exposure`
7. `cutout`, `background`
8. `perspective`, `straighten`, `crop`, `pad`, `resize`
9. `sharpen` (after resize, since it depends on the final size)
10. `vignette`, `grain`, `text`, `overlay`

Masks must match the image size at their step, so masked ops come before any crop or resize.

```bash
uv run "$IE" edit in.jpg out.jpg \
  --op "wb pick=820,1440" --op "exposure 0.35" \
  --op "tone highlights=-25 shadows=20" --op "vibrance 12" \
  --op "crop ratio=4:5 focus=1500,900" --op "resize long=1350" \
  --op "sharpen 45" --srgb
```

Every non-geometry op also takes `mask=file.png`, `feather=px`, `invert=1` and `strength=0-100`.

White balance: `wb pick=x,y` on a truly gray or white object is reliable. `wb auto=` is a guess that fails when one colour fills the frame (wood, grass, a red wall); check it, or set `temp=` and `tint=` by eye.

## Coordinates

All coordinates are full-resolution pixels of the upright image, origin top-left; percentages also work (`50%,20%`). Never estimate them from a plain view, because large images are reduced before you see them. Draw a labelled grid and read the numbers from it:

```bash
uv run "$IE" view photo.jpg grid.jpg --grid                          # whole image
uv run "$IE" view photo.jpg zoom.jpg --grid --box 900,400,1500,1000  # small targets
```

## Masks

White = affected. Parts combine in the order given.

```bash
uv run "$IE" mask photo.jpg m.png --add subject                                   # main subject, on device
uv run "$IE" mask photo.jpg m.png --add "color #a02a10,40" --and "ellipse 70,10,490,400" --sub "box 160,90,330,200"
uv run "$IE" mask photo.jpg m.png --add "poly 425,65,445,75,400,320,330,290" --grow 6 --feather 2
```

Specs: `subject [N]`, `person`, `box`, `ellipse`, `poly`, `brush`, `grab` (object inside a box), `color`, `luma`, `gradient` (skies), `file`. Run `mask --help` for the syntax.

Feather 1-3 px for object edges, and 2-5% of the image width for light changes. Use no feather for `cutout`.

## Common jobs

**Background removal and replacement**

```bash
uv run "$IE" mask in.jpg m.png --add subject
uv run "$IE" edit in.jpg cut.png --op "cutout mask=m.png"                       # transparent
uv run "$IE" edit in.jpg white.jpg --op "cutout mask=m.png" \
  --op "background #ffffff shadow=30" --op "pad 1:1" --op "resize long=2000"    # product shot
uv run "$IE" edit in.jpg scene.jpg --op "cutout mask=m.png" --op "background to=beach.jpg"
```

Check the cutout on both a light and a dark background. For a leftover fringe add `shrink=1`. When adding a scene, match its light direction, warmth and sharpness, or the subject looks pasted on.

**Object removal.** Cover the whole object plus its shadow and reflection.

```bash
uv run "$IE" mask in.jpg obj.png --add "grab 900,400,1300,900" --grow 8
uv run "$DIR/scripts/ai_fill.py" in.jpg out.png --mask obj.png
```

**Portrait background blur:** `--op "lens_blur 14 subject=m.png"`.

**Change a product colour:** mask the object, then `--op "recolor to=#1f5fa8 mask=m.png"`. Folds and highlights stay.

**Hide private data:** `--op "redact x1,y1,x2,y2"` (solid). Pixelated or blurred text can be recovered, so never use those for numbers, names or plates. Add `--strip` to drop GPS and other metadata.

**Folder:** `uv run "$IE" batch in_dir out_dir --recipe look.txt --ext webp --srgb`. Try the recipe on one or two photos first. Do not use fixed `wb` or `exposure` values across photos taken in different light.

**RAW:** develop it first, for example `sips -s format tiff in.dng --out developed.tiff`, then edit the TIFF.

**Model downloads:** `ai_fill.py` (208 MB) and `ai_mask.py` (179 MB or more) stop and report the model size and licence if it is not installed. Ask the user, then run again with `--download`.

## Generative edits

Read [Generative edits in detail](#generative-edits-in-detail) before using any AI image editor. In short:

1. Ask before uploading a personal photo to an online service, unless the user already chose that service.
2. Prompt with **change + target + details + keep clause**: "Replace the gray sky with a soft orange sunset. Keep the house, trees, people, camera angle and framing exactly the same. Change nothing else."
3. Put the original pixels back everywhere outside the edit:

```bash
uv run "$IE" protect original.jpg ai.png out.jpg --mask area.png --align --match
uv run "$IE" compare original.jpg out.jpg check.jpg --mask area.png --diff
```

`changed_outside_mask_pct` should be close to 0.

## Checklist before delivering

- [ ] The request is met, and nothing else changed
- [ ] Faces look like the same person, with skin texture intact
- [ ] Edges have no halo, fringe or cut-off hair and fingers
- [ ] Whites are not blown and blacks are not blocked, compared with the original
- [ ] Neutral things look neutral, and skin is not orange, gray or magenta
- [ ] Horizon and verticals are straight
- [ ] Text and logos are still readable and spelled correctly
- [ ] No repeated patterns or smears where something was removed
- [ ] Size, format and file weight fit the purpose: [Export](#export)

## People and honesty

- Retouch lightly: temporary marks may go; moles, scars, body shape and skin tone stay unless the person in the photo asks.
- Do not make sexualised or degrading edits, change the clothes of anyone who may be under 18, or realistically place a real person in an act, event or company that did not happen.
- Do not alter IDs, certificates, receipts, screenshots or evidence so that they mislead. Cropping, cleaning and redacting are fine.
- Do not remove someone else's watermark or signature. For the user's own AI-made images, follow their standing watermark and disclosure rules.
- If content was invented rather than recovered, say so.

## Looks and recipes

Starting points, not presets. Run one, look at the result, then adjust. All ops go to `imgedit.py edit --op "..."`.

### Portrait

Aim: the person at their best, still themselves.

```
wb pick=x,y            # white shirt, eye white (zoom in) or gray wall
exposure 0.2
tone highlights=-20 shadows=15
soften 25 mask=skin.png
vibrance 8
sharpen 35
```

- Skin mask: `--add person --and "color #c68863,30"`, with the colour picked from the cheek. Subtract eyes, brows, lips and hair with `--sub "ellipse ..."`.
- Any skin tone is correct as it is. Fix the light, not the skin. Do not lighten skin as a "fix".
- `clarity` ages faces. Mask it to clothes and background, or use a negative value of about -10.
- Crop at mid-thigh, waist or chest, never at a joint. Eyes sit near the upper third.

### Product

Aim: true colour, clean edges, even light.

```
wb pick=x,y
exposure 0.3
levels auto=0.1
cutout mask=m.png
background #ffffff shadow=25
pad 1:1
resize long=2000
sharpen 50
```

- Colour must match the real item, because returns cost money. Avoid `saturation` and `splittone`.
- Glass, jewellery and white-on-white items defeat automatic masks. Check the overlay and repair it with `poly`.
- Keep reflections that show the material. Remove dust and fingerprints with `heal`.

### Food

```
wb temp=6
exposure 0.25
contrast 12
clarity 12
hsl orange s=12
hsl green s=8 h=5
vignette 8
sharpen 40
```

Slightly warm looks fresh; yellow looks old. Keep whites (plates, rice) white.

### Landscape and travel

```
levels auto=0.2
tone highlights=-35 shadows=25
exposure -0.4 mask=sky.png     # sky.png: --add "gradient 0,0,0,55%"
clarity 20
vibrance 18
hsl blue s=10 l=-8
straighten 1.2
sharpen 50
```

Haze: raise `clarity` and lower `tone blacks=-20`. Stop before halos appear along the horizon.

### Interior and property

```
perspective TLx,TLy,TRx,TRy,BRx,BRy,BLx,BLy   # or straighten for a simple tilt
wb pick=x,y            # white wall, away from lamps
tone highlights=-40 shadows=35
exposure 0.2
vibrance 8
sharpen 45
```

Verticals must be vertical. Do not remove permanent faults (cracks, power lines) from a listing photo.

### Night and low light

```
denoise 45
exposure 0.5
tone shadows=20 blacks=-10
vibrance 10
sharpen 30 threshold=8
```

Keep it night: the median brightness should stay well under 100.

### Document, receipt, whiteboard

```
perspective TLx,TLy,TRx,TRy,BRx,BRy,BLx,BLy
bw r=33 g=34 b=33
levels black=60 white=190 gamma=1.1
sharpen 80
```

Read the corners from a `view --grid`. Leave out `bw` if stamps or signatures are coloured.

### Old or faded photo

```
heal spots=x,y,r;x,y,r
levels auto=0.4
wb temp=-15 tint=-5
denoise 30
contrast 10
sharpen 35
```

Use `ai_fill.py` for tears and folds. Colourising and face restoration need a generative editor and are guesses; say so.

### Style looks

| Look | Ops |
|---|---|
| Warm film | `curve 0:12,64:62,192:198,255:246` · `splittone 15` · `grain 12` |
| Moody | `exposure -0.3` · `tone highlights=-30 blacks=-15` · `vibrance -15` · `vignette 18` |
| Bright and airy | `exposure 0.5` · `tone shadows=35 highlights=-15` · `contrast -8` · `wb temp=4` |
| Teal and orange | `splittone 25` · `hsl orange s=10` · `contrast 12` |
| Classic black and white | `bw r=45 g=45 b=10` · `contrast 20` · `clarity 15` · `grain 10` |
| Faded matte | `curve 0:28,128:130,255:238` · `saturation -15` |
| Own LUT | `lut file=look.cube strength=60` |

### What to change when it looks wrong

| Symptom | Cause | Fix |
|---|---|---|
| Crunchy, dirty texture | too much clarity or sharpening | halve both, raise sharpen `threshold` |
| Gray, HDR look | shadows too high | `shadows` under 25, add `blacks=-10` |
| Neon colours | saturation on already strong colours | use `vibrance`, lower one colour with `hsl` |
| Orange skin | warm balance plus saturation | `wb temp=-6`, `hsl orange s=-10` |
| Plastic skin | soften or denoise too strong | `soften` 15-25, `denoise` under 35 |
| Glow around the subject | mask too wide or too soft | `--grow -1`, lower `feather` |
| Bands in the sky | strong curve on an 8-bit file | reduce it, add `grain 6` |
| Flat result | no real black or white | `levels auto=0.2` |

## Generative edits in detail

For edits that need new content. Models redraw the whole picture, so treat the result as a source for one area, not as the final file.

### Choose an editor

Use what is connected in the session, in this order:

1. The service the user named.
2. Google Flow tools (`flow_generate` with the photo in `reference_images`). `flow_edit` is for video only. Check `flow_status` for sign-in and cost first.
3. The `generate-image` skill with `-i photo.jpg` (needs `OPENROUTER_API_KEY`, billed per image).
4. Canva tools, if the image is already in the user's Canva account.

None available: say so and offer the closest local edit. Never ask the user to paste an API key into the chat.

Online editors upload the photo. Ask first when it shows people, documents or a private place, unless the user chose the service. State the cost if there is one.

### Write the prompt

Structure: **change + target + details + keep clause**.

> Replace the plain gray wall behind the woman with a sunlit brick wall, softly out of focus, light from the left as in the photo. Keep her face, hair, hands, clothes, pose, the camera angle and the framing exactly the same. Change nothing else.

- Make one change per turn. Several at once raise the drift.
- Point to the target without doubt: "the mug on the left", not "the mug".
- Describe what should be there: "an empty street", not "no cars". Use negatives only for removals and short exclusions ("no text, no logos").
- Match the light: name its direction, softness and colour from the original.
- Put exact text in quotes and name the style: `the sign reads "OPEN" in white condensed sans-serif`. Better still, leave the area blank and add it with the `text` op.
- With several pictures, number them and give each a role: "image 1 is the photo to edit, image 2 is only the fabric pattern".
- Ask for the same aspect ratio as the original. Otherwise `protect` cannot line it up.

| Task | Wording |
|---|---|
| Remove | "Remove the [object] and its shadow. Continue the [surface] naturally." |
| Replace | "Replace the [object] with [new object], same size, position and lighting." |
| Extend | Use `pad` first, then: "Fill the blank area by continuing the scene. Keep the existing picture unchanged." |
| Relight | "Change the light to [time of day]. Keep all objects, faces and framing." |
| Style | "Redraw as [medium]. Keep the composition, the likeness and the clothes." |

### Run it

Make 2 or 3 versions and pick the best by eye. Branch new tries from the original, not from the last output, because errors add up. If the editor accepts a mask, give it one that covers the old object, its shadow and its reflection with a small margin. Upscale last.

### Put the original back

```bash
uv run "$IE" mask original.jpg area.png --add "..." --grow 12
uv run "$IE" protect original.jpg ai.png out.jpg --mask area.png --align --match
uv run "$IE" compare original.jpg out.jpg check.jpg --mask area.png --diff
```

- `--align` undoes small shifts and scaling. `--match` fits the colour at the border.
- `seam_difference` above about 12 means the edit does not fit: widen the mask to a natural edge (a wall corner, a horizon) or generate again.
- For a new background, mask the background: `--add "box 0,0,100%,100%" --sub subject`. The person then keeps their real pixels.
- Skip `protect` for whole-picture changes (style, relight). Compare faces at full zoom instead.
- A watermark the editor puts in a corner outside the mask disappears with `protect`. For whole-picture results follow the user's own watermark rule. Invisible marks such as SynthID stay.

### When it goes wrong

| Problem | Do |
|---|---|
| Face changed | `protect` with the face outside the mask; if the face must be inside, drop that version |
| Other things moved | stronger keep clause, smaller mask, one change per turn |
| Wrong shape or size | ask for the original ratio, or `crop` the result to match |
| Edit too soft next to the photo | mask plus `grain 6-12` on the new area, or `lens_blur` if it lies behind the subject |
| Garbled text | generate without text, add it with the `text` op |
| Request refused | do not reword to get around it; tell the user |

## Export

Platforms change their limits. If an upload is rejected or the exact limit matters, check the platform's own help page.

### Format

| Use | Format | Options |
|---|---|---|
| Photo to share or post | `.jpg` | `--srgb --quality 90` |
| Website | `.webp` or `.avif` | `--srgb --strip --quality 80 --max-kb 200` |
| Transparency, logo, screenshot | `.png` | `--srgb` |
| More editing later | `.tiff` or `.png` | keep the original profile, full size |
| Print | `.jpg` at quality 95 or `.tiff` | `--dpi 300`, no downsizing |

- Always pass `--srgb` for screens. iPhone photos are Display P3 and look dull or wrong on some sites without it.
- `--strip` removes location and camera data. Use it for anything public.
- `--max-kb` lowers the quality until the file fits. Resize first; a smaller picture at quality 80 beats a big one at 40.
- Enlarging does not add detail. Up to about 1.5x with `resize` is fine. Beyond that use an AI upscaler and check faces and text.

### Sizes

| Place | Pixels | Op |
|---|---|---|
| Instagram feed (4:5) | 1080x1350 | `resize w=1080 h=1350 fit=cover` |
| Instagram story, Reel cover, WhatsApp status | 1080x1920 | `resize w=1080 h=1920 fit=cover` |
| Square post, profile photo | 1080x1080 | `resize w=1080 h=1080 fit=cover` |
| YouTube thumbnail | 1280x720 | `resize w=1280 h=720 fit=cover` |
| LinkedIn or link preview | 1200x627 | `resize w=1200 h=627 fit=cover` |
| Website hero | 1920 wide | `resize w=1920` |
| Amazon main image | 1000 or more on the long side, 2000 is safe | white `#ffffff` background, product fills about 85% |
| Print | inches x 300 | 4x6 in = 1200x1800, A4 = 2480x3508 |

- `fit=cover` crops from the centre. When the subject is off-centre, run `crop ratio=4:5 focus=x,y` first.
- To show the whole picture, use `pad ratio=4:5 fill=blur` (or `fill=#hex`) in place of cropping.
- Instagram crops the profile grid to 3:4. Keep faces and text near the centre.
- Stories and Reels: keep text and faces away from the top and bottom edges, where the app puts its buttons.

### Product filling 85% of a white square

1. Run `mask --add subject` and note the `bbox` in the output.
2. `cutout`, then `crop` to the bbox.
3. `resize long=1700`, then `pad size=2000x2000 fill=transparent`.
4. `background #ffffff shadow=20`, then `sharpen 45`.

## Known limits

- `ai_fill.py` and `ai_mask.py` have not been run with their real AI models yet. Object removal was tested with a stand-in model only, so judge the first results carefully.
- RAW development and a live edit in an online AI editor are also untested.
- `wb auto=` misjudges scenes dominated by one colour. Use `wb pick=x,y`.
- The `subject` and `person` masks need macOS 14 or later with the Xcode command line tools.

## Script source

Complete and unchanged. Run them; there is no need to read them first.

### File: scripts/imgedit.py

````python
# /// script
# requires-python = ">=3.10,<3.14"
# dependencies = [
#   "pillow>=11.3",
#   "pillow-heif>=0.21",
#   "numpy>=2",
#   "opencv-python-headless>=4.10,<5",
# ]
# ///
"""Local, repeatable photo editing from the command line.

  uv run imgedit.py info    photo.jpg
  uv run imgedit.py view    photo.jpg view.jpg [--box x1,y1,x2,y2] [--grid]
  uv run imgedit.py mask    photo.jpg mask.png --add "subject" --sub "box 0,0,50,50"
  uv run imgedit.py edit    photo.jpg out.jpg --op "exposure 0.4" --op "sharpen 60"
  uv run imgedit.py compare photo.jpg out.jpg compare.jpg [--mask mask.png]
  uv run imgedit.py protect photo.jpg ai.png out.png --mask mask.png
  uv run imgedit.py batch   in_dir out_dir --recipe look.txt
  uv run imgedit.py ops     [name]

Coordinates are always full-resolution pixels of the upright image, origin top-left.
All ops in one `edit` run share one float buffer, so the file is encoded only once.
"""

from __future__ import annotations

import argparse
import io
import json
import math
import os
import shlex
import shutil
import subprocess
import sys
from dataclasses import dataclass, replace
from pathlib import Path

import cv2
import numpy as np
from PIL import Image, ImageCms, ImageColor, ImageDraw, ImageFont, ImageOps
from pillow_heif import register_heif_opener

register_heif_opener()

HERE = Path(__file__).resolve().parent
RASTER = {".jpg", ".jpeg", ".png", ".webp", ".avif", ".heic", ".heif", ".tif", ".tiff", ".bmp"}
RAW = {".dng", ".cr2", ".cr3", ".nef", ".arw", ".raf", ".orf", ".rw2"}
LUMA = np.array([0.2126, 0.7152, 0.0722], np.float32)  # Rec. 709 weights


class EditError(Exception):
    """A problem the caller can fix. Printed without a traceback."""


# --------------------------------------------------------------------------- image buffer


@dataclass
class Img:
    rgb: np.ndarray  # float32 HxWx3, 0..1, gamma-encoded in the file's own colour profile
    alpha: np.ndarray | None = None  # float32 HxW, 0..1
    icc: bytes | None = None
    exif: bytes | None = None
    depth: int = 8

    @property
    def h(self) -> int:
        return self.rgb.shape[0]

    @property
    def w(self) -> int:
        return self.rgb.shape[1]


def apply_orientation(a: np.ndarray, o: int) -> np.ndarray:
    if o in (5, 6, 7, 8):
        a = np.swapaxes(a, 0, 1)
    flip_x = {2, 3, 6, 7}
    flip_y = {3, 4, 7, 8}
    if o in flip_x:
        a = a[:, ::-1]
    if o in flip_y:
        a = a[::-1]
    return np.ascontiguousarray(a)


def load(path: str | Path) -> Img:
    p = Path(path)
    if not p.is_file():
        raise EditError(f"File not found: {p}")
    if p.suffix.lower() in RAW:
        raise EditError(
            f"{p.name} is a RAW file. Develop it first, for example on macOS:\n"
            f"  sips -s format tiff {shlex.quote(str(p))} --out developed.tiff"
        )
    try:
        im = Image.open(p)
        im.load()
    except Exception as e:
        raise EditError(f"Cannot read {p.name}: {e}") from e

    icc = im.info.get("icc_profile")
    exif = im.getexif()
    orientation = exif.get(0x0112, 1)

    # Pillow reduces 16-bit RGB to 8-bit, so read those through OpenCV.
    if p.suffix.lower() in {".png", ".tif", ".tiff"}:
        raw = cv2.imdecode(np.fromfile(p, np.uint8), cv2.IMREAD_UNCHANGED)
        if raw is not None and raw.dtype == np.uint16:
            a = raw.astype(np.float32) / 65535.0
            if a.ndim == 2:
                a = np.repeat(a[..., None], 3, 2)
            elif a.shape[2] == 4:
                a = a[..., [2, 1, 0, 3]]
            else:
                a = a[..., ::-1]
            a = apply_orientation(a, orientation)
            if 0x0112 in exif:
                exif[0x0112] = 1
            alpha = a[..., 3].copy() if a.shape[2] == 4 else None
            return Img(np.ascontiguousarray(a[..., :3]), alpha, icc, exif.tobytes() or None, 16)

    im = ImageOps.exif_transpose(im)
    exif_bytes = im.getexif().tobytes() if len(im.getexif()) else None
    if im.mode == "CMYK":
        # CMYK cannot be edited as RGB and its profile must not be kept on an RGB file.
        if icc:
            im = ImageCms.profileToProfile(
                im, ImageCms.ImageCmsProfile(io.BytesIO(icc)), ImageCms.createProfile("sRGB"), outputMode="RGB"
            )
        icc = None
    has_alpha = im.mode in ("RGBA", "LA", "PA") or "transparency" in im.info
    if im.mode in ("L", "LA", "I", "F", "1") and icc:
        icc = None  # a gray profile is invalid on the RGB output
    if im.mode.startswith("I;16") or im.mode == "I":
        g = np.asarray(im, np.float32) / 65535.0
        return Img(np.repeat(g[..., None], 3, 2), None, None, exif_bytes, 16)
    a = np.asarray(im.convert("RGBA" if has_alpha else "RGB"), np.float32) / 255.0
    alpha = a[..., 3].copy() if has_alpha else None
    if alpha is not None and alpha.min() >= 1.0:
        alpha = None
    return Img(a[..., :3].copy(), alpha, icc, exif_bytes, 8)


def to_u8(a: np.ndarray) -> np.ndarray:
    return (np.clip(a, 0, 1) * 255 + 0.5).astype(np.uint8)


def to_pil(img: Img) -> Image.Image:
    if img.alpha is None:
        return Image.fromarray(to_u8(img.rgb), "RGB")
    return Image.fromarray(np.dstack([to_u8(img.rgb), to_u8(img.alpha)]), "RGBA")


def convert_to_srgb(img: Img) -> Img:
    if not img.icc:
        return img
    src = ImageCms.ImageCmsProfile(io.BytesIO(img.icc))
    dst = ImageCms.createProfile("sRGB")
    rgb = ImageCms.profileToProfile(Image.fromarray(to_u8(img.rgb), "RGB"), src, dst, outputMode="RGB")
    return replace(
        img, rgb=np.asarray(rgb, np.float32) / 255.0, icc=ImageCms.ImageCmsProfile(dst).tobytes(), depth=8
    )


def save(img: Img, path: str | Path, *, quality=92, max_kb=0, strip=False, srgb=False, dpi=0) -> dict:
    p = Path(path)
    ext = p.suffix.lower()
    if ext not in RASTER:
        raise EditError(f"Unsupported output type '{ext}'. Use one of: {', '.join(sorted(RASTER))}")
    if srgb:
        img = convert_to_srgb(img)
    p.parent.mkdir(parents=True, exist_ok=True)
    note = None
    if img.alpha is not None and ext in {".jpg", ".jpeg", ".bmp"}:
        # These formats have no transparency; flatten on white rather than exposing hidden pixels.
        img = replace(img, rgb=img.rgb * img.alpha[..., None] + (1 - img.alpha[..., None]), alpha=None)
        note = f"{ext} has no transparency, so it was flattened on white"

    if img.depth == 16 and ext in {".png", ".tif", ".tiff"} and not max_kb:
        a = (np.clip(img.rgb, 0, 1) * 65535 + 0.5).astype(np.uint16)[..., ::-1]
        if img.alpha is not None:
            a = np.dstack([a, (np.clip(img.alpha, 0, 1) * 65535 + 0.5).astype(np.uint16)])
        ok, buf = cv2.imencode(ext, a)
        if not ok:
            raise EditError("16-bit encode failed")
        buf.tofile(p)
        return {"path": str(p), "width": img.w, "height": img.h, "kb": round(p.stat().st_size / 1024), "bit_depth": 16,
                "note": "16-bit file written without an ICC profile or EXIF" if (img.icc or img.exif) else None}

    im = to_pil(img)
    common: dict = {}
    if img.icc:
        common["icc_profile"] = img.icc
    if img.exif and not strip:
        common["exif"] = img.exif
    if dpi:
        common["dpi"] = (dpi, dpi)

    def encode(q: int) -> bytes:
        b = io.BytesIO()
        if ext in {".jpg", ".jpeg"}:
            # 4:4:4 chroma keeps red text and product edges clean at high quality.
            im.save(b, "JPEG", quality=q, subsampling=0 if q >= 90 else 2, optimize=True, progressive=True, **common)
        elif ext == ".webp":
            im.save(b, "WEBP", quality=q, method=6, **common)
        elif ext == ".avif":
            im.save(b, "AVIF", quality=q, **common)
        elif ext in {".heic", ".heif"}:
            im.save(b, "HEIF", quality=q, **common)
        elif ext == ".png":
            im.save(b, "PNG", optimize=True, **common)
        elif ext in {".tif", ".tiff"}:
            try:
                im.save(b, "TIFF", compression="tiff_lzw", **common)
            except RuntimeError:  # libtiff rejects some camera EXIF blocks
                b = io.BytesIO()
                im.save(b, "TIFF", compression="tiff_lzw", **{k: v for k, v in common.items() if k != "exif"})
        else:
            im.save(b, "BMP")
        return b.getvalue()

    data = encode(quality)
    used = quality
    if max_kb and len(data) > max_kb * 1024:
        if ext in {".png", ".tif", ".tiff", ".bmp"}:
            raise EditError(f"{ext} is lossless and is {len(data) // 1024} KB. Use .webp or .jpg for --max-kb, or resize.")
        lo, hi, best = 30, quality - 1, None
        while lo <= hi:
            mid = (lo + hi) // 2
            d = encode(mid)
            if len(d) <= max_kb * 1024:
                best, used, lo = d, mid, mid + 1
            else:
                hi = mid - 1
        if best is None:
            raise EditError(f"Cannot reach {max_kb} KB at {img.w}x{img.h} above quality 30. Add a resize op.")
        data = best
    p.write_bytes(data)
    out = {"path": str(p), "width": img.w, "height": img.h, "kb": round(len(data) / 1024)}
    if ext in {".jpg", ".jpeg", ".webp", ".avif", ".heic", ".heif"}:
        out["quality"] = used
    if note:
        out["note"] = note
    return out


# --------------------------------------------------------------------------- colour helpers


def to_linear(a: np.ndarray) -> np.ndarray:
    """sRGB transfer curve. Display P3 uses the same curve; Adobe RGB is close enough for edits."""
    a = np.clip(a, 0, 1)
    return np.where(a <= 0.04045, a / 12.92, ((a + 0.055) / 1.055) ** 2.4).astype(np.float32)


def to_gamma(a: np.ndarray) -> np.ndarray:
    a = np.clip(a, 0, None)
    return np.where(a <= 0.0031308, a * 12.92, 1.055 * np.power(a, 1 / 2.4) - 0.055).astype(np.float32)


def luma(rgb: np.ndarray) -> np.ndarray:
    return rgb @ LUMA


def lab(rgb: np.ndarray) -> np.ndarray:
    return cv2.cvtColor(np.clip(rgb, 0, 1).astype(np.float32), cv2.COLOR_RGB2LAB)


def unlab(a: np.ndarray) -> np.ndarray:
    return np.clip(cv2.cvtColor(a.astype(np.float32), cv2.COLOR_LAB2RGB), 0, 1)


def with_luma(rgb: np.ndarray, old: np.ndarray, new: np.ndarray) -> np.ndarray:
    """Change brightness while holding hue: scale when darkening, blend toward white when a channel would clip."""
    out = rgb * (np.clip(new, 0, 1) / np.maximum(old, 1e-4))[..., None]
    peak = out.max(2)
    over = peak > 1
    if over.any():
        y = np.clip(new, 0, 1)
        t = np.where(over, (1 - y) / np.maximum(peak - y, 1e-6), 1.0)[..., None]
        out = y[..., None] + (out - y[..., None]) * np.clip(t, 0, 1)
    return np.clip(out, 0, 1)


def color(s: str) -> np.ndarray:
    try:
        return np.array(ImageColor.getrgb(s)[:3], np.float32) / 255.0
    except ValueError as e:
        raise EditError(f"Bad colour '{s}'. Use #rrggbb or a CSS colour name.") from e


def gauss(a: np.ndarray, sigma: float) -> np.ndarray:
    if sigma <= 0:
        return a
    # Large blurs run on a reduced copy: same look, far less time.
    f = int(max(1, sigma // 8))
    if f > 1:
        h, w = a.shape[:2]
        small = cv2.resize(a, (max(1, w // f), max(1, h // f)), interpolation=cv2.INTER_AREA)
        small = cv2.GaussianBlur(small, (0, 0), sigma / f, borderType=cv2.BORDER_REPLICATE)
        return cv2.resize(small, (w, h), interpolation=cv2.INTER_CUBIC)
    return cv2.GaussianBlur(a, (0, 0), sigma, borderType=cv2.BORDER_REPLICATE)


def px(v: str, size: int) -> float:
    v = v.strip()
    return float(v[:-1]) / 100 * size if v.endswith("%") else float(v)


def coords(s: str, w: int, h: int) -> list[float]:
    parts = [p for p in s.replace(";", ",").split(",") if p.strip()]
    try:
        return [px(p, w if i % 2 == 0 else h) for i, p in enumerate(parts)]
    except ValueError as e:
        raise EditError(f"Bad coordinates '{s}'. Use numbers or percentages, for example 10%,20%,300,400.") from e


def box_of(s: str, w: int, h: int) -> tuple[int, int, int, int]:
    c = coords(s, w, h)
    if len(c) != 4:
        raise EditError(f"A box needs x1,y1,x2,y2 (got '{s}')")
    x1, y1, x2, y2 = (round(v) for v in c)
    x1, x2 = max(0, min(x1, x2)), min(w, max(x1, x2))
    y1, y2 = max(0, min(y1, y2)), min(h, max(y1, y2))
    if x2 - x1 < 1 or y2 - y1 < 1:
        raise EditError(f"Box '{s}' is empty inside a {w}x{h} image")
    return x1, y1, x2, y2


def ratio_of(s: str) -> float:
    try:
        if ":" in s:
            a, b = s.split(":")
            return float(a) / float(b)
        return float(s)
    except (ValueError, ZeroDivisionError) as e:
        raise EditError(f"Bad ratio '{s}'. Use 4:5 or 1.91.") from e


def load_mask(path: str, w: int, h: int, feather: float = 0, invert: bool = False) -> np.ndarray:
    p = Path(path)
    if not p.is_file():
        raise EditError(f"Mask not found: {p}")
    m = Image.open(p)
    m = m.getchannel("A") if m.mode in ("RGBA", "LA") and m.getchannel("A").getextrema() != (255, 255) else m.convert("L")
    if m.size != (w, h):
        raise EditError(
            f"Mask {p.name} is {m.width}x{m.height} but the image is {w}x{h} at this step. "
            "Put masked ops before crop, resize or rotate, or build the mask from the current image."
        )
    a = np.asarray(m, np.float32) / 255.0
    if invert:
        a = 1 - a
    return np.clip(gauss(a, feather), 0, 1)


# --------------------------------------------------------------------------- operations

OPS: dict[str, dict] = {}


def op(name: str, main: str | None = None, group: str = "", **defaults):
    """Register an op. `main` is the parameter a bare value goes to: "exposure 0.4" == "exposure ev=0.4"."""

    def wrap(fn):
        OPS[name] = {"fn": fn, "main": main, "defaults": defaults, "doc": (fn.__doc__ or "").strip(), "group": group}
        return fn

    return wrap


def unit(v: float, name: str, lo=-100, hi=100) -> float:
    if not lo <= v <= hi:
        raise EditError(f"{name} must be between {lo} and {hi} (got {v:g})")
    return v / 100


# geometry (no mask support: these change the pixel grid)


@op("crop", "box", "geometry", box="", ratio="", focus="50%,50%")
def _crop(img, a):
    """Crop to box=x1,y1,x2,y2, or to the largest ratio=4:5 frame centred on focus=x,y."""
    if a["box"]:
        x1, y1, x2, y2 = box_of(a["box"], img.w, img.h)
    elif a["ratio"]:
        r = ratio_of(a["ratio"])
        cw, ch = (img.w, round(img.w / r)) if img.w / img.h < r else (round(img.h * r), img.h)
        fx, fy = coords(a["focus"], img.w, img.h)
        x1 = int(min(max(0, round(fx - cw / 2)), img.w - cw))
        y1 = int(min(max(0, round(fy - ch / 2)), img.h - ch))
        x2, y2 = x1 + cw, y1 + ch
    else:
        raise EditError("crop needs box= or ratio=")
    return replace(
        img, rgb=img.rgb[y1:y2, x1:x2].copy(), alpha=None if img.alpha is None else img.alpha[y1:y2, x1:x2].copy()
    )


@op("straighten", "deg", "geometry", deg=0.0)
def _straighten(img, a):
    """Rotate by a small angle (positive = clockwise) and crop to the largest clean rectangle."""
    t = a["deg"]
    if abs(t) > 30:
        raise EditError("straighten is for small tilts (up to 30 degrees). Use rotate for 90/180/270.")
    w, h, r = img.w, img.h, math.radians(abs(t))
    M = cv2.getRotationMatrix2D(((w - 1) / 2, (h - 1) / 2), -t, 1)
    s, c = math.sin(r), math.cos(r)
    long, short = max(w, h), min(w, h)
    if short <= 2 * s * c * long:
        x = 0.5 * short
        rw, rh = (x / s, x / c) if w >= h else (x / c, x / s)
    else:
        k = c * c - s * s
        rw, rh = (w * c - h * s) / k, (h * c - w * s) / k
    rw, rh = max(1, int(rw) - 2), max(1, int(rh) - 2)
    x, y = (w - rw) // 2, (h - rh) // 2

    def warp(v):
        return cv2.warpAffine(v, M, (w, h), flags=cv2.INTER_CUBIC, borderMode=cv2.BORDER_REPLICATE)[y : y + rh, x : x + rw]

    return replace(img, rgb=np.clip(warp(img.rgb), 0, 1), alpha=None if img.alpha is None else np.clip(warp(img.alpha), 0, 1))


@op("rotate", "deg", "geometry", deg=90)
def _rotate(img, a):
    """Rotate clockwise by 90, 180 or 270 degrees. Lossless."""
    k = {90: 3, 180: 2, 270: 1, -90: 1}.get(int(a["deg"]))
    if k is None:
        raise EditError("rotate takes 90, 180 or 270. Use straighten for small angles.")
    return replace(
        img,
        rgb=np.ascontiguousarray(np.rot90(img.rgb, k)),
        alpha=None if img.alpha is None else np.ascontiguousarray(np.rot90(img.alpha, k)),
    )


@op("flip", "axis", "geometry", axis="h")
def _flip(img, a):
    """Mirror: axis=h (left-right) or axis=v (top-bottom). Mirrors any text too."""
    ax = 1 if a["axis"].startswith("h") else 0
    return replace(
        img,
        rgb=np.ascontiguousarray(np.flip(img.rgb, ax)),
        alpha=None if img.alpha is None else np.ascontiguousarray(np.flip(img.alpha, ax)),
    )


@op("perspective", "quad", "geometry", quad="", size="")
def _perspective(img, a):
    """Flatten quad=x,y of top-left, top-right, bottom-right, bottom-left into a rectangle; size=WxH optional."""
    c = coords(a["quad"], img.w, img.h)
    if len(c) != 8:
        raise EditError("perspective needs 4 points: TLx,TLy,TRx,TRy,BRx,BRy,BLx,BLy")
    q = np.array(c, np.float32).reshape(4, 2)
    d = lambda i, j: float(np.linalg.norm(q[i] - q[j]))  # noqa: E731
    if a["size"]:
        w, h = (int(v) for v in a["size"].lower().split("x"))
    else:
        w, h = round(max(d(0, 1), d(3, 2))), round(max(d(0, 3), d(1, 2)))
    M = cv2.getPerspectiveTransform(q, np.array([[0, 0], [w - 1, 0], [w - 1, h - 1], [0, h - 1]], np.float32))
    warp = lambda v: np.clip(cv2.warpPerspective(v, M, (w, h), flags=cv2.INTER_CUBIC), 0, 1)  # noqa: E731
    return replace(img, rgb=warp(img.rgb), alpha=None if img.alpha is None else warp(img.alpha))


def resize_to(img: Img, w: int, h: int) -> Img:
    """Resample in linear light with premultiplied alpha, so edges do not darken or fringe."""
    if (w, h) == (img.w, img.h):
        return img
    interp = cv2.INTER_AREA if w < img.w or h < img.h else cv2.INTER_LANCZOS4
    lin = to_linear(img.rgb)
    if img.alpha is None:
        return replace(img, rgb=np.clip(to_gamma(cv2.resize(lin, (w, h), interpolation=interp)), 0, 1))
    al = np.clip(cv2.resize(img.alpha, (w, h), interpolation=interp), 0, 1)
    pre = cv2.resize(lin * img.alpha[..., None], (w, h), interpolation=interp)
    return replace(img, rgb=np.clip(to_gamma(pre / np.maximum(al, 1e-4)[..., None]), 0, 1), alpha=al)


@op("resize", "long", "geometry", long=0, w=0, h=0, scale=0.0, fit="contain")
def _resize(img, a):
    """long=N, scale=0.5, w= and/or h=. With both: fit=contain (inside), cover (fill + centre crop), exact (stretch)."""
    w, h = int(a["w"]), int(a["h"])
    if a["scale"]:
        w, h = round(img.w * a["scale"]), round(img.h * a["scale"])
    elif a["long"]:
        s = a["long"] / max(img.w, img.h)
        w, h = round(img.w * s), round(img.h * s)
    elif w and h and a["fit"] != "exact":
        s = (max if a["fit"] == "cover" else min)(w / img.w, h / img.h)
        out = resize_to(img, max(1, round(img.w * s)), max(1, round(img.h * s)))
        if a["fit"] == "cover":
            x, y = (out.w - w) // 2, (out.h - h) // 2
            out = replace(out, rgb=out.rgb[y : y + h, x : x + w], alpha=None if out.alpha is None else out.alpha[y : y + h, x : x + w])
        return out
    elif w or h:
        w, h = w or round(img.w * h / img.h), h or round(img.h * w / img.w)
    else:
        raise EditError("resize needs long=, scale=, w= or h=")
    return resize_to(img, max(1, w), max(1, h))


@op("pad", "ratio", "geometry", ratio="", size="", fill="#ffffff", anchor="center")
def _pad(img, a):
    """Extend the canvas to ratio=1:1 or size=WxH without cropping. fill=#hex, blur, edge or transparent."""
    if a["size"]:
        W, H = (int(v) for v in a["size"].lower().split("x"))
        if W < img.w or H < img.h:
            raise EditError(f"pad size {W}x{H} is smaller than the image {img.w}x{img.h}. Resize first.")
    elif a["ratio"]:
        r = ratio_of(a["ratio"])
        W, H = (img.w, round(img.w / r)) if img.w / img.h > r else (round(img.h * r), img.h)
    else:
        raise EditError("pad needs ratio= or size=")
    x, y = anchor_xy(a["anchor"], W, H, img.w, img.h, 0)
    al = img.alpha
    if a["fill"] == "blur":
        bg = resize_to(replace(img, alpha=None), *(round(v * max(W / img.w, H / img.h)) for v in (img.w, img.h))).rgb
        oy, ox = (bg.shape[0] - H) // 2, (bg.shape[1] - W) // 2
        canvas = gauss(bg[max(0, oy) : max(0, oy) + H, max(0, ox) : max(0, ox) + W].copy(), max(W, H) / 40) * 0.85
        canvas = cv2.resize(canvas, (W, H)) if canvas.shape[:2] != (H, W) else canvas
    elif a["fill"] == "edge":
        canvas = cv2.copyMakeBorder(img.rgb, y, H - img.h - y, x, W - img.w - x, cv2.BORDER_REPLICATE)
    elif a["fill"] == "transparent":
        canvas = np.zeros((H, W, 3), np.float32)
    else:
        canvas = np.broadcast_to(color(a["fill"]), (H, W, 3)).copy()
    m = np.ones((img.h, img.w), np.float32) if al is None else al
    reg = canvas[y : y + img.h, x : x + img.w]
    out_alpha = None
    if a["fill"] == "transparent":
        out_alpha = np.zeros((H, W), np.float32)
        out_alpha[y : y + img.h, x : x + img.w] = m
        canvas[y : y + img.h, x : x + img.w] = img.rgb
    else:
        canvas[y : y + img.h, x : x + img.w] = reg * (1 - m[..., None]) + img.rgb * m[..., None]
    return replace(img, rgb=np.clip(canvas, 0, 1), alpha=out_alpha)


# tone


@op("exposure", "ev", "tone", ev=0.0)
def _exposure(img, a):
    """Brightness in photographic stops, in linear light. +1 doubles the light. Typical -1..+1."""
    lin = to_linear(img.rgb) * 2.0 ** a["ev"]
    if a["ev"] > 0:
        # Roll off above 0.8 so bright areas compress instead of clipping to flat white.
        k = 0.8
        top = 2.0 ** a["ev"]
        x = np.clip((lin - k) / (top - k), 0, 1)
        slope = (top - k) / (1 - k)
        lin = np.where(lin > k, k + (1 - k) * (1 - (1 - x) ** slope), lin)
    return replace(img, rgb=np.clip(to_gamma(lin), 0, 1))


@op("levels", "auto", "tone", auto=0.0, black=0.0, white=255.0, gamma=1.0)
def _levels(img, a):
    """black=, white= (0-255) and gamma=, or auto=P to clip P percent at each end (0.1-0.5). Keeps colour balance."""
    b, w = a["black"] / 255, a["white"] / 255
    if a["auto"]:
        y = luma(img.rgb)
        b, w = np.percentile(y, [a["auto"], 100 - a["auto"]])
    if w - b < 0.02:
        raise EditError("levels: white must be above black (the image may be nearly flat)")
    out = np.clip((img.rgb - b) / (w - b), 0, 1) ** (1 / a["gamma"])
    return replace(img, rgb=out.astype(np.float32))


@op("contrast", "amount", "tone", amount=0.0, pivot=0.0)
def _contrast(img, a):
    """S-curve on brightness, -100..100. Pivot defaults to the image's own mid-tone. Typical 5-25."""
    k = unit(a["amount"], "contrast")
    y = luma(img.rgb)
    p = a["pivot"] / 255 if a["pivot"] else float(np.clip(np.median(y), 0.25, 0.65))
    # Curve through (0,0), (pivot,pivot), (1,1), steeper at the pivot for positive amounts.
    g = 1 + abs(k) * 1.5
    e = g if k >= 0 else 1 / g
    lo = p * np.power(np.clip(y / p, 0, 1), e)
    hi = 1 - (1 - p) * np.power(np.clip((1 - y) / (1 - p), 0, 1), e)
    return replace(img, rgb=with_luma(img.rgb, y, np.where(y < p, lo, hi)))


@op("tone", None, "tone", highlights=0.0, shadows=0.0, whites=0.0, blacks=0.0)
def _tone(img, a):
    """Regional brightness, each -100..100: highlights=-40 recovers sky, shadows=30 opens dark areas, whites=, blacks=."""
    hl, sh, wh, bl = (unit(a[k], k) for k in ("highlights", "shadows", "whites", "blacks"))
    y = luma(img.rgb)
    # Weights come from a blurred, edge-aware base so local contrast survives.
    r = max(4, round(min(img.w, img.h) / 40))
    base = guided(y, r, 0.01)
    s_w = np.clip(1 - base / 0.55, 0, 1) ** 1.2
    h_w = np.clip((base - 0.45) / 0.55, 0, 1) ** 1.2
    new = y.copy()
    new = new * (1 + 0.9 * sh * s_w) if sh >= 0 else new * (1 + 0.6 * sh * s_w)
    new = new + 0.22 * hl * h_w
    new = new + 0.12 * wh * np.clip((y - 0.6) / 0.4, 0, 1) + 0.10 * bl * np.clip(1 - y / 0.35, 0, 1)
    return replace(img, rgb=with_luma(img.rgb, y, np.clip(new, 0, 1)))


def guided(g: np.ndarray, r: int, eps: float) -> np.ndarray:
    box = lambda v: cv2.blur(v, (2 * r + 1, 2 * r + 1), borderType=cv2.BORDER_REFLECT)  # noqa: E731
    m = box(g)
    var = box(g * g) - m * m
    k = var / (var + eps)
    return box(k) * g + box(m - k * m)


@op("curve", "points", "tone", points="", channel="rgb")
def _curve(img, a):
    """Smooth tone curve, points=0:0,64:54,192:204,255:255, channel=rgb|r|g|b."""
    try:
        pts = sorted(tuple(float(v) / 255 for v in p.split(":")) for p in a["points"].split(",") if p)
        xs, ys = np.array([p[0] for p in pts]), np.array([p[1] for p in pts])
    except (ValueError, IndexError) as e:
        raise EditError("curve points look like 0:0,64:54,192:204,255:255") from e
    if len(xs) < 2 or (np.diff(xs) <= 0).any():
        raise EditError("curve needs at least 2 points with different inputs")
    lut = monotone(xs, ys, np.linspace(0, 1, 4096)).astype(np.float32)
    ch = {"rgb": [0, 1, 2], "r": [0], "g": [1], "b": [2]}.get(a["channel"])
    if ch is None:
        raise EditError("curve channel must be rgb, r, g or b")
    out = img.rgb.copy()
    for c in ch:
        out[..., c] = np.interp(out[..., c], np.linspace(0, 1, 4096), np.clip(lut, 0, 1))
    return replace(img, rgb=out)


def monotone(x, y, q):
    """Fritsch-Carlson interpolation: smooth, and never overshoots the control points."""
    h, d = np.diff(x), np.diff(y) / np.diff(x)
    m = np.concatenate([[d[0]], (d[:-1] + d[1:]) / 2, [d[-1]]])
    for i in range(len(d)):
        if d[i] == 0:
            m[i] = m[i + 1] = 0
        else:
            s = math.hypot(m[i] / d[i], m[i + 1] / d[i])
            if s > 3:
                m[i], m[i + 1] = 3 * m[i] / s, 3 * m[i + 1] / s
    i = np.clip(np.searchsorted(x, q) - 1, 0, len(h) - 1)
    t = np.clip((q - x[i]) / h[i], 0, 1)
    return (
        (2 * t**3 - 3 * t**2 + 1) * y[i] + (t**3 - 2 * t**2 + t) * h[i] * m[i]
        + (-2 * t**3 + 3 * t**2) * y[i + 1] + (t**3 - t**2) * h[i] * m[i + 1]
    )


@op("clarity", "amount", "tone", amount=0.0, radius=0.0)
def _clarity(img, a):
    """Mid-tone local contrast, -100..100. Adds punch to texture; negative softens. Typical 10-30; avoid on faces."""
    k = unit(a["amount"], "clarity")
    y = luma(img.rgb)
    r = a["radius"] or max(6, min(img.w, img.h) / 50)
    detail = y - guided(y, int(r), 0.02)
    mid = 1 - np.abs(2 * y - 1) ** 2
    return replace(img, rgb=with_luma(img.rgb, y, np.clip(y + 1.2 * k * detail * mid, 0, 1)))


# colour


@op("wb", "auto", "colour", auto=0.0, pick="", temp=0.0, tint=0.0, size=0)
def _wb(img, a):
    """White balance. pick=x,y on something truly gray/white (best), auto=0-1 strength, or temp=/tint= -100..100 (+ = warmer / + = magenta)."""
    lin = to_linear(img.rgb)
    gain = np.ones(3, np.float32)
    if a["pick"]:
        x, y = (int(v) for v in coords(a["pick"], img.w, img.h)[:2])
        r = int(a["size"]) or max(3, min(img.w, img.h) // 200)
        patch = lin[max(0, y - r) : y + r + 1, max(0, x - r) : x + r + 1].reshape(-1, 3)
        if not len(patch):
            raise EditError("wb pick point is outside the image")
        ref = np.median(patch, 0)
        if ref.max() > 0.98 or ref.min() < 0.005:
            raise EditError("wb pick point is clipped or too dark. Pick a mid-gray or off-white area.")
        gain = ref.mean() / ref
    elif a["auto"]:
        # Estimate the light from pixels that are already close to neutral; ignore clipped and dark ones.
        L = lab(img.rgb)
        chroma = np.hypot(L[..., 1], L[..., 2])
        ok = (L[..., 0] > 20) & (img.rgb.max(2) < 0.98)
        if ok.sum() > 500:
            ok &= L[..., 0] >= np.median(L[..., 0][ok])  # bright neutrals show the light's colour best
            near = ok & (chroma <= np.percentile(chroma[ok], 20))
            ref = lin[near].mean(0)
            gain = 1 + (ref.mean() / np.maximum(ref, 1e-4) - 1) * min(1.0, a["auto"])
            gain = np.clip(gain, 0.6, 1.7)
    t, g = unit(a["temp"], "temp") * 0.35, unit(a["tint"], "tint") * 0.25
    gain = gain * np.array([1 + t, 1 - g, 1 - t], np.float32)
    gain = gain / float(gain @ LUMA)  # hold overall brightness
    return replace(img, rgb=np.clip(to_gamma(np.clip(lin * gain.astype(np.float32), 0, 1)), 0, 1))


@op("saturation", "amount", "colour", amount=0.0)
def _saturation(img, a):
    """Uniform colour strength, -100 (gray) to 100. Prefer vibrance for photos of people."""
    k = unit(a["amount"], "saturation")
    y = luma(img.rgb)[..., None]
    return replace(img, rgb=np.clip(y + (img.rgb - y) * (1 + k), 0, 1))


@op("vibrance", "amount", "colour", amount=0.0)
def _vibrance(img, a):
    """Colour strength for muted colours only, with skin hues held back. Typical 10-30."""
    k = unit(a["amount"], "vibrance")
    hsv = cv2.cvtColor(img.rgb, cv2.COLOR_RGB2HSV)
    skin = np.exp(-(((hsv[..., 0] - 25) / 18) ** 2))
    w = (1 - hsv[..., 1]) ** 1.5 * (1 - 0.6 * skin if k > 0 else 1)
    y = luma(img.rgb)[..., None]
    return replace(img, rgb=np.clip(y + (img.rgb - y) * (1 + 1.2 * k * w)[..., None], 0, 1))


HUES = {"red": 0, "orange": 30, "yellow": 58, "green": 115, "aqua": 180, "blue": 225, "purple": 275, "magenta": 320}


@op("hsl", "color", "colour", color="", hue=-1.0, width=35.0, h=0.0, s=0.0, l=0.0)
def _hsl(img, a):
    """Adjust one colour family: color=blue (red orange yellow green aqua blue purple magenta) or hue=0-360; h= degrees, s= and l= -100..100."""
    c = a["hue"] if a["hue"] >= 0 else HUES.get(a["color"], -1)
    if c < 0:
        raise EditError(f"hsl needs color= one of {', '.join(HUES)} or hue=0-360")
    hsv = cv2.cvtColor(img.rgb, cv2.COLOR_RGB2HSV)
    d = np.abs((hsv[..., 0] - c + 180) % 360 - 180)
    w = np.clip(1.5 - d / a["width"], 0, 1) * np.clip(hsv[..., 1] / 0.12, 0, 1)
    w = gauss(w.astype(np.float32), 1.2)
    out = hsv.copy()
    out[..., 0] = (hsv[..., 0] + a["h"] * w) % 360
    out[..., 1] = np.clip(hsv[..., 1] * (1 + unit(a["s"], "s") * w), 0, 1)
    rgb = cv2.cvtColor(out, cv2.COLOR_HSV2RGB)
    y = luma(rgb)
    return replace(img, rgb=with_luma(rgb, y, np.clip(y * (1 + 0.6 * unit(a["l"], "l") * w), 0, 1)))


@op("recolor", "to", "colour", to="", keep_light=0.5)
def _recolor(img, a):
    """Paint a masked object to=#hex while keeping folds, shading and highlights. Needs mask=. keep_light=1 keeps original lightness."""
    if not a.get("mask"):
        raise EditError("recolor needs mask= (build one for the object first)")
    L = lab(img.rgb)
    t = lab(color(a["to"]).reshape(1, 1, 3))[0, 0]
    m = a["_mask"] > 0.5
    if not m.any():
        raise EditError("recolor mask is empty")
    mean = np.median(L[m], 0)
    out = L.copy()
    shift = (t[0] - mean[0]) * (1 - a["keep_light"])
    out[..., 0] = np.clip(L[..., 0] + shift, 0, 100)
    # Shade the colour with the original light: shadows and highlights carry less chroma.
    fade = np.clip(np.minimum(out[..., 0] / max(mean[0] + shift, 1), (100 - out[..., 0]) / max(100 - mean[0] - shift, 1)), 0, 1.0)
    out[..., 1] = t[1] * fade**0.6
    out[..., 2] = t[2] * fade**0.6
    return replace(img, rgb=unlab(out))


@op("bw", None, "colour", r=30.0, g=59.0, b=11.0)
def _bw(img, a):
    """Black and white with channel mix r=, g=, b= (percent). r=60 g=35 b=5 darkens sky and lifts skin."""
    m = np.array([a["r"], a["g"], a["b"]], np.float32)
    if m.sum() <= 0:
        raise EditError("bw mix must add to more than 0")
    return replace(img, rgb=np.repeat(np.clip(img.rgb @ (m / m.sum()), 0, 1)[..., None], 3, 2))


@op("splittone", "amount", "colour", amount=20.0, shadows="#1f4e5f", highlights="#f2b872")
def _splittone(img, a):
    """Tint shadows=#hex and highlights=#hex. amount 0-100, typical 10-25 (default teal/orange)."""
    k = unit(a["amount"], "amount", 0, 100)
    L = lab(img.rgb)
    y = L[..., 0:1] / 100
    s, h = (lab(color(a[c]).reshape(1, 1, 3))[0, 0, 1:] for c in ("shadows", "highlights"))
    L[..., 1:] += k * ((1 - y) ** 1.5 * y**0.3 * s + y**1.5 * (1 - y) ** 0.3 * h)
    return replace(img, rgb=unlab(L))


@op("lut", "file", "colour", file="", strength=100.0)
def _lut(img, a):
    """Apply a 3D .cube file at strength 0-100."""
    p = Path(a["file"])
    if not p.is_file():
        raise EditError(f"LUT not found: {p}")
    n, rows = 0, []
    for line in p.read_text(errors="replace").splitlines():
        s = line.split()
        if not s or s[0].startswith("#"):
            continue
        if s[0] == "LUT_3D_SIZE":
            n = int(s[1])
        elif s[0] == "LUT_1D_SIZE":
            raise EditError("Only 3D .cube files are supported")
        elif s[0][0] in "0123456789-." and len(s) == 3:
            rows.append([float(v) for v in s])
    if not n or len(rows) != n**3:
        raise EditError(f"{p.name} is not a complete 3D .cube file")
    t = np.array(rows, np.float32).reshape(n, n, n, 3)  # indexed b, g, r
    c = np.clip(img.rgb, 0, 1) * (n - 1)
    i0 = np.minimum(c.astype(np.int32), n - 2)
    f = c - i0
    out = np.zeros_like(img.rgb)
    for dr in (0, 1):
        for dg in (0, 1):
            for db in (0, 1):
                w = np.abs(1 - dr - f[..., 0]) * np.abs(1 - dg - f[..., 1]) * np.abs(1 - db - f[..., 2])
                out += w[..., None] * t[i0[..., 2] + db, i0[..., 1] + dg, i0[..., 0] + dr]
    k = unit(a["strength"], "strength", 0, 100)
    return replace(img, rgb=np.clip(img.rgb * (1 - k) + out * k, 0, 1))


# detail


def centre_luma(img: Img, r: int = 600) -> np.ndarray:
    """Native-resolution centre crop, 0-255. Noise and sharpness cannot be measured on a reduced copy."""
    cy, cx = img.h // 2, img.w // 2
    return luma(img.rgb[max(0, cy - r) : cy + r, max(0, cx - r) : cx + r]) * 255


def noise_sigma(c: np.ndarray) -> float:
    """Noise level in 0-255 units, read from the calmer half of the picture so texture is not counted."""
    n = np.abs(cv2.filter2D(c, -1, np.array([[1, -2, 1], [-2, 4, -2], [1, -2, 1]], np.float32)))
    flat = n[n <= np.percentile(n, 50)]
    # The kernel multiplies sigma by 6; the lower half of |Gaussian| averages 0.325 sigma.
    return float(flat.mean() / (0.325 * 6))


@op("denoise", "amount", "detail", amount=30.0)
def _denoise(img, a):
    """Reduce noise, 0-100, scaled to the noise measured in the photo. Typical 25-50; higher smears texture. Slow on very large files."""
    k = unit(a["amount"], "denoise", 0, 100)
    if not k:
        return img
    # Non-local means works best with a filter strength near the noise level; 50 maps to about 1.1 sigma.
    sigma = max(noise_sigma(centre_luma(img)), 0.8)
    u8 = cv2.cvtColor(to_u8(img.rgb), cv2.COLOR_RGB2BGR)
    d = cv2.fastNlMeansDenoisingColored(u8, None, h=float(2.2 * k * sigma), hColor=float(3 * k * sigma), templateWindowSize=5, searchWindowSize=17)
    # Add only the change, so 16-bit sources keep their precision.
    delta = (d.astype(np.float32) - u8.astype(np.float32))[..., ::-1] / 255
    return replace(img, rgb=np.clip(img.rgb + delta, 0, 1))


@op("sharpen", "amount", "detail", amount=50.0, radius=0.0, threshold=3.0)
def _sharpen(img, a):
    """Sharpen brightness only, 0-200. Run last, after resize. radius= px (default fits the size), threshold= 0-20 skips smooth areas."""
    k = unit(a["amount"], "sharpen", 0, 200)
    r = a["radius"] or float(np.clip(max(img.w, img.h) / 2500, 0.6, 1.8))
    y = luma(img.rgb)
    d = y - gauss(y, r)
    d = np.sign(d) * np.maximum(np.abs(d) - a["threshold"] / 255 / 2, 0)
    # Limit overshoot to keep halos off hard edges.
    k3 = np.ones((3, 3), np.uint8)
    new = np.clip(y + 1.6 * k * d, cv2.erode(y, k3) - 0.04, cv2.dilate(y, k3) + 0.04)
    return replace(img, rgb=with_luma(img.rgb, y, np.clip(new, 0, 1)))


@op("blur", "radius", "detail", radius=8.0)
def _blur(img, a):
    """Gaussian blur in linear light. Use lens_blur for backgrounds and redact for private data."""
    return replace(img, rgb=np.clip(to_gamma(gauss(to_linear(img.rgb), a["radius"])), 0, 1))


@op("lens_blur", "radius", "detail", radius=12.0, subject="")
def _lens_blur(img, a):
    """Blur the background behind subject=mask.png with round, bright bokeh and no subject halo."""
    if not a["subject"]:
        raise EditError("lens_blur needs subject=mask.png (white = stays sharp)")
    m = load_mask(a["subject"], img.w, img.h)
    r = max(1, int(a["radius"]))
    # Remove a slightly grown subject from the blur input, so its colour cannot bleed into the background.
    keep = 1 - np.clip(cv2.dilate(m, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))), 0, 1)
    yy, xx = np.mgrid[-r : r + 1, -r : r + 1]
    disc = (xx**2 + yy**2 <= r * r).astype(np.float32)
    disc /= disc.sum()
    lin = to_linear(img.rgb)
    lin = lin * (1 + 1.5 * np.clip(luma(lin) - 0.6, 0, 1))[..., None]  # highlights bloom as in real bokeh
    num = cv2.filter2D(lin * keep[..., None], -1, disc, borderType=cv2.BORDER_REFLECT)
    den = cv2.filter2D(keep, -1, disc, borderType=cv2.BORDER_REFLECT)
    far = gauss(lin * keep[..., None], r * 3) / np.maximum(gauss(keep, r * 3), 1e-3)[..., None]
    t = np.clip(den / 0.15, 0, 1)[..., None]
    bg = to_gamma(np.clip(num / np.maximum(den, 1e-3)[..., None] * t + far * (1 - t), 0, 1))
    return replace(img, rgb=np.clip(img.rgb * m[..., None] + bg * (1 - m[..., None]), 0, 1))


@op("soften", "amount", "detail", amount=30.0, radius=0.0)
def _soften(img, a):
    """Even out skin blotches while keeping pores (frequency separation). Use with a skin mask. Typical 20-40."""
    k = unit(a["amount"], "soften", 0, 100)
    r = a["radius"] or max(4, min(img.w, img.h) / 120)
    low = gauss(img.rgb, r)
    high = img.rgb - low
    even = np.dstack([guided(low[..., c], int(r * 3), 0.004) for c in range(3)])
    return replace(img, rgb=np.clip(low * (1 - k) + even * k + high, 0, 1))


@op("heal", "spots", "detail", spots="", radius=0.0)
def _heal(img, a):
    """Remove small marks: spots=x,y,r;x,y,r or mask=. For anything larger than about 40 px, use ai_fill.py."""
    m = np.zeros((img.h, img.w), np.uint8)
    if a["spots"]:
        for s in a["spots"].split(";"):
            v = s.split(",")
            if len(v) != 3:
                raise EditError("heal spots look like x,y,r;x,y,r")
            cv2.circle(m, (round(px(v[0], img.w)), round(px(v[1], img.h))), max(1, round(float(v[2]))), 255, -1)
    elif a.get("mask"):
        m = to_u8(a["_mask"] > 0.3)
    else:
        raise EditError("heal needs spots= or mask=")
    ys, xs = np.nonzero(m)
    if not len(xs):
        return img
    pad = 40
    x1, x2, y1, y2 = max(0, xs.min() - pad), xs.max() + pad, max(0, ys.min() - pad), ys.max() + pad
    reg, rm = img.rgb[y1:y2, x1:x2], m[y1:y2, x1:x2]
    fill = cv2.inpaint(to_u8(reg), rm, a["radius"] or 5, cv2.INPAINT_TELEA).astype(np.float32) / 255
    # Plain inpainting is too smooth: put back grain measured from the surrounding pixels.
    ring = (cv2.dilate(rm, np.ones((25, 25), np.uint8)) > 0) & (rm == 0)
    if ring.any():
        hp = reg - cv2.GaussianBlur(reg, (0, 0), 1.5)
        sd = np.median(np.abs(hp[ring]), 0) * 1.48
        fill += np.random.default_rng(0).normal(0, 1, rm.shape)[..., None].astype(np.float32) * sd
    w = np.clip(gauss(cv2.dilate(rm, np.ones((3, 3), np.uint8)).astype(np.float32) / 255, 1.2), 0, 1)[..., None]
    out = img.rgb.copy()
    out[y1:y2, x1:x2] = np.clip(reg * (1 - w) + fill * w, 0, 1)
    a["_mask"] = None  # already blended here
    return replace(img, rgb=out)


@op("redact", "box", "detail", box="", mode="solid", color="#000000")
def _redact(img, a):
    """Hide private data in box= or mask=. mode=solid is safe; mode=pixelate is cosmetic only and can be reversed for text."""
    if a["box"]:
        x1, y1, x2, y2 = box_of(a["box"], img.w, img.h)
    elif a.get("mask"):
        ys, xs = np.nonzero(a["_mask"] > 0.01)
        if not len(xs):
            raise EditError("redact mask is empty")
        x1, y1, x2, y2 = xs.min(), ys.min(), xs.max() + 1, ys.max() + 1
    else:
        raise EditError("redact needs box= or mask=")
    out = img.rgb.copy()
    reg = out[y1:y2, x1:x2]
    if a["mode"] == "solid":
        reg[:] = color(a["color"])
    elif a["mode"] == "pixelate":
        n = 8  # blocks across the long side: few enough to hide a face
        s = max(1, max(reg.shape[:2]) // n)
        sm = cv2.resize(reg, (max(1, reg.shape[1] // s), max(1, reg.shape[0] // s)), interpolation=cv2.INTER_AREA)
        out[y1:y2, x1:x2] = cv2.resize(sm, (reg.shape[1], reg.shape[0]), interpolation=cv2.INTER_NEAREST)
    else:
        raise EditError("redact mode must be solid or pixelate")
    if a.get("mask") and a["mode"] == "solid":
        a["_mask"] = (a["_mask"] > 0.01).astype(np.float32)  # no soft edge that leaks content
    return replace(img, rgb=out)


# compositing and finish


def decontaminate(rgb: np.ndarray, al: np.ndarray) -> np.ndarray:
    """Replace background colour trapped in soft edges with colour from the solid part of the subject."""
    solid = (al > 0.95).astype(np.float32)
    if solid.sum() < 50:
        return rgb
    r = max(3.0, min(rgb.shape[:2]) / 300)
    out, have = np.zeros_like(rgb), np.zeros_like(al)
    for s in (r, r * 3, r * 9):
        den = gauss(solid, s)
        fill = gauss(rgb * solid[..., None], s) / np.maximum(den, 1e-4)[..., None]
        w = np.clip(den / 0.02, 0, 1) * (1 - have)
        out += fill * w[..., None]
        have += w
    est = np.where(have[..., None] > 0.05, out / np.maximum(have, 1e-4)[..., None], rgb)
    k = np.clip((0.98 - al) / 0.5, 0, 1)[..., None]
    return np.clip(rgb * (1 - k) + est * k, 0, 1)


@op("cutout", None, "composite", shrink=0.0)
def _cutout(img, a):
    """Make everything outside mask= transparent and clean the edge colour. shrink= px trims a leftover fringe."""
    if not a.get("mask"):
        raise EditError("cutout needs mask=")
    m = a["_mask"]
    if a["shrink"]:
        n = int(round(a["shrink"])) * 2 + 1
        m = gauss(cv2.erode(m, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (n, n))), 0.7)
    al = m if img.alpha is None else m * img.alpha
    a["_mask"] = None
    return replace(img, rgb=decontaminate(img.rgb, al), alpha=al)


@op("background", "to", "composite", to="#ffffff", shadow=0.0, shadow_blur=0.0, shadow_dy=0.0)
def _background(img, a):
    """Put a transparent image on to=#hex or to=photo.jpg (fills the frame). shadow=0-100 adds a soft drop shadow."""
    if img.alpha is None:
        raise EditError("background needs transparency. Run cutout mask=... first.")
    if Path(a["to"]).suffix.lower() in RASTER:
        bg = _resize(replace(load(a["to"]), alpha=None), {"w": img.w, "h": img.h, "fit": "cover", "long": 0, "scale": 0}).rgb
    else:
        bg = np.broadcast_to(color(a["to"]), img.rgb.shape).copy()
    if a["shadow"]:
        k = unit(a["shadow"], "shadow", 0, 100)
        dy = a["shadow_dy"] or img.h * 0.012
        s = gauss(img.alpha, a["shadow_blur"] or min(img.w, img.h) * 0.015)
        s = cv2.warpAffine(s, np.float32([[1, 0, 0], [0, 1, dy]]), (img.w, img.h))
        bg = bg * (1 - np.clip(s, 0, 1) * k)[..., None]
    al = img.alpha[..., None]
    return replace(img, rgb=np.clip(img.rgb * al + bg * (1 - al), 0, 1).astype(np.float32), alpha=None)


def anchor_xy(anchor: str, W: int, H: int, w: int, h: int, margin: float) -> tuple[int, int]:
    an = anchor.lower()
    if "," in an:
        x, y = coords(an, W, H)
        return round(x), round(y)
    x = margin if "left" in an else W - w - margin if "right" in an else (W - w) / 2
    y = margin if "top" in an else H - h - margin if "bottom" in an else (H - h) / 2
    return round(x), round(y)


def blend_layer(img: Img, layer: Image.Image, x: int, y: int, opacity: float) -> Img:
    full = Image.new("RGBA", (img.w, img.h), (0, 0, 0, 0))
    full.paste(layer, (x, y))
    f = np.asarray(full, np.float32) / 255
    la = f[..., 3] * opacity
    base = np.ones_like(la) if img.alpha is None else img.alpha
    out_a = la + base * (1 - la)
    rgb = (f[..., :3] * la[..., None] + img.rgb * (base * (1 - la))[..., None]) / np.maximum(out_a, 1e-4)[..., None]
    return replace(img, rgb=np.clip(rgb, 0, 1), alpha=None if img.alpha is None else out_a)


@op("overlay", "file", "composite", file="", anchor="bottom-right", width="18%", margin="3%", opacity=100.0)
def _overlay(img, a):
    """Place a logo or picture: file=logo.png anchor=bottom-right|top-left|center|x,y width=18% margin=3% opacity=0-100."""
    ov = load(a["file"])
    w = max(1, round(px(str(a["width"]), img.w)))
    ov = resize_to(ov, w, max(1, round(ov.h * w / ov.w)))
    x, y = anchor_xy(a["anchor"], img.w, img.h, ov.w, ov.h, px(str(a["margin"]), min(img.w, img.h)))
    return blend_layer(img, to_pil(ov).convert("RGBA"), x, y, unit(a["opacity"], "opacity", 0, 100))


FONT_DIRS = [
    "/System/Library/Fonts", "/System/Library/Fonts/Supplemental", "/Library/Fonts", "~/Library/Fonts",
    "/usr/share/fonts", "~/.local/share/fonts", "C:/Windows/Fonts",
]
DEFAULT_FONTS = ["Helvetica Neue", "HelveticaNeue", "Arial Bold", "Arial", "DejaVuSans", "segoeui"]


def find_font(name: str, size: int, index: int) -> ImageFont.FreeTypeFont:
    if name and Path(name).expanduser().is_file():
        return ImageFont.truetype(str(Path(name).expanduser()), size, index=index)
    files = [f for d in FONT_DIRS for f in Path(d).expanduser().rglob("*") if f.suffix.lower() in {".ttf", ".ttc", ".otf"}]
    key = lambda s: s.lower().replace(" ", "").replace("-", "").replace("_", "")  # noqa: E731
    for want in [name] if name else DEFAULT_FONTS:
        hit = [f for f in files if key(f.stem) == key(want)] or sorted((f for f in files if key(want) in key(f.stem)), key=lambda f: len(f.stem))
        if hit:
            return ImageFont.truetype(str(hit[0]), size, index=index)
    raise EditError(f"Font '{name or 'default'}' not found. Pass font=/path/to/file.ttf")


@op("text", "text", "composite", text="", anchor="bottom", size="6%", color="#ffffff", font="", index=0,
    margin="5%", stroke=0.0, stroke_color="#000000", shadow=0.0, width="88%", align="center", opacity=100.0)
def _text(img, a):
    """Add text with wrapping: text='Big Sale' anchor=top|bottom|center|x,y size=6% (of height) color= font= stroke= px shadow=0-100."""
    if not a["text"]:
        raise EditError("text needs text='...'")
    size = max(6, round(px(str(a["size"]), img.h)))
    font = find_font(a["font"], size, int(a["index"]))
    limit = px(str(a["width"]), img.w)
    lines = []
    for para in a["text"].replace("\\n", "\n").split("\n"):
        cur = ""
        for word in para.split(" "):
            trial = f"{cur} {word}".strip()
            if cur and font.getlength(trial) > limit:
                lines.append(cur)
                cur = word
            else:
                cur = trial
        lines.append(cur)
    body, st = "\n".join(lines), int(a["stroke"])
    kw = dict(font=font, align=a["align"], spacing=round(size * 0.25), stroke_width=st)
    x1, y1, x2, y2 = ImageDraw.Draw(Image.new("L", (1, 1))).multiline_textbbox((0, 0), body, **kw)
    pad = size
    w, h = math.ceil(x2 - x1), math.ceil(y2 - y1)
    if w > img.w or h > img.h:
        raise EditError(f"Text block is {w}x{h}, larger than the image {img.w}x{img.h}. Lower size= or shorten it.")
    layer = Image.new("RGBA", (w + 2 * pad, h + 2 * pad), (0, 0, 0, 0))
    rgba = tuple(int(v * 255) for v in color(a["color"])) + (255,)
    sc = tuple(int(v * 255) for v in color(a["stroke_color"])) + (255,)
    ImageDraw.Draw(layer).multiline_text((pad - x1, pad - y1), body, fill=rgba, stroke_fill=sc, **kw)
    x, y = anchor_xy(a["anchor"], img.w, img.h, w, h, px(str(a["margin"]), min(img.w, img.h)))
    out = img
    if a["shadow"]:
        sh = np.asarray(layer.getchannel("A"), np.float32) / 255
        sh = to_u8(np.clip(gauss(sh, size * 0.12) * 1.4, 0, 1) * unit(a["shadow"], "shadow", 0, 100))
        s_layer = Image.merge("RGBA", [Image.new("L", layer.size, 0)] * 3 + [Image.fromarray(sh)])
        out = blend_layer(out, s_layer, x - pad, y - pad + round(size * 0.05), 1)
    return blend_layer(out, layer, x - pad, y - pad, unit(a["opacity"], "opacity", 0, 100))


@op("vignette", "amount", "finish", amount=20.0, size=70.0)
def _vignette(img, a):
    """Darken (positive) or lighten (negative) the corners, -100..100. Typical 8-20. size= 0-100 clear centre."""
    k = unit(a["amount"], "vignette")
    yy, xx = np.mgrid[0 : img.h, 0 : img.w].astype(np.float32)
    d = np.hypot((xx - img.w / 2) / (img.w / 2), (yy - img.h / 2) / (img.h / 2)) / math.sqrt(2)
    s = a["size"] / 100 * 0.7
    w = np.clip((d - s) / (1 - s), 0, 1)
    w = w * w * (3 - 2 * w)
    return replace(img, rgb=np.clip(to_gamma(to_linear(img.rgb) * (1 - k * w)[..., None]), 0, 1))


@op("grain", "amount", "finish", amount=15.0, size=1.0)
def _grain(img, a):
    """Film-style grain, 0-100, strongest in mid-tones. Also hides banding. Typical 8-20."""
    k = unit(a["amount"], "grain", 0, 100)
    n = np.random.default_rng(7).normal(0, 1, (img.h, img.w)).astype(np.float32)
    if a["size"] > 0.5:
        n = cv2.GaussianBlur(n, (0, 0), a["size"] * 0.6)
        n /= n.std() + 1e-6
    y = luma(img.rgb)
    return replace(img, rgb=np.clip(img.rgb + (n * 0.09 * k * (1 - np.abs(2 * y - 1) ** 2 * 0.8))[..., None], 0, 1))


GEOMETRY = {n for n, o in OPS.items() if o["group"] == "geometry"}
COMMON = {"mask": "", "feather": 0.0, "invert": 0.0, "strength": 100.0}


def parse_op(text: str) -> tuple[str, dict]:
    try:
        parts = shlex.split(text)
    except ValueError as e:
        raise EditError(f"Cannot parse op '{text}': {e}") from e
    if not parts:
        raise EditError("Empty op")
    name, rest = parts[0], parts[1:]
    if name not in OPS:
        close = [n for n in OPS if n.startswith(name[:3])] or sorted(OPS)
        raise EditError(f"Unknown op '{name}'. Did you mean: {', '.join(close)}?")
    spec = OPS[name]
    allowed = dict(spec["defaults"])
    if name not in GEOMETRY:
        allowed = {**COMMON, **allowed}
    vals = dict(allowed)
    for r in rest:
        k, eq, v = r.partition("=")
        if not eq or (k not in allowed and spec["main"] and not k.isidentifier()):
            if not spec["main"]:
                raise EditError(f"'{name}' needs key=value parameters: {', '.join(allowed)}")
            k, v = spec["main"], r
        if k not in allowed:
            raise EditError(f"'{name}' has no parameter '{k}'. It takes: {', '.join(allowed)}")
        d = allowed[k]
        try:
            vals[k] = v if isinstance(d, str) else int(float(v)) if isinstance(d, int) else float(v)
        except ValueError as e:
            raise EditError(f"{name} {k}={v} should be a number") from e
    return name, vals


def apply_ops(img: Img, ops: list[str]) -> Img:
    for text in ops:
        name, a = parse_op(text)
        a["_mask"] = None
        if a.get("mask"):
            a["_mask"] = load_mask(a["mask"], img.w, img.h, a["feather"], bool(a["invert"]))
        had_mask = a["_mask"] is not None
        try:
            out = OPS[name]["fn"](img, a)
        except EditError as e:
            raise EditError(f"[{text}] {e}") from e
        k = a.get("strength", 100.0) / 100 if name not in GEOMETRY and name != "lut" else 1.0
        w = a["_mask"] if had_mask else None  # an op sets _mask to None when it blended by itself
        if (w is not None or k < 1) and out.rgb.shape == img.rgb.shape:
            w3 = (w[..., None] if w is not None else 1.0) * k
            out = replace(out, rgb=np.clip(img.rgb * (1 - w3) + out.rgb * w3, 0, 1).astype(np.float32))
        img = replace(out, rgb=out.rgb.astype(np.float32))
    return img


# --------------------------------------------------------------------------- masks


def apple_vision_mask(path: Path, w: int, h: int, instance: int, kind: str = "subject") -> np.ndarray:
    if sys.platform != "darwin" or not shutil.which("swiftc"):
        raise EditError("The 'subject' mask uses Apple Vision (macOS 14+ with Xcode tools). Use ai_mask.py instead.")
    src = HERE / "subject_mask.swift"
    cache = Path.home() / ".cache" / "pro-image-editor"
    exe = cache / "subject_mask"
    if not exe.exists() or exe.stat().st_mtime < src.stat().st_mtime:
        cache.mkdir(parents=True, exist_ok=True)
        r = subprocess.run(["swiftc", "-O", str(src), "-o", str(exe)], capture_output=True, text=True)
        if r.returncode:
            raise EditError(f"Could not compile subject_mask.swift:\n{r.stderr[-800:]}")
    tmp = cache / f"mask-{os.getpid()}.png"
    up = cache / f"upright-{os.getpid()}.png"
    try:
        # Hand over an upright copy, so mask and image always share one pixel grid.
        to_pil(load(path)).convert("RGB").save(up, compress_level=1)
        r = subprocess.run([str(exe), str(up), str(tmp), str(instance), kind], capture_output=True, text=True)
        if r.returncode:
            raise EditError(r.stderr.strip() or "Apple Vision found no subject")
        print(r.stdout.strip(), file=sys.stderr)
        m = np.asarray(Image.open(tmp).convert("L"), np.float32) / 255
    finally:
        tmp.unlink(missing_ok=True)
        up.unlink(missing_ok=True)
    return m if m.shape == (h, w) else cv2.resize(m, (w, h), interpolation=cv2.INTER_CUBIC)


MASK_HELP = """Mask specs for --add / --sub / --and:
  subject [N]            main subject, Apple Vision, on device (N = one instance)
  person                 all people, Apple Vision
  box x1,y1,x2,y2        rectangle
  ellipse x1,y1,x2,y2    ellipse inside that box
  poly x,y,x,y,...       polygon
  brush r;x,y,x,y,...    stroke of radius r along the points
  grab x1,y1,x2,y2       the object inside the box (GrabCut, no model needed)
  color #hex[,tol]       pixels near a colour (tol in Lab units, default 18)
  luma lo,hi             brightness range 0-255
  gradient x1,y1,x2,y2   white at the first point fading to black at the second
  file mask.png          another mask"""


def mask_part(img: Img, path: Path, spec: str) -> np.ndarray:
    kind, _, arg = spec.strip().partition(" ")
    arg = arg.strip()
    w, h = img.w, img.h
    m = np.zeros((h, w), np.uint8)
    if kind in ("subject", "person"):
        return apple_vision_mask(path, w, h, int(arg or 0), kind)
    if kind == "box":
        x1, y1, x2, y2 = box_of(arg, w, h)
        m[y1:y2, x1:x2] = 255
    elif kind == "ellipse":
        x1, y1, x2, y2 = box_of(arg, w, h)
        cv2.ellipse(
            m, ((x1 + x2) // 2, (y1 + y2) // 2), ((x2 - x1) // 2, (y2 - y1) // 2), 0, 0, 360, 255, -1, cv2.LINE_AA
        )
    elif kind == "poly":
        pts = np.array(coords(arg, w, h), np.float32)
        if len(pts) < 6 or len(pts) % 2:
            raise EditError("poly needs at least 3 x,y points")
        cv2.fillPoly(m, [pts.reshape(-1, 2).round().astype(np.int32)], 255, cv2.LINE_AA)
    elif kind == "brush":
        r, _, p = arg.partition(";")
        pts = np.array(coords(p, w, h), np.float32).reshape(-1, 2).round().astype(int)
        rad = max(1, round(float(r)))
        for i, q in enumerate(pts):
            cv2.circle(m, tuple(int(v) for v in q), rad, 255, -1, cv2.LINE_AA)
            if i:
                cv2.line(m, tuple(int(v) for v in pts[i - 1]), tuple(int(v) for v in q), 255, rad * 2, cv2.LINE_AA)
    elif kind == "grab":
        x1, y1, x2, y2 = box_of(arg, w, h)
        # GrabCut needs some surrounding background; work on a reduced crop for speed.
        bw, bh = x2 - x1, y2 - y1
        mx, my = max(12, bw // 3), max(12, bh // 3)
        cx1, cy1, cx2, cy2 = max(0, x1 - mx), max(0, y1 - my), min(w, x2 + mx), min(h, y2 + my)
        crop = to_u8(img.rgb[cy1:cy2, cx1:cx2])[..., ::-1]
        s = min(1.0, 900 / max(crop.shape[:2]))
        small = cv2.resize(crop, None, fx=s, fy=s, interpolation=cv2.INTER_AREA)
        g = np.zeros(small.shape[:2], np.uint8)
        rect = [round(v * s) for v in (x1 - cx1, y1 - cy1, bw, bh)]
        bgd, fgd = np.zeros((1, 65)), np.zeros((1, 65))
        cv2.setRNGSeed(0)
        cv2.grabCut(np.ascontiguousarray(small), g, rect, bgd, fgd, 6, cv2.GC_INIT_WITH_RECT)
        fg = np.where((g == 1) | (g == 3), 255, 0).astype(np.uint8)
        if not fg.any():
            raise EditError("grab found no object in that box. Draw the box a little larger, or use poly.")
        fg = cv2.morphologyEx(fg, cv2.MORPH_CLOSE, np.ones((5, 5), np.uint8))
        m[cy1:cy2, cx1:cx2] = np.clip(cv2.resize(fg, (cx2 - cx1, cy2 - cy1), interpolation=cv2.INTER_CUBIC), 0, 255)
    elif kind == "color":
        c, _, tol = arg.partition(",")
        d = np.linalg.norm(lab(img.rgb) - lab(color(c).reshape(1, 1, 3)), axis=2)
        t = float(tol or 18)
        return np.clip(1.5 - d / t, 0, 1).astype(np.float32)
    elif kind == "luma":
        lo, hi = (float(v) / 255 for v in arg.split(","))
        y, soft = luma(img.rgb), 0.06
        return (np.clip((y - lo) / soft + 1, 0, 1) * np.clip((hi - y) / soft + 1, 0, 1)).astype(np.float32)
    elif kind == "gradient":
        x1, y1, x2, y2 = coords(arg, w, h)
        yy, xx = np.mgrid[0:h, 0:w].astype(np.float32)
        n = (x2 - x1) ** 2 + (y2 - y1) ** 2
        if not n:
            raise EditError("gradient needs two different points")
        t = np.clip(((xx - x1) * (x2 - x1) + (yy - y1) * (y2 - y1)) / n, 0, 1)
        return (1 - t * t * (3 - 2 * t)).astype(np.float32)
    elif kind == "file":
        return load_mask(arg, w, h)
    else:
        raise EditError(f"Unknown mask spec '{kind}'.\n{MASK_HELP}")
    return m.astype(np.float32) / 255


class Ordered(argparse.Action):
    """Keeps --add / --sub / --and in the order given."""

    def __call__(self, parser, ns, value, opt=None):
        ns.parts = [*(getattr(ns, "parts", None) or []), (opt.lstrip("-"), value)]


def cmd_mask(a):
    img = load(a.image)
    parts = getattr(a, "parts", None) or []
    if not parts:
        raise EditError("Give at least one --add.\n" + MASK_HELP)
    m = np.zeros((img.h, img.w), np.float32)
    for how, spec in parts:
        p = mask_part(img, Path(a.image), spec)
        m = np.maximum(m, p) if how == "add" else m * (1 - p) if how == "sub" else np.minimum(m, p)
    if a.invert:
        m = 1 - m
    if a.grow:
        n = abs(a.grow) * 2 + 1
        k = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (n, n))
        m = cv2.dilate(m, k) if a.grow > 0 else cv2.erode(m, k)
    m = np.clip(gauss(m, a.feather), 0, 1)
    guard_output(a.out, a.force, a.image)
    Image.fromarray(to_u8(m), "L").save(a.out)
    # Red overlay for checking, because a bare mask does not show what it missed.
    prev = Path(a.out).with_suffix(".overlay.jpg")
    s = min(1.0, 1600 / max(img.w, img.h))
    ov = img.rgb * 0.75 * (1 - m[..., None] * 0.55) + np.array([1, 0.1, 0.1], np.float32) * m[..., None] * 0.55
    Image.fromarray(to_u8(cv2.resize(ov, None, fx=s, fy=s, interpolation=cv2.INTER_AREA))).save(prev, quality=88)
    ys, xs = np.nonzero(m > 0.5)
    emit({
        "mask": a.out, "check_overlay": str(prev), "size": [img.w, img.h], "coverage_pct": round(float(m.mean() * 100), 2),
        "bbox": [int(xs.min()), int(ys.min()), int(xs.max()) + 1, int(ys.max()) + 1] if len(xs) else None,
    })


# --------------------------------------------------------------------------- commands


def emit(d: dict):
    """One key per line with compact values: valid JSON that stays short."""
    rows = [f"  {json.dumps(k)}: {json.dumps(v, ensure_ascii=False)}" for k, v in d.items() if v is not None]
    print("{\n" + ",\n".join(rows) + "\n}")


def guard_output(out: str, force: bool, *sources: str):
    o = Path(out)
    for s in sources:
        if o.exists() and Path(s).exists() and o.samefile(s):
            raise EditError("Output is the same file as the input. Originals are never overwritten; pick a new name.")
    if o.exists() and not force:
        raise EditError(f"{o} already exists. Pick a new name, or pass --force if it is your own earlier draft.")
    o.parent.mkdir(parents=True, exist_ok=True)


def stats(img: Img) -> dict:
    s = min(1.0, 1600 / max(img.w, img.h))
    rgb = cv2.resize(img.rgb, None, fx=s, fy=s, interpolation=cv2.INTER_AREA) if s < 1 else img.rgb
    sel = np.ones(rgb.shape[:2], bool)
    if img.alpha is not None:
        al = cv2.resize(img.alpha, (rgb.shape[1], rgb.shape[0]), interpolation=cv2.INTER_AREA)
        sel = al > 0.9
        if not sel.any():
            return {}
    y, L = luma(rgb), lab(rgb)
    chroma = np.hypot(L[..., 1], L[..., 2])
    ok = sel & (L[..., 0] > 20) & (rgb.max(2) < 0.98)
    near = ok & (chroma <= np.percentile(chroma[ok], 30)) if ok.any() else ok
    c = centre_luma(img)
    lap = cv2.Laplacian(c, cv2.CV_32F)
    return {
        "brightness_mean": round(float(y[sel].mean() * 255)),
        "brightness_p5_p50_p95": [round(float(v) * 255) for v in np.percentile(y[sel], [5, 50, 95])],
        "clipped_black_pct": round(float((rgb.max(2)[sel] < 0.012).mean() * 100), 2),
        "clipped_white_pct": round(float((rgb.min(2)[sel] > 0.988).mean() * 100), 2),
        "chroma_mean": round(float(chroma[sel].mean()), 1),
        "cast_a_b": [round(float(L[..., i][near].mean()), 1) for i in (1, 2)] if near.any() else None,
        "sharpness": round(float(lap.var()), 1),
        "noise_sigma": round(noise_sigma(c), 1),
    }


def hints(s: dict) -> list[str]:
    out = []
    if not s:
        return out
    p5, p50, p95 = s["brightness_p5_p50_p95"]
    if p50 < 70:
        out.append("dark overall: try exposure +0.3..+0.8 or tone shadows=")
    if p50 > 190:
        out.append("very bright overall: may be intended (white background) or overexposed")
    if p95 - p5 < 110:
        out.append("flat contrast: try levels auto=0.3 or contrast 10..20")
    if s["clipped_white_pct"] > 2:
        out.append("blown whites: detail there is gone; highlights= can only dim it")
    if s.get("cast_a_b"):
        ca, cb = s["cast_a_b"]
        if abs(cb) > 5 or abs(ca) > 4:
            what = [w for w, t in ((("yellow/warm" if cb > 0 else "blue/cool"), abs(cb) > 5), (("magenta" if ca > 0 else "green"), abs(ca) > 4)) if t]
            out.append(f"possible {' + '.join(what)} cast: check a neutral object, then wb pick= or temp=/tint=")
    if s["noise_sigma"] > 4:
        out.append("visible noise: denoise before sharpening")
    return out


def cmd_info(a):
    p = Path(a.image)
    img = load(p)
    with Image.open(p) as im:
        fmt, mode, size = im.format, im.mode, im.size
        ex = im.getexif()
        ori, cam = ex.get(0x0112, 1), " ".join(str(ex.get(t, "")).strip("\x00 ") for t in (0x010F, 0x0110)).strip()
        gps = bool(ex.get_ifd(0x8825))
        frames = getattr(im, "n_frames", 1)
    name = None
    if img.icc:
        try:
            name = ImageCms.getProfileDescription(ImageCms.ImageCmsProfile(io.BytesIO(img.icc))).strip()
        except ImageCms.PyCMSError:
            name = "unreadable profile"
    s = stats(img)
    emit({
        "file": str(p), "format": fmt, "mode": mode, "bit_depth": img.depth, "kb": round(p.stat().st_size / 1024),
        "upright_size": [img.w, img.h], "stored_size": list(size) if list(size) != [img.w, img.h] else None,
        "exif_orientation": ori if ori != 1 else None, "megapixels": round(img.w * img.h / 1e6, 1),
        "has_transparency": img.alpha is not None, "color_profile": name or "none (assume sRGB)",
        "camera": cam or None, "gps_location_in_file": gps or None, "frames": frames if frames > 1 else None,
        "stats": s, "hints": hints(s),
    })


def cmd_view(a):
    img = load(a.image)
    x1, y1, x2, y2 = box_of(a.box, img.w, img.h) if a.box else (0, 0, img.w, img.h)
    rgb = img.rgb[y1:y2, x1:x2]
    if img.alpha is not None:
        # Checkerboard makes transparency and edge fringes visible.
        yy, xx = np.mgrid[0 : y2 - y1, 0 : x2 - x1]
        n = max(8, max(rgb.shape[:2]) // 60)
        chk = np.where(((yy // n + xx // n) % 2)[..., None], 0.55, 0.8).astype(np.float32)
        al = img.alpha[y1:y2, x1:x2, None]
        rgb = rgb * al + chk * (1 - al)
    s = a.max / max(rgb.shape[:2])
    s = min(s, 1.0) if not a.box else min(s, 8.0)
    out = cv2.resize(rgb, None, fx=s, fy=s, interpolation=cv2.INTER_AREA if s < 1 else cv2.INTER_NEAREST if s > 3 else cv2.INTER_CUBIC)
    im = to_pil(convert_to_srgb(Img(np.clip(out, 0, 1), icc=img.icc)))
    if a.grid:
        step = next(v for v in (5, 10, 20, 25, 50, 100, 200, 250, 500, 1000, 2000, 5000) if v * s >= 90 or v == 5000)
        d = ImageDraw.Draw(im, "RGBA")
        f = ImageFont.load_default(size=15)
        for axis, lo, hi in (("x", x1, x2), ("y", y1, y2)):
            for v in range((lo + step - 1) // step * step, hi, step):
                t = (v - lo) * s
                d.line([(t, 0), (t, im.height)] if axis == "x" else [(0, t), (im.width, t)], fill=(255, 255, 0, 110))
                pos = (t + 2, 1) if axis == "x" else (2, t + 1)
                d.rectangle(d.textbbox(pos, str(v), font=f), fill=(0, 0, 0, 190))
                d.text(pos, str(v), fill=(255, 255, 0, 255), font=f)
    guard_output(a.out, a.force, a.image)
    im.save(a.out, quality=92)
    emit({"view": a.out, "view_size": list(im.size), "shows_box": [x1, y1, x2, y2], "full_size": [img.w, img.h],
          "view_px_per_image_px": round(s, 4), "grid": "labels are full-resolution pixels" if a.grid else None})


def read_recipe(path: str) -> list[str]:
    p = Path(path)
    if not p.is_file():
        raise EditError(f"Recipe not found: {p}")
    return [s for s in (line.strip() for line in p.read_text().splitlines()) if s and not s.startswith("#")]


def all_ops(a) -> list[str]:
    ops = (read_recipe(a.recipe) if a.recipe else []) + (a.op or [])
    for o in ops:
        parse_op(o)  # fail before any work is done
    return ops


def save_args(a) -> dict:
    return dict(quality=a.quality, max_kb=a.max_kb, strip=a.strip, srgb=a.srgb, dpi=a.dpi)


def cmd_edit(a):
    ops = all_ops(a)
    guard_output(a.out, a.force, a.image)
    img = apply_ops(load(a.image), ops)
    res = save(img, a.out, **save_args(a))
    if a.save_recipe:
        Path(a.save_recipe).write_text("\n".join(ops) + "\n")
        res["recipe"] = a.save_recipe
    res["stats"] = stats(img)
    emit(res)


def cmd_batch(a):
    src, dst = Path(a.in_dir), Path(a.out_dir)
    if not src.is_dir():
        raise EditError(f"Not a folder: {src}")
    if dst.resolve() == src.resolve():
        raise EditError("The output folder must be different from the input folder")
    ops = all_ops(a)
    files = sorted(f for f in src.iterdir() if f.suffix.lower() in RASTER and not f.name.startswith("."))
    if not files:
        raise EditError(f"No images in {src}")
    targets: dict[Path, Path] = {}
    for f in files:
        t = dst / (f.stem + (f".{a.ext.lstrip('.')}" if a.ext else f.suffix.lower()))
        if t in targets:
            raise EditError(f"{f.name} and {targets[t].name} would both be written to {t.name}. Rename one or drop --ext.")
        targets[t] = f
    done, failed = [], {}
    for t, f in targets.items():
        try:
            guard_output(str(t), a.force, str(f))
            done.append(save(apply_ops(load(f), ops), t, **save_args(a)))
        except EditError as e:
            failed[f.name] = str(e)
    emit({"done": len(done), "failed": failed or None, "out_dir": str(dst), "largest_kb": max((d["kb"] for d in done), default=0)})
    if failed:
        sys.exit(1)


def cmd_compare(a):
    A, B = load(a.before), load(a.after)
    over = lambda i: i.rgb if i.alpha is None else i.rgb * i.alpha[..., None] + 0.7 * (1 - i.alpha[..., None])  # noqa: E731
    ra, rb = over(A), over(B)
    same = ra.shape == rb.shape
    rep: dict = {"before": [A.w, A.h], "after": [B.w, B.h]}
    diff = None
    if same:
        diff = np.abs(ra - rb).max(2)
        changed = diff > 8 / 255  # below this, JPEG re-encoding alone can explain it
        rep["changed_pct"] = round(float(changed.mean() * 100), 2)
        if a.mask:
            m = load_mask(a.mask, A.w, A.h) > 0.02
            out = ~m
            rep["changed_outside_mask_pct"] = round(float(changed[out].mean() * 100), 3) if out.any() else 0.0
            rep["mean_drift_outside_mask"] = round(float(diff[out].mean() * 255), 2) if out.any() else 0.0
    else:
        rep["note"] = "Sizes differ, so there is no pixel comparison"
        if a.mask:
            raise EditError("compare --mask needs both images at the same size")
    h = a.height
    fit = lambda r: to_u8(cv2.resize(r, (max(1, round(r.shape[1] * h / r.shape[0])), h), interpolation=cv2.INTER_AREA))  # noqa: E731
    panels, names = [fit(ra), fit(rb)], ["BEFORE", "AFTER"]
    if diff is not None and a.diff:
        panels.append(cv2.applyColorMap(fit(np.repeat(np.clip(diff * 4, 0, 1)[..., None], 3, 2))[..., 0], cv2.COLORMAP_INFERNO)[..., ::-1])
        names.append("DIFFERENCE x4")
    gap = np.full((h, 8, 3), 255, np.uint8)
    strip = [x for p in panels for x in (p, gap)][:-1]
    im = Image.fromarray(np.ascontiguousarray(np.hstack(strip)))
    d, x = ImageDraw.Draw(im), 0
    f = ImageFont.load_default(size=20)
    for p, n in zip(panels, names):
        d.rectangle(d.textbbox((x + 10, 8), n, font=f), fill=(0, 0, 0))
        d.text((x + 10, 8), n, fill=(255, 255, 255), font=f)
        x += p.shape[1] + 8
    guard_output(a.out, a.force, a.before, a.after)
    im.save(a.out, quality=90)
    emit({"compare": a.out, **rep})


def cmd_protect(a):
    """Keep the original pixels everywhere except inside the mask. Generative editors redraw the whole frame."""
    O, E = load(a.original), load(a.edited)
    m = load_mask(a.mask, O.w, O.h)
    if abs((E.w / E.h) / (O.w / O.h) - 1) > 0.02:
        raise EditError(
            f"Edited image is {E.w}x{E.h} but the original is {O.w}x{O.h}: different shape. "
            "Ask the generator for the original aspect ratio, or crop the edit to match first."
        )
    ed = resize_to(replace(E, alpha=None), O.w, O.h).rgb
    rep: dict = {}
    far = cv2.dilate(m, np.ones((15, 15), np.uint8)) < 0.02
    if a.align:
        s = min(1.0, 1000 / max(O.w, O.h))
        small = lambda v: cv2.resize(v, None, fx=s, fy=s, interpolation=cv2.INTER_AREA)  # noqa: E731
        M = np.eye(2, 3, dtype=np.float32)
        crit = (cv2.TERM_CRITERIA_EPS | cv2.TERM_CRITERIA_COUNT, 120, 1e-6)
        try:
            cc, M = cv2.findTransformECC(small(luma(O.rgb)), small(luma(ed)), M, cv2.MOTION_AFFINE, crit,
                                         (small(far.astype(np.float32)) > 0.5).astype(np.uint8) * 255, 5)
            M[:, 2] /= s
            ed = np.clip(cv2.warpAffine(ed, M, (O.w, O.h), flags=cv2.INTER_CUBIC | cv2.WARP_INVERSE_MAP, borderMode=cv2.BORDER_REPLICATE), 0, 1)
            rep["align_correlation"] = round(float(cc), 4)
        except cv2.error:
            rep["align"] = "failed, used the edit as it is"
    n = max(31, min(O.w, O.h) // 20) | 1
    ring = (cv2.dilate(m, np.ones((n, n), np.uint8)) > 0.02) & far
    if a.match and ring.sum() > 200:
        # Match colour on the untouched ring around the edit, so the patch sits in the same light.
        lo, le = lab(O.rgb), lab(ed)
        shift = np.median(lo[ring] - le[ring], 0)
        rep["color_shift_lab"] = [round(float(v), 1) for v in shift]
        if np.linalg.norm(shift) > 15:
            # Far beyond normal generator drift: correcting it would undo the requested change.
            rep["color_match"] = "skipped, the edit changed colour strongly even outside the mask; check the result"
        else:
            ed = unlab(le + shift)
    if ring.any():
        rep["seam_difference"] = round(float(np.abs(O.rgb[ring] - ed[ring]).mean() * 255), 1)
        if rep["seam_difference"] > 12:
            rep["warning"] = "The edit does not line up with the original around the mask. Try --align, a wider mask, or regenerate."
    # Feather inward only: everything outside the mask stays exactly the original.
    f = a.feather
    w = np.minimum(np.clip(gauss(cv2.erode(m, np.ones((int(f) * 2 + 1,) * 2, np.uint8)), f), 0, 1), m) if f > 0 else m
    guard_output(a.out, a.force, a.original, a.edited)
    out = replace(O, rgb=O.rgb * (1 - w[..., None]) + ed * w[..., None])
    emit({**save(out, a.out, **save_args(a)), **rep})


def cmd_ops(a):
    names = [a.name] if a.name else list(OPS)
    if a.name and a.name not in OPS:
        raise EditError(f"Unknown op '{a.name}'")
    group = None
    for n in names:
        o = OPS[n]
        if o["group"] != group and not a.name:
            group = o["group"]
            print(f"\n{group.upper()}")
        ps = " ".join(f"{k}={v!r}" if isinstance(v, str) else f"{k}={v:g}" for k, v in o["defaults"].items())
        print(f"  {n}  ({ps})" + (f"  bare value = {o['main']}" if o["main"] else "") + f"\n      {o['doc']}")
    print("\nAll ops except geometry also take: mask=file.png feather=px invert=1 strength=0-100")


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    sub = ap.add_subparsers(dest="cmd", required=True)

    def add(name, fn, *pos, out=False):
        p = sub.add_parser(name, formatter_class=argparse.RawDescriptionHelpFormatter)
        for x in pos:
            p.add_argument(x)
        p.set_defaults(fn=fn)
        if out:
            p.add_argument("--force", action="store_true", help="replace an existing output file")
        return p

    def savers(p):
        p.add_argument("--quality", type=int, default=92)
        p.add_argument("--max-kb", type=int, default=0, help="lower the quality until the file fits")
        p.add_argument("--strip", action="store_true", help="drop EXIF, including GPS location")
        p.add_argument("--srgb", action="store_true", help="convert to sRGB for web and marketplaces")
        p.add_argument("--dpi", type=int, default=0)

    def recipes(p):
        p.add_argument("--op", action="append", help='for example "exposure 0.4"; repeat in order')
        p.add_argument("--recipe", help="text file with one op per line; runs before --op")

    add("info", cmd_info, "image")
    p = add("view", cmd_view, "image", "out", out=True)
    p.add_argument("--box", help="zoom into x1,y1,x2,y2")
    p.add_argument("--grid", action="store_true", help="draw a grid labelled in full-resolution pixels")
    p.add_argument("--max", type=int, default=1400, help="longest side of the view")
    p = add("mask", cmd_mask, "image", "out", out=True)
    p.epilog = MASK_HELP
    for f in ("--add", "--sub", "--and"):
        p.add_argument(f, action=Ordered, dest="parts", metavar="SPEC")
    p.add_argument("--grow", type=int, default=0, help="px; negative shrinks")
    p.add_argument("--feather", type=float, default=0)
    p.add_argument("--invert", action="store_true")
    p = add("edit", cmd_edit, "image", "out", out=True)
    recipes(p), savers(p)
    p.add_argument("--save-recipe", help="write the ops to a text file for reuse")
    p = add("batch", cmd_batch, "in_dir", "out_dir", out=True)
    recipes(p), savers(p)
    p.add_argument("--ext", help="output type, for example webp")
    p = add("compare", cmd_compare, "before", "after", "out", out=True)
    p.add_argument("--mask", help="report changes outside this mask")
    p.add_argument("--diff", action="store_true", help="add a difference heat map")
    p.add_argument("--height", type=int, default=900)
    p = add("protect", cmd_protect, "original", "edited", "out", out=True)
    p.add_argument("--mask", required=True, help="white = take the edit")
    p.add_argument("--feather", type=float, default=4)
    p.add_argument("--align", action="store_true", help="undo small shifts or scaling in the edit")
    p.add_argument("--match", action="store_true", help="match colour around the mask")
    savers(p)
    p = sub.add_parser("ops")
    p.add_argument("name", nargs="?")
    p.set_defaults(fn=cmd_ops)

    a = ap.parse_args()
    try:
        a.fn(a)
    except EditError as e:
        print(f"error: {e}", file=sys.stderr)
        sys.exit(2)


if __name__ == "__main__":
    main()
````

### File: scripts/ai_fill.py

````python
# /// script
# requires-python = ">=3.10,<3.14"
# dependencies = [
#   "onnxruntime>=1.20",
#   "pillow>=11.3",
#   "pillow-heif>=0.21",
#   "numpy>=2",
#   "opencv-python-headless>=4.10,<5",
# ]
# ///
"""Remove an object and fill the hole with matching background, using LaMa on this computer.

  uv run ai_fill.py photo.jpg out.png --mask object.png [--grow 8] [--download]

White in the mask = remove. Cover the whole object, its shadow and its reflection.
Pixels outside the (grown) mask stay exactly as they were. Nothing is uploaded.
"""

import argparse
import hashlib
import json
import sys
import urllib.request
from pathlib import Path

import cv2
import numpy as np

sys.path.insert(0, str(Path(__file__).resolve().parent))
from imgedit import EditError, gauss, guard_output, load, load_mask, replace, save  # noqa: E402

# Pinned to one commit and checked by hash, so the file cannot change silently.
URL = "https://huggingface.co/Carve/LaMa-ONNX/resolve/c3c0c9e468934d62e79c329e35d82dd09ff8c444/lama_fp32.onnx"
SHA256 = "1faef5301d78db7dda502fe59966957ec4b79dd64e16f03ed96913c7a4eb68d6"
MODEL = Path.home() / ".cache" / "pro-image-editor" / "lama_fp32.onnx"
SIDE = 512  # the model's fixed input size


def get_model(allow: bool) -> Path:
    if MODEL.is_file():
        return MODEL
    if not allow:
        raise EditError(
            "The LaMa model is not on this computer yet (lama_fp32.onnx, 208 MB, Apache-2.0, "
            "from huggingface.co/Carve/LaMa-ONNX). Ask the user, then run again with --download."
        )
    MODEL.parent.mkdir(parents=True, exist_ok=True)
    tmp = MODEL.with_suffix(".part")
    h = hashlib.sha256()
    print("Downloading LaMa (208 MB)...", file=sys.stderr)
    try:
        with urllib.request.urlopen(URL, timeout=60) as r, open(tmp, "wb") as f:
            while chunk := r.read(1 << 20):
                h.update(chunk)
                f.write(chunk)
    except OSError as e:
        tmp.unlink(missing_ok=True)
        raise EditError(f"Download failed: {e}") from e
    if h.hexdigest() != SHA256:
        tmp.unlink()
        raise EditError("The downloaded model does not match its known checksum, so it was deleted")
    tmp.replace(MODEL)
    return MODEL


def fill_region(sess, rgb: np.ndarray, hole: np.ndarray) -> np.ndarray:
    """Fill one hole. Works on a square crop with context, because the model only sees 512x512."""
    H, W = hole.shape
    ys, xs = np.nonzero(hole)
    x1, x2, y1, y2 = xs.min(), xs.max() + 1, ys.min(), ys.max() + 1
    side = int(min(max(SIDE, max(x2 - x1, y2 - y1) * 2.2), max(H, W)))
    cx, cy = (x1 + x2) // 2, (y1 + y2) // 2
    cw, ch = min(side, W), min(side, H)
    l, t = int(np.clip(cx - cw // 2, 0, W - cw)), int(np.clip(cy - ch // 2, 0, H - ch))
    crop, hm = rgb[t : t + ch, l : l + cw], hole[t : t + ch, l : l + cw]
    s = SIDE / max(cw, ch)
    nw, nh = max(1, round(cw * s)), max(1, round(ch * s))
    interp = cv2.INTER_AREA if s < 1 else cv2.INTER_CUBIC
    small = np.clip(cv2.resize(crop, (nw, nh), interpolation=interp), 0, 1)
    sm = (cv2.resize(hm.astype(np.float32), (nw, nh), interpolation=cv2.INTER_LINEAR) > 0.01).astype(np.float32)
    pad = (0, SIDE - nh, 0, SIDE - nw)
    small, sm = cv2.copyMakeBorder(small, *pad, cv2.BORDER_REFLECT), cv2.copyMakeBorder(sm, *pad, cv2.BORDER_CONSTANT)
    names = [i.name for i in sess.get_inputs()]
    feed = {names[0]: small.transpose(2, 0, 1)[None].astype(np.float32), names[1]: sm[None, None].astype(np.float32)}
    out = np.asarray(sess.run(None, feed)[0][0], np.float32).transpose(1, 2, 0)
    if out.max() > 2:  # this export returns 0-255
        out = out / 255
    out = np.clip(cv2.resize(out[:nh, :nw], (cw, ch), interpolation=cv2.INTER_CUBIC), 0, 1)
    # Grain from the surroundings hides the smoother, upscaled patch.
    ring = (cv2.dilate(hm.astype(np.uint8), np.ones((41, 41), np.uint8)) > 0) & ~hm
    if ring.any():
        real = np.median(np.abs(crop - gauss(crop, 1.5))[ring], 0)
        made = np.median(np.abs(out - gauss(out, 1.5))[hm], 0)
        sd = np.sqrt(np.clip(real**2 - made**2, 0, None)) * 1.48
        out = out + np.random.default_rng(0).normal(0, 1, hm.shape)[..., None].astype(np.float32) * sd
    res = rgb.copy()
    w = np.clip(gauss(hm.astype(np.float32), 1.5) * hm * 2, 0, 1)[..., None]  # blend inside the hole only
    res[t : t + ch, l : l + cw] = np.clip(crop * (1 - w) + out * w, 0, 1)
    return res


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("image")
    ap.add_argument("out")
    ap.add_argument("--mask", required=True, help="white = remove")
    ap.add_argument("--grow", type=int, default=0, help="px added around the mask (default: 1%% of the short side)")
    ap.add_argument("--download", action="store_true", help="allow the model download, after the user agreed")
    ap.add_argument("--force", action="store_true", help="replace an existing output")
    ap.add_argument("--quality", type=int, default=95)
    a = ap.parse_args()
    try:
        img = load(a.image)
        guard_output(a.out, a.force, a.image)
        m = load_mask(a.mask, img.w, img.h) > 0.3
        if not m.any():
            raise EditError("The mask is empty")
        if m.mean() > 0.5:
            raise EditError("The mask covers more than half the image. LaMa needs background to copy from; check for an inverted mask.")
        model = get_model(a.download)
        import onnxruntime as ort

        sess = ort.InferenceSession(str(model), providers=["CPUExecutionProvider"])
        g = (a.grow or max(4, min(img.w, img.h) // 100)) * 2 + 1
        hole = cv2.dilate(m.astype(np.uint8), cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (g, g)))
        # Separate objects are filled one by one, so each gets the full model resolution.
        n, labels = cv2.connectedComponents(cv2.dilate(hole, np.ones((25, 25), np.uint8)))
        rgb = img.rgb
        for i in range(1, n):
            part = (labels == i) & (hole > 0)
            rgb = fill_region(sess, rgb, part)
        print(json.dumps({**save(replace(img, rgb=rgb), a.out, quality=a.quality), "regions_filled": n - 1}))
    except EditError as e:
        print(f"error: {e}", file=sys.stderr)
        sys.exit(2)


if __name__ == "__main__":
    main()
````

### File: scripts/ai_mask.py

````python
# /// script
# requires-python = ">=3.10,<3.14"
# dependencies = ["rembg[cpu]>=2.0.90,<3", "pillow-heif>=0.21"]
# ///
"""Subject mask from a local segmentation model (rembg). Any platform, nothing is uploaded.

  uv run ai_mask.py photo.jpg mask.png [--model isnet-general-use] [--matte] [--download]

White = subject. Use the mask with imgedit.py. Without --download it never fetches a model:
it prints the name, size and licence, so the user can be asked first.
"""

import argparse
import json
import sys
from pathlib import Path

import numpy as np
from PIL import Image, ImageOps
from pillow_heif import register_heif_opener

register_heif_opener()

# Weights licensed for commercial use only. rembg's own default, bria-rmbg, is CC BY-NC, so it is left out.
MODELS = {
    "isnet-general-use": ("179 MB", "Apache-2.0", "default: products, animals, people"),
    "birefnet-general": ("973 MB", "MIT", "finest edges; needs about 8 GB of free memory"),
    "birefnet-portrait": ("about 970 MB", "MIT", "hair; needs about 8 GB of free memory"),
    "isnet-anime": ("about 170 MB", "see project", "drawn characters"),
}
MATTE_SIZE = "about 110 MB"


def fail(msg: str):
    print(f"error: {msg}", file=sys.stderr)
    sys.exit(2)


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("image")
    ap.add_argument("out")
    ap.add_argument("--model", default="isnet-general-use", choices=MODELS)
    ap.add_argument("--matte", action="store_true", help="refine hair and fur with ViTMatte (slower)")
    ap.add_argument("--download", action="store_true", help="allow the model download, after the user agreed")
    ap.add_argument("--force", action="store_true", help="replace an existing mask")
    a = ap.parse_args()

    src, out = Path(a.image), Path(a.out)
    if not src.is_file():
        fail(f"File not found: {src}")
    if out.suffix.lower() != ".png":
        fail("Write the mask as .png. JPEG would blur its edges.")
    if out.exists() and not a.force:
        fail(f"{out} already exists. Pick a new name or pass --force.")

    from rembg import new_session, remove
    from rembg.sessions import sessions_class

    cls = next((c for c in sessions_class if c.name() == a.model), None)
    if cls is None:
        fail(f"This rembg version has no model {a.model}")
    need = []
    if cls.resolve_existing(f"{a.model}.onnx") is None:
        size, lic, _ = MODELS[a.model]
        need.append(f"{a.model} ({size}, {lic}, from github.com/danielgatis/rembg)")
    if a.matte and not any(Path(cls.rembg_home()).rglob("*vitmatte*")):
        need.append(f"ViTMatte ({MATTE_SIZE}, from the rembg project)")
    if need and not a.download:
        fail("A model is not on this computer yet: " + "; ".join(need) + ". Ask the user, then run again with --download.")

    im = ImageOps.exif_transpose(Image.open(src)).convert("RGB")
    mask = remove(im, session=new_session(a.model), only_mask=not a.matte, vitmatte=a.matte)
    mask = mask.getchannel("A") if mask.mode == "RGBA" else mask.convert("L")
    out.parent.mkdir(parents=True, exist_ok=True)
    mask.save(out)
    cover = float(np.asarray(mask).mean() / 255 * 100)
    res = {"mask": str(out), "size": list(mask.size), "coverage_pct": round(cover, 1), "model": a.model}
    if not 1 < cover < 97:
        res["warning"] = "The mask is nearly empty or full, so the subject was probably not found"
    print(json.dumps(res))


if __name__ == "__main__":
    main()
````

### File: scripts/subject_mask.swift

````swift
// Full-resolution subject mask with Apple Vision. Runs on device; nothing is uploaded or downloaded.
// Usage: subject_mask in.png out.png [instance, 0 = all] [subject|person]
// imgedit.py compiles and calls this. The input must already be upright.
import CoreImage
import Foundation
import ImageIO
import UniformTypeIdentifiers
import Vision

func fail(_ message: String) -> Never {
    FileHandle.standardError.write((message + "\n").data(using: .utf8)!)
    exit(1)
}

let args = CommandLine.arguments
guard args.count >= 3 else { fail("usage: subject_mask in out [instance] [subject|person]") }
let wanted = args.count > 3 ? Int(args[3]) ?? 0 : 0
let kind = args.count > 4 ? args[4] : "subject"

guard let source = CGImageSourceCreateWithURL(URL(fileURLWithPath: args[1]) as CFURL, nil),
    let image = CGImageSourceCreateImageAtIndex(source, 0, nil)
else { fail("Cannot read \(args[1])") }

let handler = VNImageRequestHandler(cgImage: image, orientation: .up)
let observation: VNInstanceMaskObservation?
do {
    if kind == "person" {
        let request = VNGeneratePersonInstanceMaskRequest()
        try handler.perform([request])
        observation = request.results?.first
    } else {
        let request = VNGenerateForegroundInstanceMaskRequest()
        try handler.perform([request])
        observation = request.results?.first
    }
} catch { fail("Apple Vision failed: \(error.localizedDescription)") }

guard let found = observation, !found.allInstances.isEmpty else {
    fail("Apple Vision found no \(kind). Use a grab, poly or ai_mask.py mask instead.")
}
let all = found.allInstances
if wanted != 0 && !all.contains(wanted) {
    fail("There is no instance \(wanted). Found: \(all.map(String.init).joined(separator: ", "))")
}

do {
    let buffer = try found.generateScaledMaskForImage(
        forInstances: wanted == 0 ? all : IndexSet(integer: wanted), from: handler)
    let mask = CIImage(cvPixelBuffer: buffer)
    // No colour management: mask values must be written exactly as they are.
    let context = CIContext(options: [.workingColorSpace: NSNull(), .outputColorSpace: NSNull()])
    guard let gray = CGColorSpace(name: CGColorSpace.linearGray),
        let out = context.createCGImage(mask, from: mask.extent, format: .L8, colorSpace: gray),
        let dest = CGImageDestinationCreateWithURL(
            URL(fileURLWithPath: args[2]) as CFURL, UTType.png.identifier as CFString, 1, nil)
    else { fail("Could not write the mask") }
    CGImageDestinationAddImage(dest, out, nil)
    guard CGImageDestinationFinalize(dest) else { fail("Could not write \(args[2])") }
    print("Apple Vision: \(all.count) \(kind) instance(s)")
} catch { fail("Could not build the mask: \(error.localizedDescription)") }
````
