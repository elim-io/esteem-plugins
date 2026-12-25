# Station: a video of several shots

A video ad, a UGC creative, a reel, a promo or product clip, a clip with a person, a product or an app screen,
several shots or variants, a video longer than 5 seconds, a script, a shot list or a storyboard: planned and produced
the economical way - brief, script, a shot list (the recipe `shots`: `esteem station skills run`), cast and storyboard stills, a priced plan the
person approves, cheap drafts, then one deliberate final per shot, handed over to elide for the edit. Also when
a draft was approved and the final or 1080p is next, when a clip came out wrong and a re-run is being considered, or
when someone asks why video costs so much. One clip alone: `references/station-video.md`.

## Gate first (`references/generate.md`, in short)

- Price with the shot list (`esteem station skills run <ad-dir>/shots.toml`) or a run's `--estimate` before proposing
  anything; never from memory.
- Without asking: stills (images) and single drafts of at most $1. Ask and wait: the plan, every final, any call over
  $1, 1080p, the 3rd take of a shot.
- `--yes` goes on every command that spends and passes no stop. Exit 6 means ask the person. Never add `--max-cost`
  unless the person said yes to that price; then the `--max-cost` the refusal named.
- A stop (exit 6) ends your turn: show its price and wait; a rerun of the same call with `--max-cost` before the
  person's yes is the one thing never to do.
- One paid call at a time, and no take (`--set step=draft|final`) before the person approved the plan (a probe of one shot excepted).
  No person to answer: plan, stills and drafts within the stated budget, then stop.
- A take stopped mid-render (Ctrl-C, a timeout) is paid and still rendering: `esteem station jobs collect --yes` brings its clip to
  the same file. Never run it again instead.
