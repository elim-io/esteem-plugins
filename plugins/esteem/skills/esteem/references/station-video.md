# Station: one clip

One clip. An ad, several shots, a client video or a storyboard is `references/station-video-production.md`: read it
first. Every rule of the spend gate (`references/generate.md`) holds here. A clip costs dollars, not cents: price it
first, draft before final, never roll again to see what happens.

- `esteem station run <model> "<prompt>" size=<S> seconds=<N> phase=final --estimate --project <#handle>`: the price as
  the lease would hold it, a second of it, how many drafts it is, what the limits would say; free. It is the run's
  own line with `--estimate` in place of `--yes`: it names its prompt and reads the files it names.
- `esteem station run seedance-2-5-flash "<prompt>" first-frame=<still> --project <#handle> --yes -o <file.mp4>`: the
  draft (480p 5 s, $0.35) to judge the motion and the framing.
- The final, once the person said yes to its price (720p, from the approved draft; `"<prompt>" first-frame=<still>
  phase=final` in place of `job=` from a still):
  `esteem station run seedance-2-6 job=<generation> phase=final --project <#handle> --max-cost <USD> --yes`.
- What a model takes (sizes, seconds, ratios, frames, references): `esteem station models <model>`; the model is
  always named, the clip's own on a `job=`.
- A stop (exit 6): a clip above $1, at 1080p or more, longer than 10 s, or a fourth take of the same request in 24
  hours on this machine. `--yes` alone does not pass it and nothing is ever asked on a terminal: it runs only with a
  `--max-cost <USD>` that covers it. The refusal names the cheaper command and the covering figure; tell the person
  the price and the cheaper route, and add that `--max-cost` only once they agreed to that price.
- A command stopped while the vendor renders (Ctrl-C, a timeout, a lost connection) has spent: `esteem station jobs collect --yes`
  collects each such clip, writes it where it was asked and settles it at the task's own usage. Never run the clip
  again instead: a clip that is still rendering is paid either way.

```toml
[lane]  # the draft by default
draft = "no `phase`: seedance-2-5-flash 480p 16:9 5 s with sound ($0.35), the one to name; seedance 480p 5 s ($0.54) only when the same take is wanted at 1080p or 4k by promote; omni 360p 4 s ($0.12), kling-flash 720p 5 s ($0.47), kling 720p 5 s ($0.79; 720p is Kling's smallest, so its draft is its final's size), Runware's at their smallest size 5 s (minimax-h3-lite 480p $0.13, minimax-h3 768p $0.40, happywan 480p $0.25, magi-2 1080p $0.40): judge motion, timing, camera, framing; never small text, faces or logos"
final = "`phase=final`: 720p at the draft's length, a new take from an approved still (`first-frame=still.png`) or a draft (`job=<generation>`); without one it is refused (exit 2); above $1 it stops and runs only with its `--max-cost`"
promote = "`esteem station run seedance job=<draft> phase=promote --project <#handle> --max-cost <USD> --yes`: the same take (composition and motion) re-rendered at 1080p, $0.569/s ($2.87 for 5 s), or with `size=4k` at 4k, $0.914/s ($4.57 for 5 s); a seedance (2.5) 480p draft of the last 14 days only, never a Flash one (a draft made with a reference video too); always a stop, so always the person's yes first; only when the person needs 1080p of that exact take; its price is the draft's seconds (`esteem station jobs <draft>`) x $0.569, a reference-video draft's more (5 s after 6 s $3.77): the same line with `--estimate` in place of `--yes` prints it"
new1080 = "a run with `size=1080p` stops without a covering `--max-cost` and would be a new take: for 1080p of an approved seedance draft use promote; a Flash draft's 1080p is `esteem station run seedance-2-6 job=<draft> phase=final size=1080p`, a new take ($0.622/s)"
k4 = "4k asked: seedance makes it natively ($0.914/s, 5 s $4.57; 10-bit HEVC), best as the promote of an approved draft (`job=<draft> phase=promote size=4k`); a new 4k take is `size=4k`; kling too where `esteem station models video` shows a Runware key ($0.549/s); either is a stop: its `--max-cost`; omni 4k is an upscale of 720p: never"
hdr = "HDR asked: only kling, at 1080p or 4k: `esteem station run kling \"<prompt>\" size=1080p hdr=true --project <#handle> --max-cost <USD> --yes` (+$0.047/s at 1080p, +$0.078/s at 4k: 1080p 3 s $0.85, 5 s $1.41); for colour grading: the file is Kling's own 10-bit HEVC with HLG (BT.2020), at Runware's most quality (`outputQuality` 99), written as received and never re-encoded - never pass it through ffmpeg or another tool before the grade, which would make it 8-bit or SDR; not every player or editor shows HLG right: say so; any other model or 720p is refused"
probe = "an idea probe (\"does this motion work?\"): one draft, omni with no frame or seedance from a frame; report and stop"

