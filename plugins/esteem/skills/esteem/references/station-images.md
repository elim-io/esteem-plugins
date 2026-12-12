# Station: an image, a picture edit

Every rule of the spend gate (`references/generate.md`) holds here: an image runs without asking, its price named in
one line. Each run names its project (`--project <#handle>`, or the pulled project folder it runs in) and carries
`--yes`.

- `esteem station gen "<prompt>" -m <model> -n <count> --project <#handle> --yes -o <dir>`: the draft; the files in `-o`, one
  line of cost. `--final` the final; `--ref <file>` draws from a picture; `-f svg|gif|jpeg|webp`, `--transparent`.
- `esteem station edit "<change>" --image <file> --project <#handle> --yes -o <dir>`: an edit of local pictures (`--image`
  repeatable); `--mask <png>` (its transparent part is edited), or marks on the first image ([marks] below).
- `esteem station batch prompts.csv --concurrency 4 --project <#handle> --yes -o out/`: a row a request (columns `prompt`,
  `model`, `size`, `quality`, `n`), one lease a model; a failed row is exit 3.
- `esteem station cost -m <model> -q <quality> -s <size> -n <count> --final --project <#handle>`: what the request's lease
  would hold, free; `--max-cost <USD>` on a paid command stops it above that (exit 6, nothing spent).

```toml
[lane]  # draft by default, final on purpose; images never stop on their own price
draft = "no flag: the draft - sunburst/flare `high` at 2160x1216, seedream at most 2.6 Mpx, banana 2K, kling-image 2K; for ideas, layouts, storyboard frames, first frames of a clip, anything the person will pick from"
final = "`--final`: sunburst/flare `xhigh` at 2864x1616, seedream 4.62 Mpx, banana 2K, kling-image 4K; when the image is the deliverable: a client deck, a site, print, \"final\", \"high quality\", or the person picked a draft"
flow = "drafts first (2-4 variants, `-n 4` or two models), the person picks, then one final of the pick; do not jump to `--final` for an exploration"
judge = "judge a draft on composition, light, layout and room for text; not on spelling, faces or texture"
override = "`-s` and `-q` win over the lane; `-q xhigh`/`max`/`auto`, seedream above 2.6 Mpx or banana 4K count as a final; `-q low`/`medium` at 1536x1024 is the cheapest sketch"
line = "every run prints `draft|final, N x $X = $Y (model, quality, size)`: repeat the price to the person, do not ask before running"
fix = "wrong structure: regenerate; one wrong region: `edit`; only soft pixels: a final or an upscale"
marks = "several precise changes on one image: marks, [marks] below"
cast = "a person who will be animated by seedance: seedream from text only, no `--ref`, no edit afterwards (`references/station-video-production.md`)"

[price]  # the engine's prices of 2026-11-05 (GPT-Image-2.6), what a run holds; `esteem station cost` is the price today, the cost a run prints afterwards is the truth
sunburst = "draft $0.060; `--final` $0.166; `-n 4` drafts $0.24; `-q low` 1536x1024 $0.020, `-q medium` $0.034 (`low` is a third of the draft, so drafts stay at `high`); `-q max` 3840x2160 $0.57"
flare = "the same prices as sunburst"
svg = "`--format svg` (1024x1024 `low` by default) $0.034: the reference picture $0.025 plus the author model that writes the SVG $0.009; billed about $0.033"
gif = "`--format gif` (8 frames of 512x512 `low` by default) holds $0.025, billed about $0.017; 2 to 8 frames cost the same, 9 hold $0.044"
seedream = "draft (`-s 1K` or `1.5K`, or pixels of at most 2.6 Mpx: 1152x2048 for 9:16, 2048x1152 for 16:9) $0.020; 1216x2160 or 2560x1440 is already a final; `--final`, and `-s 2K` too (4.62 Mpx) $0.035; each reference of an edit $0.008 more"
banana = "banana (Nano Banana 3): 1K $0.034; draft and `--final` (2K) $0.050-0.058; 4K $0.113; `-s 8K` $0.34 (plus 10-25% thinking tokens); banana-2.1 the same up to 4K"
banana_pro = "2K $0.134"
kling_image = "kling-image: draft 2K $0.063 (16:9 came out 2720x1536), `--final` 4K $0.094 (5440x3072), `-s 8K` $0.157; each reference of an edit $0.003 once a call, whatever `-n`; PNG only; checked live 2026-11-23 (bills equal to these)"
edit = "a flare or sunburst edit adds each input picture's tokens, one per 32x32 patch up to 1536 a picture: a 1024x1024 photo about $0.01 more (`esteem station cost --input 1024x1024 --project <#handle>` prices it); a markup layer adds nothing"
max = "`-q max` and 4K only for a final someone will look at full size; several drafts cost less than one `max`"

