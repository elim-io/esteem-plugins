# Station: one clip

One clip. An ad, several shots, a client video or a storyboard is `references/station-video-production.md`: read it
first. Every rule of the spend gate (`references/generate.md`) holds here. A clip costs dollars, not cents: price it
first, draft before final, never roll again to see what happens.

- `esteem station cost video -m <model> -s <size> --seconds <N> --final --project <#handle>`: the price as the lease would
  hold it, a second of it, how many drafts it is, what the limits would say; free.
- `esteem station gen video "<prompt>" --image <still> --project <#handle> --yes -o <file.mp4>`: the draft (seedance 480p
  5 s) to judge the motion and the framing.
- The final, once the person said yes to its price (720p, from the approved draft; `--image <still> --final` in
  place of `--from` from a still):
  `esteem station gen video --from <generation> --final --project <#handle> --max-cost <USD> --yes`.
- A stop (exit 6): a clip above $1, at 1080p or more, longer than 10 s, or a fourth take of the same request in 24
  hours on this machine. `--yes` alone does not pass it and nothing is ever asked on a terminal: it runs only with a
  `--max-cost <USD>` that covers it. The refusal names the cheaper command and the covering figure; tell the person
  the price and the cheaper route, and add that `--max-cost` only once they agreed to that price.
- A command stopped while the vendor renders (Ctrl-C, a timeout, a lost connection) has spent: `esteem station settle --yes`
  collects each such clip, writes it where it was asked and settles it at the task's own usage. Never run the clip
  again instead: a clip that is still rendering is paid either way.

```toml
[lane]  # the draft by default
draft = "no flag: seedance 480p 16:9 5 s with sound ($0.54), omni 360p 4 s ($0.12), kling-flash 720p 5 s ($0.47), kling 720p 5 s ($0.79; 720p is Kling's smallest, so its draft is its final's size): judge motion, timing, camera, framing; never small text, faces or logos"
final = "`--final`: 720p at the draft's length, a new take from an approved still (`--image still.png`) or a draft (`--from <generation>`); without one it is refused (exit 2); above $1 it stops and runs only with its `--max-cost`"
promote = "`esteem station video promote <draft> --project <#handle> --max-cost <USD> --yes`: the same take (composition and motion) re-rendered at 1080p, $0.569/s ($2.87 for 5 s); a seedance 480p draft of the last 14 days only (a `--ref-video` draft too); always a stop, so always the person's yes first; only when the person needs 1080p of that exact take; its price is the draft's seconds (`esteem station gen history`) x $0.569, a `--ref-video` draft's more: `esteem station cost video -s 1080p --seconds N --input-seconds M --reference --project <#handle>` (5 s after 6 s $3.77)"
new1080 = "`gen video -s 1080p` stops without a covering `--max-cost` and would be a new take: for 1080p of an approved draft use promote"
k4 = "4k asked: only kling makes it natively ($0.549/s, 5 s $2.75), where `esteem station models video` shows a Kling key (`gen video -s 4k` is a stop: its `--max-cost`); else none exists (seedance tops out at 1080p, $0.569/s, 30 s $17.08; omni 4k is an upscale of 720p): price the 1080p of what was asked next to shots at 720p"
hdr = "HDR asked: only kling, at 1080p or 4k: `esteem station gen video \"<prompt>\" -m kling -s 1080p --hdr --project <#handle> --max-cost <USD> --yes` (+$0.047/s at 1080p, +$0.078/s at 4k: 1080p 3 s $0.85, 5 s $1.41); the file is 10-bit HEVC with HLG (BT.2020), which not every player or editor shows right: say so; any other model or 720p is refused"
probe = "an idea probe (\"does this motion work?\"): one draft, omni with no frame or seedance from a frame; report and stop"

[price]  # the engine's prices of 2026-10-30; per second, linear in length; sound is free on seedance; `esteem station cost video` is the price today
seedance = "480p $0.107/s (4 s $0.43, 5 s $0.54, 8 s $0.86); 720p $0.231/s (5 s $1.17, 8 s $1.86); 1080p $0.569/s (5 s $2.87, 30 s $17.08)"
omni = "360p $0.023/s (4 s $0.12); 720p $0.070/s (5 s $0.38); 1080p $0.104/s and 4k are upscales of 720p: never"
kling = "kling 720p $0.157/s (5 s $0.79), 1080p $0.235/s (10 s $2.35), 4k $0.549/s; kling-flash 720p only, $0.094/s (3 s $0.28, 5 s $0.47); Kling's published dollar a second, sound included; with a video sent in (an edit, `--ref-video`) kling $0.094 / $0.141 / $0.329 and kling-flash $0.063 a second over the output's seconds plus the longer of input and output (kling-flash editing a 3.04 s clip into 3 s: $0.38); HDR +$0.047/s at 1080p, +$0.078/s at 4k"
check = "`esteem station cost video -m M -s S --seconds N --ratio 9:16 --final --project <#handle>` prints the exact price; `esteem station models video` each model's price"

