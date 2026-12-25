# Station: the models

What may run and what it costs is the registry's, asked, never remembered:

- `esteem station models [image|video|speech|sound|music|transcription|audio]`: what may run, its provider, whose key your run
  uses (yours, your team's, the organisation's, none) and its price.
- `esteem station models <words> --limit <N>`: every word must match the key, an alias, the medium, the provider
  or the note; each hit a line with its price and the command that runs it; deprecated last.
- `esteem station models <model>`: what that model takes - its inputs with what each takes, the valid combinations,
  the price, two examples; `--json` the card whole with its `schema`, `hints` and caps.
- `esteem station usage --month <YYYY-MM> --by model|project|team|person|kind|key|day`: the month's spend through your
  sight (your own, your team's as a lead, everyone's as an admin).
- A request's own price: its run with `--estimate` (`references/station-images.md`, `references/station-video.md`).
- What ran: `esteem station jobs`.

Which image model for which job is below: a person's review of every frame, which the registry does not hold.
Video models: `references/station-video.md` [flags] model; speech, sound, music and transcription:
`references/generate.md` [voice], [music].

```toml
[source]  # the image models: what each does well
review = "Abdugafur's review of every frame of the 2026-10-14 comparison: 12 tasks and the elim.io hero, each on five models"
frames = "the frames and the comparison's README: ELIM's archive of the old platform repository, `research/model-comparison/`"
rank = "this review outranks the metrics and my own notes in the comparison's README: where they disagree, this file is right"
lang = "his verdicts below are an English translation of the Russian original (translated 2026-10-22)"

[settings]  # do not go below these: quality was checked only at them
rule = "a final does not go below `min` in [model.*]: quality was checked only at it; a draft is below it on purpose (to judge the idea, not the pixels)"
default = "without `size=` and `quality=` a run makes the draft: OpenAI `high` at about 2.61 Mpx (2160x1216), Seedream at most 2.6 Mpx, banana 2K; `phase=final` makes the final at about 1612p (16:9; an edit keeps the source's shape) and `xhigh` on OpenAI; set explicitly only what differs"
openai = "an OpenAI size is WxH with sides that are multiples of 16"
seedream = "Seedream takes `1K/1.5K/2K` or WxH up to 8.29 Mpx (3840x2160, the $0.079 tier above 4.62 Mpx)"
gemini = "Gemini takes `1K/2K/4K` (banana `8K` too) or a WxH, which it reduces to the nearest ratio"
kling = "kling-image takes `2K/4K/8K` or a WxH, which goes as Kling's nearest of eight ratios and the nearest tier"
draft = "`quality=low` and `medium` only for a draft nobody will see; an SVG or a GIF defaults to `low` (`medium` with `phase=final`): its picture is a reference to trace or a few small frames"
ex_default = "`esteem station run sunburst \"...\" --project <#handle> --yes`: the draft, 2160x1216, high; with `phase=final` 2864x1616, xhigh"
ex_vertical = "`esteem station run sunburst \"...\" size=1616x2864 quality=max -o assets/ --project <#handle> --yes`: a vertical final"
ex_edit = "`esteem station run seedream \"...\" image=photo.jpg phase=final --project <#handle> --yes`: the source's shape, ~4.6 Mpx"
ex_banana = "`esteem station run banana \"...\" size=4K --project <#handle> --yes`"

[model.sunburst]  # `esteem station run sunburst`
vendor = "OpenAI gpt-image-2.6 Sunburst (`gpt-image-2.6-sunburst`)"
status = "main for generation from scratch"
draft = "`high` 2160x1216 (the default, $0.06)"
min = "2560x1440 (16:9), 1440x2560 (9:16)"
recommended = "2864x1616 (the final's default, $0.166)"
effort = "`quality=xhigh` (the final's default), not below `high` (the draft's); `max` for a final"
extras = "GPT-Image-2.6's: `complexity=`, marks (`mark=`, `markup=`; the model for them), `format=svg|gif` (`references/station-images.md` [marks], [formats])"