[price]  # the engine's prices of 2026-10-30; per second, linear in length; sound is free on seedance; the run's `--estimate` is the price today
seedance26 = "seedance-2-6 720p $0.253/s (5 s $1.27), 1080p $0.622/s (5 s $3.14), 4k $1.011/s (5 s $5.10); seedance-2-6-flash 720p $0.102/s (5 s $0.51), 1080p $0.204/s (5 s $1.03); seedance-flash (2.5) 480p $0.070/s (5 s $0.35), 720p $0.151/s (5 s $0.76)"
seedance = "480p $0.107/s (4 s $0.43, 5 s $0.54, 8 s $0.86); 720p $0.231/s (5 s $1.17, 8 s $1.86); 1080p $0.569/s (5 s $2.87, 30 s $17.08); 4k $0.914/s (5 s $4.57, 30 s $27.42)"
omni = "360p $0.023/s (4 s $0.12); 720p $0.070/s (5 s $0.38); 1080p $0.104/s and 4k are upscales of 720p: never"
kling = "kling 720p $0.157/s (5 s $0.79), 1080p $0.235/s (10 s $2.35), 4k $0.549/s; kling-flash 720p only, $0.094/s (3 s $0.28, 5 s $0.47); Kling's published dollar a second, sound included; with a video sent in (an edit, a reference video) kling $0.094 / $0.141 / $0.329 and kling-flash $0.063 a second over the output's seconds plus the longer of input and output (kling-flash editing a 3.04 s clip into 3 s: $0.38); HDR +$0.047/s at 1080p, +$0.078/s at 4k; through Runware since 2026-12-14 (ADR-1035) at the same prices, settled at what Runware charged; an element or a middle frame costs nothing more, an element's clip is priced as a video in"
runware = "through Runware (ADR-1034), at list, sound included: minimax-h3 768p $0.08/s (5 s $0.40), 1440p $0.13/s (5 s $0.65); minimax-h3-lite 480p $0.025/s (5 s $0.13), 768p $0.04/s; happywan 480p $0.05/s, 720p $0.10/s, 1080p $0.20/s; magi-2 1080p $0.08/s (5 s $0.40); held at list, settled at what Runware charged (H3 Lite at half to 2026-12-31)"
check = "`esteem station run <model> \"<prompt>\" size=S seconds=N ratio=9:16 phase=final --estimate --project <#handle>` prints the exact price; `esteem station models video` each model's price"