[flags]
model = "`-m seedance` (default: 4-30 s, 480p/720p/1080p, 16:9 9:16 4:3 1:1 3:4 21:9), `-m omni` (3-10 s, 16:9 or 9:16, sound always, best for brief-heavy or stylised shots, weak hands, no real-looking people), `-m kling` (Kling 4.0: 3-30 s, 720p/1080p/4k native, the six ratios, sound always, first and last frame) or `-m kling-flash` (3-20 s, 720p only, sound always, a first frame only); kling runs only on a Kling key (`esteem station models video` says whose key a run would use, or none); its quality against seedance and omni is not measured here: no claim either way"
kling = "kling takes no `--extend`, `--ref-audio`, `--seed` or `--no-audio`, and no promote; its clip from `--image` takes the frame's shape; `--ref` up to 10 PNG or JPEG images of 300 px a side or more; Kling may add subtitles or music unasked: say \"no subtitles, no background music\" in the prompt (Kling's own guide)"
klingin = "kling and kling-flash take a video in: `esteem station edit video \"...@Video1...\" -m kling-flash --video clip.mp4 --project <#handle> --yes` (or `--from <generation>`) and `--ref-video move.mp4` on `gen video` and `edit video`; .mp4/.mov 3-30 s each (kling-flash 3-20 s), 300 MB, 700 px a side or more, 5 videos and 30 s in all (kling-flash 20 s); uploaded as seedance's are; an edit keeps the clip's shape and its length; the sound is generated, not the clip's; price `esteem station cost video -m kling-flash --seconds 3 --input-seconds 4 --project <#handle>` (checked live 2026-11-23: one Flash edit and one Flash reference clip billed as priced; their quality against seedance's edits is not compared here: no claim)"
frames = "`--image first.png` the first frame; twice: first and last (not kling-flash); `--ref a.png` a reference (omni 3, kling 10, seedance 30; keep 4-5 at most); a frame's shape wins"
seconds = "`--seconds N`; a shot is 4-8 s; over 10 s is a stop and the wrong shape: split it into shots"
from = "`esteem station gen video --from <generation> --final --project <#handle> --max-cost <USD> --yes` (a new prompt may follow): an earlier clip run again with its prompt, frame, refs, length, ratio and sound, changing only what is given; a NEW take, never the same one"
seed = "Seedance 2.5 echoes `--seed` and ignores it (2026-10-29: one seed, two different clips); no seed reproduces a take; only promote keeps one"
extend = "`esteem station edit video \"what happens next\" --from <generation> --extend N --project <#handle> --yes`: N new seconds (4-30) after a seedance clip of the last 24 h, the file is the new part alone (joined in the edit), priced over both lengths at the with-video rate (4 s after 4 s: $0.49)"
edit = "`esteem station edit video \"replace the ball in @Video1 with a kite\" --video clip.mp4 --project <#handle> --yes` (a local .mp4/.mov of 4-30 s, 200 MB, uploaded to Esteem's private storage for a day) or `--from <generation>` (a seedance or kling clip of the last 24 h, nothing uploaded): seedance, the clip's length and shape kept, no `--seconds` or `--ratio`; the prompt names the clip @Video1 and says edit, add, remove, replace or change; priced over the clip twice at the with-video rate (`esteem station cost video --input-seconds 8 --project <#handle>`); a real person's face in a recording is refused by BytePlus (no charge): only a seedance clip of the last 30 days passes with a face"
editrefs = "`edit video ... --video take.mp4 --ref-video hat.mp4` (also with `--from`, with `--extend`): reference videos beside the clip, repeatable, @Video2, @Video3.. in the order given (the clip is @Video1); 4-30 s each beside an edit, 10 videos and 30 s in all with the clip; price `esteem station cost video --input-seconds 8 --ref-seconds 6 --project <#handle>`; one change a pass: a task that mixes several references and several edits is unstable (BytePlus's own guide), so make the reference clip first and edit with it second"
refaudio = "`--ref-audio line.wav` (seedance; .wav or .mp3, 2-30 s): the clip follows the sound, a speech line for lip-sync; priced as a plain clip; make the line with `esteem station gen speech`"
refvideo = "`--ref-video move.mp4` (seedance; .mp4/.mov 2-30 s, 200 MB): a clip of its own `--seconds` and `--ratio` after a reference video's motion, camera or style; repeatable, 10 videos and 30 s in all, the prompt names them @Video1, @Video2.. in the order given beside @Image1.., each for one thing (\"the camera of @Video1, the motion of @Video2\"); uploaded to Esteem's private storage for a day; with-video rate over the clip and all the videos (`esteem station cost video --seconds 8 --input-seconds 11 --reference --project <#handle>`); a real face in one is refused by BytePlus; no subtitles in a reference, the clip inherits them"
shot = "`--shot <id>` names the shot a clip is a take of: kept in the clip's `.json` and this machine's history (`esteem station gen history`)"
audio = "`--no-audio` for a silent seedance clip (same price)"