[model.seedream]  # `esteem station run seedream`
vendor = "ByteDance Seedream 5.5 (`dola-seedream-5-5-261028`)"
status = "main for photo edits"
draft = "at most 2.6 Mpx (2149x1209, the default, $0.020)"
min = "2560x1440"
recommended = "2867x1612, its maximum (4.62 Mpx, the final's default, $0.035)"
references = "each reference picture of an edit costs $0.008 more, the first too"
transparent = "`background=transparent` (png) from text or from up to 10 references"
effort = "no `quality` input, always `auto`"

[model.banana]  # `esteem station run banana`
vendor = "Google Nano Banana 3 (`gemini-nano-banana-3`, 2026-12-08), the latest version; Nano Banana 2.1 before it, now `banana-2.1`; `banana-3` and `banana:latest` are this model too"
status = "third: portrait, simple product, text; Abdugafur, 2026-12-09: 3 is better than 2.1, the model of the 2026-10-14 review"
draft = "`2K` (the default, $0.050-0.058; 16:9 = 2720x1530), `1K` for a sketch"
min = "`2K` (the final's default)"
recommended = "`4K` ($0.113; 16:9 = 5440x3060) for print or full-size viewing; `8K` ($0.34; 16:9 = 10880x6120, a 27 MB JPEG) only when asked"
transparent = "`background=transparent` gives an RGBA png; `format=png` an opaque png; jpeg otherwise"
effort = "no `quality` input, always `auto`"

[model."banana-2.1"]  # `esteem station run banana-2.1` (or banana:2.1)
vendor = "Google Nano Banana 2.1 (`gemini-nano-banana-2.1`), banana's previous version, kept by name"
status = "only when asked for 2.1 or its look; the 2026-10-14 review's banana verdicts are this model's"
draft = "`2K` (the default), `1K` for a sketch; banana's price"
recommended = "`4K` at most; no 8K, no `background=transparent`, JPEG only"
effort = "no `quality` input, always `auto`"

[model.banana-pro]  # `esteem station run banana-pro`
vendor = "Google Nano Banana Pro (`gemini-3-pro-image`)"
status = "not recommended"
min = "`2K`"
recommended = "`4K`"
effort = "no `quality` input, always `auto`"

[model.kling-image]  # `esteem station run kling-image`
vendor = "Kling Image 4.0 (KlingAI, `/image-generation/kling-4.0`; our id `kling-image-4.0`)"
status = "not in the 2026-10-14 review: no verdict on its quality; only by name, or for 8K, which no other model makes"
draft = "`2K` (the default, $0.063; 16:9 = 2720x1536)"
min = "unknown: not reviewed"
recommended = "`4K` (the final's default, $0.094; 16:9 = 5440x3072); `8K` ($0.157) only when asked"
references = "up to 10 (.png or .jpg, 300 px a side or more, 2:5 to 5:2), each $0.003 once a call; Kling has no image Flash model"
effort = "no `quality` input, always `auto`; PNG only; runs only on a Kling key (`esteem station models image` says whose key a run would use, or none)"

[model.flare]  # `esteem station run flare`
vendor = "OpenAI gpt-image-2.6 Flare (`gpt-image-2.6-flare`)"
status = "not recommended, never for people"
min = "2560x1440"
recommended = "2864x1616"
effort = "`quality=` not below `high`"
extras = "the same as sunburst's; on marks it changed unmarked things in every test: sunburst for them"

[overall]
choice = "the choice is between seedream, sunburst and banana; banana-pro and flare were liked almost nowhere and lose at everything: take them only when asked for by name"
seedream = "liked most; edits a real photo better than the rest: changes the source least (faces, materials, the background through the window, the camera)"
sunburst = "better in places at generating from scratch: composition, sky, typography, bokeh, detail; on edits it spoils the background and redraws faces"
banana = "third: good frames (a close-up portrait, the best of all; a simple product; text) but not a universal model; better than banana-pro everywhere"

[photo_edit]  # editing a real photo, especially with people (edit-pinely-hall, edit-pinely-bg)
seedream = "the leader: faces the closest to the source and of good quality; natural background blur; the camera stands as in the source; no big flaws in the background"
seedream_minus = "zoomed in it has fewer pixels than sunburst and adds almost no detail; it carries lettering over badly (on a T-shirt, on a screen in the back): retouch or remove it, check every lettering in the frame"
sunburst = "the most detailed, the most interesting new background, good focus and bokeh; but it redraws and retouches faces (from afar you can tell it is another person), blurs the back rows of people until they are ugly and invents lettering the source did not have; the lettering on the front of a T-shirt it renders correctly"
banana = "fewer flaws on faces than sunburst, but AI grain shows; the camera is set badly: the background is as sharp as the faces, as if cut out and pasted in, though the source was shot with a blurred background; in the Pinely hall it looks cheap, the screen's blur is fake, the guy does not look like himself"
banana_pro = "as bad as banana in the hall"
flare = "never with people in the frame: black stripes, other eyes, ugly teeth, half the faces missing in the back rows, \"Pinely\" turned into \"Pinnefy\" and \"pynethy\""