[flags]
versions = "`seedance` is Seedance 2.5 (`seedance-2-5` is the same model), `seedance-flash` its Flash (`seedance-2-5-flash`), `seedance-2-6` and `seedance-2-6-flash` the newer pair; each runs only where `esteem station models video` shows it allowed. Drafts on `seedance-2-5-flash`, finals on `seedance-2-6` (Abdugafur, 2026-12-21). `seedance-2-6-flash` is a card BytePlus has not opened yet (2026-12-21: \"available soon\"): once `esteem station models video` allows it, drafts go there (720p, $0.51 for 5 s). Only `seedance` has the 480p draft that `phase=promote` renders again as the same take: draft there when that exact take must become 1080p or 4k. `seedance-2-6`: 720p, 1080p, 4k, no 480p, no promote, the inputs of `seedance` (30 pictures, 10 videos, 10 sounds): a final, a new take of an approved still. `seedance-2-6-flash`: 720p and 1080p; `seedance-flash`: 480p and 720p; a Flash takes 10 pictures, 5 videos, 5 sounds and has no promote. 2.6's quality against 2.5 is not measured here: no claim"
model = "`seedance-2-5-flash` for a draft and `seedance-2-6` for the final (the ones to name when nothing else is said; `versions`), `seedance` (2.5: a draft to promote; 4-30 s, 480p/720p/1080p/4k, up to 10 sounds (`audio=` repeated, 30 s in all, @Audio1...), `format=mov` for grading, 16:9 9:16 4:3 1:1 3:4 21:9), `omni` (3-15 s, 10 at most between a first and a last frame, six reference images, 16:9 or 9:16, sound always, best for brief-heavy or stylised shots, weak hands, no real-looking people), `kling` (Kling 4.0: 3-30 s, 720p/1080p/4k native, 16:9 1:1 9:16 21:9, sound always, first, middle and last frames, elements, HDR) or `kling-flash` (3-20 s, 720p only, sound always, a first frame only, elements); kling runs through Runware since 2026-12-14, on a Runware key (`esteem station models video` says whose key a run would use, or none); its quality against seedance and omni is not measured here: no claim either way"
kling = "kling takes no `extend=`, `audio=`, `seed=` or `sound=false`, and no promote; its clip from `first-frame=` takes the frame's shape; `ref=` up to 10 PNG or JPEG images of 300 px a side or more; Kling may add subtitles or music unasked: say \"no subtitles, no background music\" in the prompt (Kling's own guide); the prompt names its inputs @Image1, @Video1, @Element1 (sent as Runware's `<<<image_1>>>`, which may be written too)"
keyframes = "kling only: `esteem station run kling \"@Image1 is the first frame, @Image2 and @Image3 keyframes, @Image4 the last. 0-3 s: ... 3-6 s: ...\" first-frame=a.png middle-frame=b.png middle-frame=c.png last-frame=d.png --project <#handle> --yes`: up to 8 `middle-frame=`, in the clip's order as given, only beside both a first and a last frame; no timecodes: write the timeline in the prompt; derive the later frames from the first (an edit of the same still) so framing and light hold; no extra charge; live 2026-12-14 (720p 3 s, three frames, $0.471)"
element = "kling and kling-flash: a hero kept the same from clip to clip: `element=hero/` (up to 7, the prompt's @Element1, @Element2 in the order given); the folder holds `front.png` (or .jpg, the frontal photo) and 1-3 more angles (a three-quarter, a back: same backdrop and light), or one .mp4/.mov of 3-8 s alone (priced as a video in), and `description.txt` (what it is, 100 characters at most); a bad folder is refused by its name before any spend; the same folder is the same element in every clip (its id is its contents'), so keep the folder unchanged for a series; describe the scene, not the hero; no voice yet; no extra charge for a picture element; live 2026-12-14 (720p 3 s $0.471; the same folder again at 1080p HDR 3 s $0.846)"
runware = "`minimax-h3` (4-15 s, 768p or 1440p, sound always), `minimax-h3-lite` (its cheap draft: 480p or 768p), `happywan` (2-45 s, 480p-1080p, `sound=false` takes), `magi-2` (4-30 s, 1080p only, so always a stop; dialogue with lip sync, `sound=false` takes): the six ratios, `first-frame=` and `last-frame=` or `ref=` images (minimax 5, magi-2 10, happywan 50), no video in, no `seed=`, `audio=`, `extend=` or promote; a Runware key only; each run live once on 2026-12-14 (minimax-h3-lite 480p 4 s $0.05 at its half-price offer, happywan 480p 3 s $0.15, magi-2 1080p 4 s $0.32); their quality against seedance is not measured: one draft of the shot first"
klingin = "kling and kling-flash take a video in: `esteem station run kling-flash \"...@Video1...\" video=clip.mp4 --project <#handle> --yes` (or `video=<generation>`) and `ref=move.mp4` on a clip and on an edit (a `ref` is a video by its extension); .mp4/.mov 3-30 s each (kling-flash 3-20 s), 300 MB, 700 px a side or more, 5 videos and 30 s in all (kling-flash 20 s); uploaded as seedance's are; an edit keeps the clip's shape and its length; the sound is generated, not the clip's; price it with the same line and `--estimate` (the clip is read; checked live 2026-11-23: one Flash edit and one Flash reference clip billed as priced; their quality against seedance's edits is not compared here: no claim)"
frames = "`first-frame=first.png` the first frame; with `last-frame=last.png` the first and the last (not kling-flash); kling's `middle-frame=` between them (`keyframes`); `ref=a.png` a reference (omni 3, kling 10, seedance 30; keep 4-5 at most); a frame's shape wins"
seconds = "`seconds=N`; a shot is 4-8 s; over 10 s is a stop and the wrong shape: split it into shots"
job = "`esteem station run <model> job=<generation> phase=final --project <#handle> --max-cost <USD> --yes` (the clip's own model; a new prompt may stand before `job=`): an earlier clip run again with its prompt, frame, refs, length, ratio and sound, changing only what is given; a NEW take, never the same one"
seed = "Seedance 2.5 echoes `seed=` and ignores it (2026-10-29: one seed, two different clips); no seed reproduces a take; only promote keeps one"
extend = "`esteem station run seedance \"what happens next\" video=<generation> extend=N --project <#handle> --yes`: N new seconds (4-30) after a seedance clip of the last 24 h, the file is the new part alone (joined in the edit), priced over both lengths at the with-video rate (4 s after 4 s: $0.49)"
edit = "`esteem station run seedance \"replace the ball in @Video1 with a kite\" video=clip.mp4 --project <#handle> --yes` (a local .mp4/.mov of 4-30 s, 200 MB, uploaded to Esteem's private storage for a day) or `video=<generation>` (a seedance or kling clip of the last 24 h, nothing uploaded; a `video` that is no file is a generation): the clip's length and shape kept, no `seconds=` or `ratio=`; the prompt names the clip @Video1 and says edit, add, remove, replace or change; priced over the clip twice at the with-video rate (the same line with `--estimate`: the clip is read); a real person's face in a recording is refused by BytePlus (no charge): only a seedance clip of the last 30 days passes with a face"
editrefs = "an edit with `video=take.mp4 ref=hat.mp4` (also with a generation as the `video`, with `extend=`): reference videos beside the clip, repeatable, @Video2, @Video3.. in the order given (the clip is @Video1); 4-30 s each beside an edit, 10 videos and 30 s in all with the clip; price it with the same line and `--estimate`; one change a pass: a task that mixes several references and several edits is unstable (BytePlus's own guide), so make the reference clip first and edit with it second"
refaudio = "`audio=line.wav` (seedance; .wav or .mp3, 2-30 s): the clip follows the sound, a speech line for lip-sync; priced as a plain clip; make the line with `esteem station run eleven-v4` (`references/generate.md` [voice] say)"
refvideo = "`ref=move.mp4` (seedance; .mp4/.mov 2-30 s, 200 MB; a `ref` is a video by its extension): a clip of its own `seconds=` and `ratio=` after a reference video's motion, camera or style; repeatable, 10 videos and 30 s in all, the prompt names them @Video1, @Video2.. in the order given beside @Image1.., each for one thing (\"the camera of @Video1, the motion of @Video2\"); uploaded to Esteem's private storage for a day; with-video rate over the clip and all the videos (the same line with `--estimate`: the videos are read); a real face in one is refused by BytePlus; no subtitles in a reference, the clip inherits them"
shot = "`shot=<id>` names the shot a clip is a take of: kept in the clip's `.json` and this machine's history (`esteem station jobs`)"
audio = "`sound=false` for a silent seedance clip (same price)"