[one_voice]  # a character who keeps one voice across shots; routes from ElevenLabs' demo of 2026-11, see status
order = "the voice first, the picture after: one voice per character, written into the brief; `esteem station gen speech --file line.txt --voice <id> -m eleven-v4 -o line.mp3 --project <#handle> --yes` with audio tags until the delivery is right (speech costs cents, a clip dollars); keep each take of a line as its own file"
refs = "the character and the set as two `--ref` stills from seedream, text only, not `--image`: a first frame fixes the opening, and the character here flies in later; the set alone shows what is behind him when he is out of the shot"
length = "`--seconds` is the line's length plus the lead-in before he speaks, 30 s at most; a line over 30 s is two shots"
a = "route A, the plain one: `esteem station gen video \"The pigeon @Image1 lands on the roof @Image2 and delivers the line from @Audio1\" --ref pigeon.png --ref roof.png --ref-audio line.mp3 --seconds 8 --project <#handle> --yes`; plain rate; it may repeat or drop words"
b = "route B: `esteem station convert mp3-mp4 line.mp3` (free, local), then `--ref-video line.black.mp4` in place of `--ref-audio`, the prompt saying `delivers the line from @Video1`; the with-video rate over the clip and the line, about 5% dearer"
c = "route C: B, with `esteem station transcribe line.mp3 --timeline --offset <lead-in> --project <#handle> --yes > timing.txt` pasted under the prompt, `Timing of the line:` above it, so that the action lands before the speech; the offset is the lead-in in seconds"
price = "`esteem station cost video -s 480p --seconds 8 --project <#handle>` for A; `esteem station cost video -s 480p --seconds 8 --input-seconds 6 --reference --project <#handle>` for B and C; the demo's 23 s at 1080p costs dollars a take: judge at 480p, a take for delivery first"
status = "as of 2026-11-07 none of this was run on our account: A's lip-sync was checked once on a plain clip, B and C never, and 'a video reference holds the delivery better than audio' is ElevenLabs' own claim. Say so; offer A first; a first B or C run is a test of the route, one 480p clip, asked at its price"

[outputs]
file = "`-o shot1.mp4` (default <generation>.mp4 here)"
last = "every seedance clip writes `<out>.last.jpg`, its last frame: `--image shot1.last.jpg` starts the next shot where this one ends"
sidecar = "`<out>.json` beside the clip: model, prompt, seed, lane, the inputs and their SHA-256, the lease, parent, cost"
time = "a clip takes 1-3 minutes: the 10-minute timeout and `esteem station settle --yes` are in the spend gate (`references/generate.md` [gate] paid)"

[people]
faces = "seedance refuses an image of a real person (free, exit 3): only this machine's own seedream text-only pictures, seedance clips and last frames of 30 days pass; recast in seedream from text (`esteem station gen \"...\" -m seedream --project <#handle> --yes`, unedited) or use omni, never retry (`references/generate.md` [gate] refusal)"
speech = "short English line, one speaker: native audio; another language or an exact script: `esteem station gen speech` first, then `--ref-audio` for lip-sync on a draft (Russian checked once; Uzbek untested: say so)"

[never]
screens = "a readable app screen, a logo or on-screen text from the model: no; a flat green screen or empty space, the real asset added in the edit"
rerun = "a final re-run unchanged: no; find what failed (frame, prompt, action), check the fix with a draft, then one final (asked)"
rendering = "a clip that is still rendering is never run again: `esteem station settle --yes` brings it"
post = "no cuts, captions or joins here: the clips go to `elide`, the montage CLI (`esteem install elide`)"
```

## Flags

What each takes: `esteem <command> --schema`.

<!-- flags: written by cargo run --example skill, never by hand -->
- `esteem station gen video`: `--prompt-file`, `--seconds`, `--no-audio`, `--image`, `--draft`, `--final`, `--from`, `--ref-audio`, `--ref-video`, `--seed`, `--model` (`-m`), `--size` (`-s`), `--ratio`, `--ref`, `--out` (`-o`), `--shot`, `--hdr`, `--project`, `--approval`, `--json`, `--yes` (`-y`), `--max-cost`, `--dry-run`
- `esteem station edit video`: `--prompt-file`, `--video`, `--from`, `--ref-video`, `--extend`, `--model` (`-m`), `--size` (`-s`), `--ratio`, `--ref`, `--out` (`-o`), `--shot`, `--hdr`, `--project`, `--approval`, `--json`, `--yes` (`-y`), `--max-cost`, `--dry-run`
- `esteem station video promote`: `--out` (`-o`), `--project`, `--approval`, `--json`, `--yes` (`-y`), `--max-cost`, `--dry-run`
- `esteem station settle`: `--json`, `--yes` (`-y`), `--dry-run`
<!-- /flags -->