[spot_edit]  # spot edit of an interior (edit-colour, curtains)
seedream = "changes the least: the material of the bed and the floor and the view from the window stayed as in the source, the light slightly adjusted"
banana_pro = "kept the city outside the window, but changed the fabric's materials and a little of the composition (perhaps because of the other resolution: Gemini returns 2752x1536 instead of 2560x1440)"
sunburst = "blurred the floor, the city outside the window \"slid\", the trees turned strange"
flare = "worse than sunburst: the houses outside the window melted, the floor's material and the flowers changed"
conclusion = "when the background and small details matter in the frame, OpenAI spoils them"

[interior]  # interior from scratch (interior), ranked
r1 = "seedream: a good view in the window, floor, furniture, overall composition"
r2 = "sunburst: a good room, the view in the window has artefacts, almost unnoticeable from afar"
r3 = "banana: fine"
r4 = "banana-pro: an ugly sofa in the foreground"
r5 = "flare: facades in the window with big flaws"

[exterior]  # exterior, street, facades (exterior)
all = "bad for all; only sunburst is usable: an interesting sky, a neat road; up close it too has crooked facade panels, so only where nobody looks into the details"
flare = "the cars are not bad, the facade panels crooked and skewed"
banana = "looks like a painting, the facade made up"
banana_pro = "even worse: unfinished concrete on the right, a prefab panel block on the left, every window lit, a square poster"
seedream = "hung an advert over the windows; not for facades from scratch; with a real photo as input it will probably manage"

[product_room]  # product in an interior (product, a box with chroma-key stickers), ranked
r1 = "seedream: the box and the floor look real; the green stickers glow too much, the composition is a little weaker"
r2 = "banana: the simplest and the most balanced: the tape lies right, the box stands well in the room, the flower's shadows are correct; the stickers are strange"
r3 = "sunburst: looks generated: an overdone sunset, broken scale (the box huge, the room behind it small); it needs sizes and lighting described more precisely"
r4 = "banana-pro (strange glare, the box stands oddly) and flare (weak): no"

[product_text]  # product with text on the label (text-en, a coffee bag), ranked
r1 = "sunburst: a neat sticker and lettering, good bokeh, the background blurred just enough"
r2 = "banana: no flaws, better than banana-pro"
r3 = "seedream: the background blurred unnaturally"
banana_pro = "the background blur is fake"
flare = "cheap"
text = "nobody made a mistake in the text"

[poster]  # text in Russian (text-ru, a poster), ranked
r1 = "sunburst: neat and of good quality, but the headline is too big for the composition"
r2 = "banana: a weak typeface, no mistakes"
r3 = "flare: the most beautiful typeface and composition (perhaps by chance), but the letters are slightly blurred"
seedream = "no mistakes, a weak typeface (just as weak in the logo)"
banana_pro = "bad, a mistake in the digit \"3\""

[logo]  # logo (logo)
all = "the marks are weak for all"
sunburst = "first overall: the mark and the wordmark belong together, the whole looks finished"
seedream = "drew the best mark, laconic and neat, but the thin wordmark does not suit the heavy mark"
flare = "a weak mark"
banana = "cheap typography and ugly marks"

[vector]  # flat vector illustration (illustration)
all = "all weak; almost all covered the picture in \"paper-like\" noise, and it stopped being vector"
svg = "this review is of raster pictures; since 2.6 sunburst also writes a real SVG (`format=svg`, `references/station-images.md` [formats]), not reviewed by Abdugafur yet"
prompt = "the comparison prompt asked for the noise (\"subtle paper grain texture\"), so for clean vector write \"flat vector, solid fills, no grain, no noise, no texture, no gradients\""
sunburst = "the best from afar: composition and finish"
flare = "the same composition, a weaker finish"
banana = "the least noise, but it added gradients; usable, with a caveat"
seedream = "a \"paper\" vibe, not vector and not very nice"
banana_pro = "ugly: the face merges with the red background"