[one_voice]  # a character who keeps one voice across shots; routes from ElevenLabs' demo of 2026-11, see status
order = "the voice first, the picture after: one voice per character, written into the brief; `esteem station run eleven-v4 @line.txt voice=<id> -o line.mp3 --project <#handle> --yes` with audio tags until the delivery is right (speech costs cents, a clip dollars); keep each take of a line as its own file"
refs = "the character and the set as two `ref=` stills from seedream, text only, not `first-frame=`: a first frame fixes the opening, and the character here flies in later; the set alone shows what is behind him when he is out of the shot"
length = "`seconds=` is the line's length plus the lead-in before he speaks, 30 s at most; a line over 30 s is two shots"
a = "route A, the plain one: `esteem station run seedance \"The pigeon @Image1 lands on the roof @Image2 and delivers the line from @Audio1\" ref=pigeon.png ref=roof.png audio=line.mp3 seconds=8 --project <#handle> --yes`; plain rate; it may repeat or drop words"
b = "route B: `esteem station run convert mp3-mp4 file=line.mp3` (free, local), then `ref=line.black.mp4` in place of `audio=line.mp3`, the prompt saying `delivers the line from @Video1`; the with-video rate over the clip and the line, about 5% dearer"
c = "route C: B, with `esteem station run scribe-v2 line.mp3 timeline=true offset=<lead-in> --project <#handle> --yes > timing.txt` pasted under the prompt, `Timing of the line:` above it, so that the action lands before the speech; the offset is the lead-in in seconds"
price = "each route's own line with `--estimate` in place of `--yes` (A at the plain rate; B and C over the clip and the line's video, which is read); the demo's 23 s at 1080p costs dollars a take: judge at 480p, a take for delivery first"
status = "as of 2026-11-07 none of this was run on our account: A's lip-sync was checked once on a plain clip, B and C never, and 'a video reference holds the delivery better than audio' is ElevenLabs' own claim. Say so; offer A first; a first B or C run is a test of the route, one 480p clip, asked at its price"