[which]  # Abdugafur's review of every frame of the 2026-10-14 comparison (`references/station-models.md`): it wins over any metric
choice = "read `references/station-models.md` before any non-trivial job; choose between seedream, sunburst and banana; banana-pro and flare lost almost everywhere: only when the user names them; flare never with people; kling-image (Kling Image 4.0) is not in that review: only when the user names it or asks for 8K, and only where `esteem station models image` shows a key for it (it needs a Kling key); banana is Nano Banana 3 since 2026-12-09 (Abdugafur: better than the 2.1 of that review; `banana-3` is its old name)"
default = "without `-m`: sunburst to generate, seedream to edit (sunburst with `--mask` or marks)"
unsure = "unsure between two: run both drafts (seedream $0.020, sunburst $0.06) and show both"

[task]  # first / second / do not use
photo_edit = "edit a real photo, especially with people (extend the frame, upscale, new background): seedream; sunburst (no faces in focus); not flare, banana, banana-pro"
small_edit = "small edit of an interior or object (colour, one thing): seedream; banana-pro (keeps the view, shifts materials); not flare, sunburst"
interior = "interior from scratch: seedream; sunburst; not flare"
exterior = "exterior, street, facade from scratch: sunburst (from afar only); not seedream, banana, banana-pro"
product_room = "product in a room: seedream; banana; not flare, banana-pro"
product_text = "product with text on it (label, pack): sunburst; banana; not flare"
poster = "text in the image, RU or EN: sunburst; banana; not banana-pro"
logo = "logo, mark: sunburst; seedream (best symbol, weak type); not banana; as a file that scales: sunburst `--format svg` ([formats])"
vector = "flat vector illustration: sunburst; banana; not banana-pro; as real vectors: sunburst `--format svg`"
light = "light, abstraction, hero backgrounds: seedream (fight the grain); sunburst; not banana-pro, flare"
brandmark = "the brand's own mark inside a picture: generate without it, composite the vector in code or Figma; never ask a model to redraw it"
transparent = "transparent background: `--transparent` on sunburst, flare, seedream and banana (an RGBA png); banana-pro cannot"
portrait = "portrait, close-up of a person: banana; seedream (ask for imperfect skin); not flare, banana-pro"
people = "a scene with several people: banana or seedream (run both); sunburst; not flare"
style = "in the style of a picture: `--ref style.png -n 4` gives the variants and one contact sheet `<lease>-sheet.png`; prompt and model in `references/station-models.md` [style_reference]"
scan = "a photo of a paper document whose words or numbers matter (medical, legal, financial, IDs): no model at all - every model redraws the page and retypes it plausibly wrong (on 2026-10-23 flare changed a surname, a date and a unit, banana two words); straighten the photo with an image tool, never a generator"

[decides]
seedream = "changes the source least: faces, materials, the view through the window, the camera and its depth of field stay; weak: lettering in an edited photo, thin type, grain on abstractions, the slowest (about 2 min), no facades from scratch"
sunburst = "the best from scratch: composition, sky, typography, bokeh, detail; weak on edits: ruins the background, redraws faces, invents lettering, overdoes light and breaks scale (state sizes and light precisely)"
banana = "the best close-up portrait, simple product shots, clean text; elsewhere AI-painted, cheap type, cut-out backgrounds on edits"

[prompt]
english = "prompts in English; text that must appear in the image stays in its own language, quoted, one line per element"
edit = "every edit: name only the change and \"keep everything else exactly as in the photo\"; then compare with the source at full size (faces, windows, floor, lettering)"
people = "on a photo of real people, first ask for the full-resolution original: a crop beats any generation"
scale = "describe scale (\"a box about 40 cm, small next to the sofa\") and light (\"soft evening light\") exactly; sunburst exaggerates what is vague"
vector = "flat vector: \"flat vector, solid fills, no grain, no noise, no texture, no gradients\""
text = "check every character of generated text; banana-pro broke a \"3\""
complexity = "flare and sunburst plan the picture by `--complexity low|medium|high` (free; gen defaults to the API's high, edit to low): an edit that moves or adds several things, or a poster dense with text, takes `--complexity high`; a small edit stays low"