[hero]  # light and abstraction (hero elim.io)
site = "on the site since 2026-10-15: seedream \"r2\" (the sign as a cut-out in the wall, its light falls on the floor in a winding path, the text above the window)"
recipe = "what worked after a series of failures: take the frame you liked as the first image and edit it minimally (\"do not change the composition\"), and give a black-and-white blank made in code as the second (a white sign on black exactly where it goes, no shadows) as a reference for the composition only"
effect = "that way seedream keeps the sign's size and place (7.2-7.6% of the width in every run); without it, it changed the scale 2-3 times"
window = "the window in a1 read as a rectangular panel with inserts: the model reproduces what it sees in the input; painting the window over in the wall's colour on top of the finished frame did not help either (a square remained)"
none = "no variant was liked fully"
seedream = "gave the best-quality picture, but it is visibly covered in noise; worked on (composition, quality, no noise), it can beat sunburst"
sunburst = "leaves stripes across the frame and an unnatural blur"
banana = "weak: the rays go through the centre, no window effect; banana-pro and flare: bad"
sign = "do not trust any model with the logo's sign: lay the vector over it in code (`elim-hero/compose.sh`)"

[portrait]  # close-up portrait (portrait); the prompt was very simple (close-up portrait photo of a friendly Russian woman...), ranked
r1 = "banana (2.1 then; banana is Nano Banana 3 since 2026-12-09, judged better), liked most: the close camera worked well, the blur just enough, the eyes and teeth good, and zoomed in it looks like a real person; the woman is more beautiful and natural than in the others"
r2 = "seedream: rendered the picture well and does not look generated, but the person is too perfect, the skin too even, nobody looks like that; it can be worked with (ask for imperfect skin)"
r3 = "sunburst: the person looks fine, but the face is somehow a little blurred; weak"
banana_pro = "got the composition right, but zoomed in the skin is unnatural: wrinkles with perfect teeth, you can tell it is generated; everywhere they were compared, banana was better than banana-pro"
flare = "disgusting; never use flare"

[style_reference]  # "in the style of this reference": 3 references x 5 models, one sheet (research/model-comparison/style-reference/, 2026-10-28)
source = "measured by an agent in [gen 5/5], not yet reviewed by Abdugafur: his review outranks it when it comes"
how = "`esteem station run <model> \"...\" ref=style.jpg count=4 --project <#handle> --yes`: the reference goes to the vendor as an edit, the variants come back as files and as one contact sheet, `<lease>-sheet.png`, the reference first (`sheet=false` to skip it)"
prompt = "say what to take and what not: \"Use the attached image only as a style reference: copy its technique, palette, line, texture and light, not its subject or composition. Draw a new picture in exactly that style: <subject>.\" Name the subject fully; the model fills every gap from the reference"
r1 = "sunburst: the most faithful to a graphic style (flat vector: the exact palette, its geometry, a new composition; watercolour with its pen and splatters); on a 3D material it keeps the material but brightens the palette and moves the setting"
r2 = "seedream: right in every style and the cheapest that is ($0.09 against $0.21), a little softer than the reference (rounder vector shapes, fewer pen lines); the first choice when variants are many"
r3 = "banana-pro and banana: keep a photographic or 3D reference's light, colours and setting best (the clay row), but copy a graphic reference's layout (the moon, the sea bands, the horizon): take them for a material or a lighting, never to get a new composition"
flare = "carries the reference's objects into the new picture (the village and the sun, the wall frame): no"
rule = "a style is checked on 3-4 variants of the one model on one sheet before a series; for a series, keep one reference and one model, and give the same reference to every frame"

[people]  # people from scratch, a scene (people)
note = "Abdugafur did not review this task separately; from the portrait and the edits with people: start with banana or seedream, sunburst second, flare never"
```

## Flags

What each takes: `esteem <command> --schema`.

<!-- flags: written by cargo run --example skill, never by hand -->
- `esteem station models`: `--limit` (`-n`), `--json`
- `esteem station usage`: `--month`, `--day`, `--by`, `--json`
<!-- /flags -->