[outputs]
file = "`-o shot1.mp4` (default <generation>.mp4 here)"
last = "every seedance clip writes `<out>.last.jpg`, its last frame: `first-frame=shot1.last.jpg` starts the next shot where this one ends"
sidecar = "`<out>.json` beside the clip: model, prompt, seed, lane, the inputs and their SHA-256, the lease, parent, cost"
time = "a clip takes 1-3 minutes: the 10-minute timeout and `esteem station jobs collect --yes` are in the spend gate (`references/generate.md` [gate] paid)"

[people]
faces = "seedance refuses an image of a real person (free, exit 3): only this machine's own seedream text-only pictures, seedance clips and last frames of 30 days pass; recast in seedream from text (`esteem station run seedream \"...\" --project <#handle> --yes`, unedited) or use omni, never retry (`references/generate.md` [gate] refusal)"
speech = "short English line, one speaker: native audio; another language or an exact script: the line as speech first (`esteem station run eleven-v4`), then `audio=` for lip-sync on a draft (Russian checked once; Uzbek untested: say so)"

[never]
screens = "a readable app screen, a logo or on-screen text from the model: no; a flat green screen or empty space, the real asset added in the edit"
rerun = "a final re-run unchanged: no; find what failed (frame, prompt, action), check the fix with a draft, then one final (asked)"
rendering = "a clip that is still rendering is never run again: `esteem station jobs collect --yes` brings it"
post = "no cuts, captions or joins here: the clips go to `elide`, the montage CLI (`esteem upgrade elide`)"
```

## Flags

What each takes: `esteem <command> --schema`. A model's inputs (`name=value`) are not flags: `esteem station models
<model>`.

<!-- flags: written by cargo run --example skill, never by hand -->
- `esteem station run`: `--estimate`, `--dry-run`, `--from`, `--column`, `--concurrency`, `--no-wait`, `--output` (`-o`), `--open`, `--project`, `--approval`, `--json`, `--yes`, `--max-cost`
- `esteem station jobs`: `--limit` (`-n`), `--json`
<!-- /flags -->