- The shot list is a recipe (`shots`, the organisation's skill): every step below is `esteem station skills run
  <ad-dir>/shots.toml` with `--set step=<step>`; with no `step` it prices the whole ad, nothing spent.
- The project: work in the ad's folder inside the project's pulled folder (`esteem work files pull`), or pass
  `--project <#handle>` to every take and every still; writing the shot list, pricing it, `step=approve` and
  `step=status` are this machine's and take none.

## A character who speaks

Lines before pictures: record each character's line as speech (`esteem station run eleven-v4`) in that character's one voice, then make
the shot from the line, the routes and their status in `references/station-video.md` [one_voice]. The shot's length
comes from the line plus its lead-in, so the price in step 4 is priced after the lines exist.

## The ladder (copy it into the reply and tick it off)

```
[ ] 1 brief: purpose, platform, aspect, length, language, what must be seen when; assume what is missing (one line
      each) and go on; ask only what changes the plan's price or shape
[ ] 2 script: beats with seconds, lines, the key action in each shot's first 2 s
[ ] 3 shot list: `esteem station skills run shots -o <ad-dir>`, edit shots.toml (one shot = 4-8 s, one beat, one
      camera move); below, S is `esteem station skills run <ad-dir>/shots.toml`
[ ] 4 price: S alone -> the plan table -> STOP for the person's yes
[ ] 5 cast: each person in seedream from text only at draft size (`size=1152x2048` for 9:16, `size=1K`; $0.020),
      3-4 variants; the person picks; never edited afterwards
[ ] 6 stills: one first frame per shot (draft tier, 2-3 variants), saved as the shot's `still`
[ ] 7 storyboard: S `--set step=board --set figma=<file> --yes` -> the person approves ->
      S `--set step=approve --set shot=<id> --set still=true`
[ ] 8 drafts: S `--set step=draft --set shot=<id> --project <#handle> --yes`, one shot at a time, judged on motion
      and framing only
[ ] 9 approve: S `--set step=approve --set shot=<id>` (or with `--set take=<generation>`) for each good draft, on
      the person's word
[ ] 10 finals: S `--set step=final --set shot=<id> --project <#handle> --max-cost <USD> --yes` (720p), each asked
      with its price; S `--set step=status` for the totals
[ ] 11 hand-over: the finals' paths (takes/) and shots.toml to `elide`
```

Start at the rung the request is at, without brief questions: approved stills -> 8; an approved draft -> 10, or
promote for 1080p; "skip drafts, I approve up to $X" -> 10 within $X; one clip from a given picture -> one draft (a
real person's photo: never seedance, see `references/generate.md` [gate] faces); a script or shot list only -> 1-4.

Steps 1-7 cost cents. Do not skip to video because the request sounds simple: a person, a product or an app on
screen, more than one shot, a client, or over $3 planned all mean the ladder. Only an idea probe ("does this motion
work?") is one draft without it.

```toml
[shots]
file = "shots.toml in the ad's folder: `id` (the ad), `brief`, `aspect`, `seconds`, then `[[shot]]` with id, beat, seconds, model (seedance-2-6, whose drafts run on seedance-2-5-flash; seedance, omni, kling, kling-flash, a Runware one: minimax-h3, minimax-h3-lite, happywan, magi-2, or none for a screen recording or an end card), prompt, still, refs, line, sound, takes_max = 3, status; paths start at the file, its comments and order are kept"
estimate = "`esteem station skills run <ad-dir>/shots.toml` (no `step`) prices stills, a draft and a final per shot: one take each, the plan (drafts x2.5, finals x1.5) and every take allowed, at this machine's prices with no sign-in; it says that a take above $1 (most finals) needs its `--max-cost`; show the plan's total and the every-take total"
status = "`esteem station skills run <ad-dir>/shots.toml --set step=status`: drafts and finals per shot of takes_max, spent, left of the plan; report it after each step"
run = "`--set step=draft|final --set shot=<id>` makes one take through `esteem station run <model>` with `shot=<id>`, so every stop applies; the clip goes to `takes/<id>-<lane>-<n>.mp4` and the take (generation, cost, file) below its shot; a final refuses until the shot is approved and a shot at takes_max refuses another (exit 6), and no flag overrides either: never approve a shot or raise its `takes_max` for the person"
no_script = "asked for a script or shot list only: do not stop for the brief; state your assumptions in one line each, write shots.toml with `esteem station skills run shots -o <ad-dir>` and price it (the same command on the file, no `step`); generate nothing"

[rules]  # each from what burned money (Comfy log 2026-10, research 2026-10-29)
still_first = "no clip without an approved still, except an idea probe: image-to-video lands in about one call, text-to-video in two or three"
short = "shots of 4-8 s, never a take over 10 s: a long take is paid in full when one second fails (Oct 6: 23 s takes, 4 of 12 usable)"
takes = "three takes of a shot at most; before a 2nd or 3rd change the still or the prompt, never re-roll the same text; the 4th of the same request stops"
job = "`job=<generation>` and the final are new takes: a 720p final will move differently from its draft; say so; only `esteem station run seedance job=<draft> phase=promote` keeps the draft's take, at 1080p ($0.569/s) or `size=4k` ($0.914/s), and only when the person needs that size"
seed = "no seed reproduces a take (Seedance 2.5 ignores it)"
invented_face = "a seedream still of an invented person as seedance's first-frame passes the input check and keeps the face through the take (2026-12-14, 480p 5 s, $0.54): cast in seedream from text, never from a real person's photo"
ledger = "November 2026's ledger (ELIM-1906): seedance ran 142 drafts at 480p (785 s, $85) for 14 finals (67 s, $25), ten drafts a final; one person 76 takes for 12 finals, another 75 for 54: the plan's drafts x2.5 is the floor, so quote the every-take total as the likely one and stop at the third draft of a shot to change the still or the prompt"
people = "people only from our own seedream text-only casting: seedance refuses real photos free (never retry); the same cast still as `ref=` in every shot keeps the face (a shot that has a `still` sends no `refs`: the still stands for them)"
screens = "an app screen is never generated: model = \"none\" for the real screen recording, or a flat green phone screen in the shot for the edit to fill"
text = "no text, logos or subtitles from the model: \"no subtitles, no logo, no text\" in every prompt; elide puts them on"
speech = "voice first: the line as speech (`esteem station run eleven-v4`), then `audio=line.wav` on the draft for lip-sync (several speakers: one `audio=` each, up to 10, 30 s in all, named @Audio1, @Audio2 in the prompt); Uzbek and lip-synced Russian are unproven: test on one draft and say so"
refusal = "an input refusal is free and final: recast or switch to omni; an output moderation failure costs $0: change the subject or `sound=false`"
final_fail = "a final that came out wrong is not re-run as is: find the cause, check the fix with a draft, then ask for one more final"
resolution = "720p is the delivery size for social; 1080p or 4k only when the delivery needs it, by promote; a clip going to grading: `format=mov` (H.264 4:4:4, PCM; 1080p and 4k are 10-bit HEVC either way); omni above 720p is an upscale: never"

[model]
seedance26 = "drafts on `seedance-2-5-flash`, finals on `seedance-2-6`: animate an approved still, people cast in seedream, product physics, lip-sync with `audio=`"
seedance = "2.5: only when a draft's exact take must become 1080p or 4k (promote); animate an approved still, people cast in seedream, product physics, lip-sync with `audio=`"
omni = "a brief-heavy or stylised shot with no real-looking people, quick probes (360p $0.023/s); weak hands"
kling = "only where `esteem station models video` shows a Runware key (Kling runs through Runware since 2026-12-14): 4k for less a second than seedance's ($0.549 against $0.914; omni's 4k is an upscale), HDR at 1080p or 4k for grading (`hdr=true`, 10-bit HEVC HLG, the file as Kling made it: never re-encode it before the grade), the same hero across shots (`element=<folder>`: a front photo, 1-3 more angles, a description; the same folder in every shot), a storyboard's beats pinned inside one clip (`middle-frame=`, up to 8 between a first and a last frame), or a 720p take for less a second than seedance's ($0.157, kling-flash $0.094, against $0.231); edits and reference videos too (`video=`, `ref=<video>` on kling-flash; `references/station-video.md`); no lip-sync reference, no extension, no promote; untested against seedance and omni here: one draft of the shot first, never a whole series on it unproven"

[price]  # the engine's prices of 2026-10-30; per second
seedance26 = "draft on seedance-2-5-flash 480p $0.070/s (5 s $0.35, 8 s $0.57); final on seedance-2-6 720p $0.253/s (5 s $1.27, 8 s $2.03), 1080p $0.622/s (5 s $3.14), 4k $1.011/s (5 s $5.10)"
seedance = "draft 480p $0.107/s (5 s $0.54); final 720p $0.231/s (5 s $1.17, 8 s $1.86); promote 1080p $0.569/s (5 s $2.87), 4k $0.914/s (5 s $4.57)"
omni = "draft 360p $0.023/s (4 s $0.12); 720p $0.070/s"
kling = "kling-flash 720p $0.094/s (5 s $0.47); kling 720p $0.157/s (5 s $0.79), 1080p $0.235/s, 4k $0.549/s; HDR +$0.047/s at 1080p, +$0.078/s at 4k; a video in: the output's seconds plus the longer of input and output at $0.063/s (kling-flash) to $0.329/s (kling 4k)"
stills = "seedream $0.020, sunburst draft $0.06, banana 1K $0.034"
voice = "eleven-v4 about $0.01 a line; lyria $0.08 a song"
scale = "drafts and finals are priced at the shot's own length; the template ad `esteem station skills run shots -o <ad-dir>` writes (5 shots, 28 s, 9:16) plans at about $10: the numbers come from pricing the shot list, never from this line"

[plan]  # the plan table, first lines of the reply, then stop
form = "| step | count | each | total | per line (cast stills, first frames, drafts, finals, voice); then the expected total, the total with retakes, and the first step's price as the question: \"Start with the cast stills ($0.18)? (yes / change the plan / stop)\""
headless = "no person to answer: steps 1-6 and drafts within the stated budget, the plan with its price, then stop; never a final"

[handover]  # no post-production in Station
elide = "the work ends at the approved finals: hand shots.toml and the takes/ files to `elide`, the montage CLI (`esteem upgrade elide` puts it on the machine; read its skill); cuts, joins, captions, music, logos, app screens, length and aspect are fixed there, never by regenerating. Where elide is not installed, give the person the list of files"
```

## Prompts

Prompts for seedance (Seedance 2.5) and omni, and the lint every prompt passes before a paid call. English; the
spoken line stays in its own language, quoted. 60-100 words for a single beat, 150-250 for a timed multi-shot.

Image-to-video, from an approved still (the usual shot):

```
Animate @Image1 as the first frame. Do not redescribe the picture. Foreground: [element moves]. Subject: [one action].
Background: [subtle movement]. Camera: [locked off | slow push-in]. Preserve [palette, texture].
Audio: [ambience only]. No subtitles, no music, no logo, no text.
```

Text-to-video (a probe, or a shot with no still):

```
[Style: realistic commercial, natural light]. [Subject, one label] [action by body part, speed], in [place, time, light].
[3-5 concrete details]. Camera: [shot size], [ONE move], [focus].
Audio: [effects], [language, delivery, speaker]: "[line]" or no dialogue. No subtitles, no music, no logo, no text.
```

Dialogue beat (UGC to camera; with `audio=` the line comes from the file):

```
Medium close-up, eye level, locked-off camera, [location]. [Label] looks into the lens and says in [language],
[delivery]: "[line]". Audio: only the voice and quiet room tone. No music. No subtitles of any kind.
```

Timed multi-shot, one clip of 8-10 s (seedance 2.5 only; whole seconds, no gaps):

```
@Image1 is [the person: face, hair, outfit]. @Image2 is [the product].
[One sentence: subject, place, event, style.]
Shot 1 (0-3s): [shot size], [one camera move], [action], [sound].
Shot 2 (3-7s): [shot size], [one camera move], [action], [speaker]: "[line]".
Shot 3 (7-10s): [shot size], [one camera move], [end state].
Constant throughout: [light, place, colour], [label] stays identical. No subtitles. No music.
```

Edit and extend (`video=<generation>`, `extend=N`):

```
Change [A] to [B], leave everything else unchanged.
Continue from the last frame: [next event]; keep camera, light and voice identical.
```

Seedream cast still (text only, never edited; 3-4 variants, `count=4`):

```
Photo of [age, look, hair, clothing], [expression], [place, light], [framing: medium shot, eye level], natural skin
with pores and small imperfections, shot on a phone, no text.
```

Pre-flight lint (free; each check is a known retry cause): run it on every prompt before a paid call.

```toml
[lint]
refs = "@Image1, @Image2 ... named in the order the images go in, each bound once; seedance, omni and happywan start a clip either from frames (`first-frame=`, `last-frame=`) or from references (`ref=`, pictures and videos), never both: with a reference video the hero goes as a `ref=` picture (\"@Image1 is the woman\"); 4-5 references at most"
camera = "one camera move per shot"
early = "the key action happens in the shot's first 2 s"
text = "no on-screen text, logo, UI or brand mark asked of the model; \"no subtitles, no logo, no text\" stated"
speech = "a spoken line is short and not repeated (repeats trigger subtitles); \"no music\" unless music is the point"
mood = "no strong emotion words (\"glowing eyes\", \"furious\")"
faces = "every face image is our own seedream text-only picture or a seedance frame; a real photo goes nowhere near seedance"
series = "one model for the whole series (seedance throughout, or omni throughout, per look)"
changed = "the prompt or the still differs from the last take of this shot, unless the person asked for a variant"
timeline = "a timed prompt: whole seconds, continuous, ends at the clip's length"
```

## A generated clip in a paid ad (the platforms' rules, read 2026-12-14)

- Meta: labels an ad "AI info" by itself, its own tools' and since 2026-06-01 third-party AI detected by industry signals (C2PA); nothing to tick, except a social-issue, election or political ad, which must disclose photorealistic AI people, events or voices.
- TikTok: a non-Spark ad whose media is AI-made or shows a subject doing or saying what they did not needs "This ad contains AI-generated content" on, in Ads Manager, on every copy of a campaign (a duplicate resets it); undisclosed ads are rejected. Light, colour, background removal need none.
- YouTube / Google Ads: the AI asset label in Google Ads for a brand campaign (an on-ad label in the EU, India, New York, California, South Korea, Vietnam); "Altered or synthetic content" only for election ads; the uploaded video takes YouTube's "AI use" setting when it looks real.
- Never crop a vendor's or a platform's AI mark out of a clip meant for an ad: say which of these the person's channel needs.

## Flags

What each takes: `esteem <command> --schema`.

<!-- flags: written by cargo run --example skill, never by hand -->
- `esteem station skills run`: `--json`, `--set`, `--output` (`-o`), `--project`, `--yes`, `--max-cost`, `--dry-run`
- `esteem station jobs`: `--limit` (`-n`), `--json`
<!-- /flags -->