[marks]  # several precise changes on one picture, flare and sunburst
when = "two or more changes at places of one picture, or one change whose place words cannot pin (\"the second cup from the left\"); one change of the whole (a colour grade, a new background) is a plain edit"
syntax = "`--mark \"<shape> <numbers>[: <note>]\"`, up to 20: `box x,y,w,h`, `circle cx,cy,r`, `arrow x1,y1,x2,y2` (tail to head: \"move this there\"), `point x,y`; numbers are pixels of the picture as shown (EXIF-upright) or `N%` (x and w of the width, y and h of the height, r of the shorter side), so a downscaled view is enough; `--marks marks.txt` takes one per line"
look = "1. Read the picture and write each change as a place in percent: the vase about 27% across and 54% down, the bench a box from 32%,69% of 34% by 20%, the ceiling over the bed"
check = "2. Free dry run (nothing asked or spent, so no project and no `--yes`): `esteem station edit --image room.jpg --show-marks --mark \"circle 27%,54%,7%: replace the vase with a brass table lamp\" --mark \"box 32%,69%,34%,20%: make the bench green velvet\" --mark \"arrow 60%,14%,50%,5%: hang a round paper pendant light at the arrow's head\"`: it writes room-marks.png"
fix = "3. Read room-marks.png: every outline sits on its thing and its number reads; move what is off and repeat 2"
run = "4. The same line with `--project <#handle> --yes` in place of `--show-marks`: the notes become the prompt (a prompt of your own only for what applies to the whole picture); it prints the price and writes `<lease>-marks.png` beside the result"
judge = "5. Read the result beside the source: each marked change made, nothing unmarked moved, no outline or number left; a miss is one mark's note made more exact, not a new prompt"
model = "sunburst, the default with marks: flare dropped an unmarked lamp in every test (2026-11-05); seedream and banana take no marks"
mask = "marks or `--mask`, never both: a mask erases a region for the model to repaint, marks point at things and say what to do; `--markup <png>` is a markup layer drawn elsewhere"

[formats]  # `--format svg|gif`, flare and sunburst only, generation only; sunburst by default
svg = "a logo, an icon or a flat illustration that must scale or be edited as shapes: `esteem station gen \"flat vector pear icon, two colours, solid fills\" --format svg -o assets/ --project <#handle> --yes`; the model draws a reference picture and a second model traces it as SVG, so simple flat subjects work and a photo does not; one per call; the file is checked (no script) before it is written"
gif = "a short loop for a site, a chat or a post: `esteem station gen \"a paper plane loops over a desk, the same desk every frame\" --format gif -o out/ --project <#handle> --yes`: 8 frames of 512x512 at 200 ms by default; `--frames 2-16`, `--frame-ms 20-2000`, `-s` one frame (sides multiples of 16); the frames lie on one sheet, so 2 to 8 cost the same and a bigger frame or more frames can exceed it (the refusal names the largest frame that fits)"
gif_figma = "the Figma canvas shows only a GIF's first frame: hand the .gif itself over"
gif_vs_video = "camera motion, real physics, sound or more than 16 frames: video (`references/station-video.md`); a GIF is a few frames in 256 colours"
```

## Flags

What each takes: `esteem <command> --schema`.

<!-- flags: written by cargo run --example skill, never by hand -->
- `esteem station gen image`: `--prompt-file`, `--ref`, `--no-sheet`, `--model` (`-m`), `--size` (`-s`), `--quality` (`-q`), `--draft`, `--final`, `--phase`, `--count` (`-n`), `--format` (`-f`), `--frames`, `--frame-ms`, `--compression`, `--background`, `--transparent`, `--moderation`, `--complexity`, `--partials`, `--out` (`-o`), `--open`, `--project`, `--approval`, `--json`, `--yes` (`-y`), `--max-cost`, `--dry-run`
- `esteem station edit image`: `--prompt-file`, `--image`, `--mask`, `--mark`, `--marks`, `--markup`, `--show-marks`, `--model` (`-m`), `--size` (`-s`), `--quality` (`-q`), `--draft`, `--final`, `--phase`, `--count` (`-n`), `--format` (`-f`), `--frames`, `--frame-ms`, `--compression`, `--background`, `--transparent`, `--moderation`, `--complexity`, `--partials`, `--out` (`-o`), `--open`, `--project`, `--approval`, `--json`, `--yes` (`-y`), `--max-cost`, `--dry-run`
- `esteem station batch`: `--column`, `--concurrency`, `--model` (`-m`), `--size` (`-s`), `--quality` (`-q`), `--draft`, `--final`, `--phase`, `--count` (`-n`), `--format` (`-f`), `--frames`, `--frame-ms`, `--compression`, `--background`, `--transparent`, `--moderation`, `--complexity`, `--partials`, `--out` (`-o`), `--open`, `--project`, `--approval`, `--json`, `--yes` (`-y`), `--max-cost`, `--dry-run`
- `esteem station cost`: `--model` (`-m`), `--quality` (`-q`), `--size` (`-s`), `--count` (`-n`), `--seconds`, `--ratio`, `--no-audio`, `--input-seconds`, `--reference`, `--ref-seconds`, `--hdr`, `--final`, `--format` (`-f`), `--frames`, `--input`, `--project`, `--json`
<!-- /flags -->
