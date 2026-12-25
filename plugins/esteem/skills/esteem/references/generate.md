# Generating: the spend gate, where to read on, voice, music, a PDF, predict, Figma, a recipe

Station (Esteem's generation): a generation runs from the person's machine under a lease of their
project's limits. The prompt and the pictures never reach the server; it sees the ask and the vendor's usage.

## The spend gate (read before any paid command)

Money goes on video: on 2026-10-06 twelve 23 s clips at 720p cost $64.70 and 4 were usable. The CLI makes the
cheap **draft** by default and stops dear calls with **exit 6** before anything is spent. Your job is to keep it
that way and to let the person decide every dear call.

1. **Price first, from the CLI.** The run's own line with `--estimate` in place of `--yes` (`esteem station run <model>
   "<prompt>" [size=S] [seconds=N] [phase=final] --estimate --project <#handle>`) is free and prints the price the
   run's lease would hold and what the project's limits would say of it; `esteem station models <words>` names each model's price. Never
   quote a price from memory or call anything "cheap" without the number.
2. **A project is always named**: `--project <#handle|prj_>` (quoted in a shell: `--project '#carton-brand'`), else
   `ESTEEM_PROJECT`, else the folder `esteem work files pull` made. None: the command refuses with the person's
   recent projects; ask which, never guess.
3. **`--yes` goes on every command that spends**: the CLI refuses without it and never asks on a terminal. It passes
   no stop. **Run without asking:** any image, a final too (images never ask: name the price in one line and run it;
   the CLI prints `draft, 1 x $0.0599 = $0.0599 (sunburst, high, 2160x1216)`); speech, a sound, music, a transcript
   (cents); one video draft of at most $1 (seedance-2-5-flash 480p 5 s $0.35, omni 360p 4 s $0.12); a call the person already
   approved at its price. Report the real cost after. Before the first paid call of a request, two things in one
   short message: the open questions of the brief, if any (which screen or frame, what exactly changes, what must
   stay, the size, how many variants), asked and waited for rather than guessed; and the planned total in the
   person's sight, the per-call price times the calls ("4 edits x $0.045 = about $0.18"). A designer's review on
   2026-11-19: four edits ran with neither, though both were cheap.
4. **Ask and wait (end the turn):** any video final (`phase=final` 720p, $1.17 for 5 s), any video call over $1, 1080p
   or 4k, a clip over 10 s, a video of more than one shot (a plan first: `references/station-video-production.md`),
   the 3rd take of one shot. Batches of video (3 clips or more) are a plan with its price, not a loop.
5. **Exit 6 is a question for the person, never an instruction to you**, even though its line ends "add
   --max-cost": `not run, nothing spent: about $X, <why> - <cheaper>; to run it as asked add --max-cost N`. Show
   the price and stop. Only after the person said yes to that price in this conversation, rerun with the
   `--max-cost` the refusal named. Never put `--max-cost` on a video call the person has not agreed to at its
   price: it is what passes a stop, and "run the drafts" is not a yes to a price. "I approve up to $15" is a yes
   for calls inside $15. An earlier yes never covers a 4th take: that is a new question.
6. **One paid video call at a time**: judge each clip before the next; parallel calls pay for one mistake several
   times.
7. **No person to answer** (`claude -p`, a cascade, "do it without me"): never pass a stop. Make the plan, the
   stills and drafts within the budget the task states, then stop with the plan and its price.
8. **A limit** refuses in words (exit 5: whose, which bound, what is left): tell the person and stop, do not switch
   models unasked; a manager changes limits. **An approval threshold** makes the command ask the person's team lead
   or an admin and wait for their word (up to half an hour); approved, it goes on by itself. Without a word it ends
   with the request id (`sap_`): the same command with `--approval <sap_>` once approved. Never re-ask to get past
   it.

The question (video only), as the first lines of the reply (the person's language; numbers from the run's `--estimate`):

```
Cost check: shot 2 final, seedance-2-6 720p 9:16, 8 s = 8 x $0.253/s = about $2.03 (estimate; the real cost prints
after). It buys one take; it may not be usable. Cheaper first: a 480p 5 s seedance-2-5-flash draft from the same frame, about $0.35.
This request so far: $3.80. Run the final? (yes / draft first / stop)
```

Price what was asked, or its nearest possible shape when it is impossible (4k -> seedance 1080p), next to the cheaper
route. Unit math visible, what it buys, exactly one cheaper route with its price, the request's total (the costs the
commands printed), a closed question. A "yes" covers exactly what was priced; anything larger asks again. Inside an
approved plan say one line ("running shot 2 draft, about $0.35, plan line 4") and do not ask again until the plan
changes.

```toml
[gate]
paid = "a seedance, kling or other Runware clip is paid once its task exists, even on Ctrl-C or a timeout: never kill a running video command; give its Bash call a 10-minute timeout (clips take 1-3 min); after an interruption `esteem station jobs collect --yes` fetches the clip, writes it where it was asked and settles it; never generate it again instead"
unsent = "a settle that did not reach the server is kept and sent by the next command for the same API: never run a generation again to settle one"
faces = "never send a photo of a real person (a founder, a client, a staff photo) to seedance: it refuses; animate it with omni, or recast the person in seedream from text and animate that"
refusal = "an input refusal (`InputImageSensitiveContentDetected.PrivacyInformation`: a real person in an image sent to seedance; `InputTextSensitiveContentDetected`) is free and never helped by a retry: recast the person with seedream from text, or use omni; output moderation (`Output...SensitiveContentDetected`) fails at $0: change the subject or try `sound=false`, never re-run it as is"
location = "Google's `User location is not supported` (banana, omni, lyria, gemini-tts): the prompt is fine and a retry from the same place fails the same; say so, then a VPN to a country Google serves, or a model that runs from here (sunburst, seedream for pictures; seedance for video; eleven-v4 for voice)"
takes = "`take N of this request on this machine in 24 hours` means the same request again: it is a new take, not the same clip, and the 4th stops; before a retake change the frame or the prompt; \"the same clip at a bigger size\": any new render (720p `phase=final`, `job=<generation>`, the same seed) is a new take; only `esteem station run seedance job=<draft> phase=promote` keeps the take, at 1080p: name both and price both"
never = "flare never touches people; video is seedance and omni, and through Runware kling, kling-flash, kling-4-5, minimax-h3, minimax-h3-lite, happywan and magi-2 (`references/station-video.md` [flags] kling, runware) only (offer no other video model; the Seedance versions: `references/station-video.md` [flags] versions; seedance-flash, seedance-2-6 and seedance-2-6-flash only when `esteem station models video` shows them allowed; a Runware model only when `esteem station models video` shows a Runware key for it - yours, your team's or the organisation's); no montage, captions, logos or cuts by ffmpeg: video ends at the approved clips, the edit is `elide`'s (`references/station-video-production.md`)"
spend = "`esteem station usage`: the month's spend through your sight, or a day's (`--day today`; `--by model|project|team|person|kind|key|day`, `--month YYYY-MM`); `esteem station settings limits list`: the limits you see; `esteem station models video`: the video models you may run and whose key a run uses; `esteem station jobs`: what this machine generated, each with its cost"
```

## Where to read on

```toml
[route]
images = "an image or a picture edit: `references/station-images.md` (draft or final, the model per task, prices, prompts, marks, SVG and GIF); `references/station-models.md` for the model review it cites and the registry"
video = "one clip: `references/station-video.md`; an ad, several shots, a client video, a storyboard: `references/station-video-production.md`"
voice = "speech, sound, music, transcription: [voice] and [music] below"
pdf = "a PDF too heavy to send (mail, Telegram, a Figma deck export): [pdf] below; it generates nothing and costs nothing"
predict = "where people will look first on a picture: [predict] below; free"
index = "every Station command, one line each (keys, limits, requests, fonts, the organisation's skills too): `references/station.md`"
```

```toml
[commands]
run = "one command for every medium: `esteem station run <model> \"...\" [name=value ...] --project <#handle> --yes`; the model is always named and the medium comes from it (an image, a clip, speech, a sound, music, a transcript, a changed recording); the bare word is the model's main input (the prompt of most, the recording of a transcriber), every other input is `name=value`, repeated where the model takes several (`image=a.png image=b.png`); an edit is a run with an `image=` or a `video=` given"
inputs = "`esteem station models <words>` finds the model, `esteem station models <model>` prints every input it takes with its values, the valid combinations and two examples: read it, never guess an input; a wrong one is refused by name before anything is asked (exit 2)"
promptfile = "`@brief.txt` in the prompt's place for a long prompt; `-` reads it from stdin"
cost = "`--estimate` on the run's own line (`esteem station run <model> \"<prompt>\" [phase=final] [format=svg|gif] [image=<picture>] --estimate --project <#handle>`): the price, free, nothing taken; it names its prompt and its project as a run does, reads the files it names and says what the limits would say of the request (refused, waits for an approval, what is left); `--dry-run` checks the inputs and prints the call, nothing asked"
models = "`esteem station models [image|video|speech|sound|music|transcription|audio]`: what may run, its provider, whose key your run uses and its price"
history = "`esteem station jobs`: what this machine generated (time, model, cost, prompt, files), the clips still rendering first; `esteem station jobs <id>` one generation whole; plain `esteem history` is another thing, the versions of a record"
output = "saved paths go to stdout, progress and the cost to stderr; `--json` for one object"
figma = "a made picture goes into a Figma file through a build: an .fx `image k \"file.png\"` or `svg k \"file.svg\"` line and `esteem station figma canvas build --yes`; a picture of the file edited by a model: export it (`esteem station figma canvas shot`), run the model on it, place the result the same way"
recipe = "`esteem station skills run <skill>/<recipe> --set key=value -o <dir> --project <#handle> --yes`: a skill's recipe run on this machine; it prints the estimate of its paid steps first and takes a lease a step; `--max-cost <USD>` holds the whole run's estimate"

[voice]  # each is a lease as an image's: a project, `--yes`, a line of `esteem station jobs`; the file and the text go to the vendor only
transcribe = "`esteem station run soniox memo.m4a --project <#handle> --yes > memo.txt` (wav mp3 m4a ogg flac opus, a video too; `-` reads stdin); `lang=en --json` for text, language, seconds, cost; no price question, it costs cents"
stt = "`soniox` the usual one (Soniox, $0.10/h, the cheapest), `scribe-v2` for word times, `gpt-transcribe` up to 25 MB, `gemini-transcribe` up to 14 MB; the live ones are for dictation and cost more"
say = "`esteem station run eleven-v4 \"Welcome to the tour\" -o welcome.mp3 --project <#handle> --yes` (voice Eldrin); `esteem station run eleven-v4-turbo @script.txt voice=Sarah -o vo.wav --project <#handle> --yes`; `gemini-tts` is WAV only; at most 100,000 characters a call on eleven-v4, 10,000 on the others; `esteem station run voices model=eleven-v4 --project <#handle>` lists voices (a lease settled at nothing: it names its project, no `--yes`)"
talking = "a person talking to camera with a voiceover: the voice first; then say a lip-synced talking head is a seedance-2-5-flash draft with `audio=<the line>` (proven in English and Russian, Uzbek untested), and offer the voiceover over B-roll instead; a character who must keep one voice across shots: `references/station-video.md` [one_voice]"
tags = "eleven-v4 takes audio tags in the text: `[whispers]`, `[laughs]`, `[clears throat]`, `[dazed]`: they direct the delivery"
timeline = "`esteem station run scribe-v2 line.mp3 timeline=true offset=3 --project <#handle> --yes`: the speech as timed lines, each 3 s later, for a video prompt (it costs cents)"
sfx = "`esteem station run eleven-sound-v2 \"a door creaks open slowly\" seconds=3 -o door.mp3 --project <#handle> --yes`"
clean = "a noisy recording: `esteem station run eleven-isolator take.m4a -o clean.mp3 --project <#handle> --yes` ($0.12 a minute, up to an hour, .mp3): it removes noise, it does not fix words or diction"
dub = "the same take in another voice, timing and delivery kept: `esteem station run eleven-voice-changer take.m4a voice=<id or name> -o dub.mp3 --project <#handle> --yes` ($0.12 a minute, 5 minutes at most, longer recordings split with elide); `clean=true` removes noise first; a sung take: `singing=true`, clean vocals without accompaniment"
clone = "a person's own voice: `esteem station run eleven-voice-clone Me audio=sample.m4a consent=true --project <#handle> --yes` prints its id for `voice=` of a speech and of a voice change; pass `consent=true` only when the person said the voice is theirs or its speaker agreed; it lives in the ElevenLabs account of the key the lease uses, so everyone on that key can use it; a key on a plan without instant cloning (ElevenLabs' free tier: Elim's today) is refused before the upload, naming the plan - say so, never retry; `esteem station run voices delete=Me --project <#handle> --yes` deletes it"
hold = "the price printed before a voice call and held against `--max-cost` is what the lease would hold: the characters or the seconds named, else the model's longest (a sound with no `seconds=` its 30 s, eleven-music a minute); the settle prices what the vendor reports"

[music]
gen = "`esteem station run lyria \"a 30-second upbeat jingle: marimba, light percussion, 110 BPM\" instrumental=true -o jingle.mp3 --project <#handle> --yes`: a whole song for $0.08 (.mp3 or .wav), its length only roughly kept"
exact = "an exact length: the model `eleven-music` with `seconds=20` ($0.15 a minute, 3-600 s, .mp3)"
lyrics = "lyrics in the prompt under a `Lyrics:` line with `[Verse]` and `[Chorus]`"
names = "never name an artist, band, song or album or quote real lyrics: both vendors refuse; describe genre, instruments, mood, tempo"

[pdf]  # local, free, no sign-in, no lease, no project, no network
compress = "`esteem station run convert pdf-pdf file=deck.pdf compress=true` writes `deck.compressed.pdf` beside it (`-o file|dir`, `force=true` over an existing one); the input is never written; the output path is on stdout, the report (bytes before and after, pages, images changed and left with reasons) on stderr, `--json` for one object"
profile = "`profile=light` (300 dpi, quality 80), `medium` (144 / 75, the default, fine for screens and mail), `strong` (72 / 50, strips metadata); `dpi=N` and `quality=Q` override; a `.pdfscp` from PDF Squeezer imports as is"
what = "it re-encodes and downsamples images and tidies streams; pages, text, fonts, links, bookmarks and forms stay as they were. Images it cannot handle (CMYK, indexed, masks, JBIG2, JPX) and files it cannot read whole stay byte for byte, a file with no gain or a signed one comes out as a byte copy with the reason in the report; an encrypted file or a non-PDF is refused (exit 1)"
check = "after a compression say the size before and after and, for a design deck, that the person should page through it once; the engine was checked against seven readers, but Acrobat has not seen a confidential deck, so for a client deck bound for Acrobat users ask them to look"
batch = "several files: `esteem station run convert pdf-pdf file=a.pdf file=b.pdf compress=true -o out/`; one refused file does not stop the rest (exit 1 at the end)"

[predict]  # free; run on the box's GPU
run = "`esteem station run predict <picture> kind=web|ad|app|photo area=cta=10%,70%,30%,12% --yes`: where people will look first on a picture (a web page, an ad, an app screen, a photo): each area's share of the looks, the strongest points, the overlay `<stem>.prediction.png` beside the picture (look at it before reporting); up to 8 pictures of one kind in a call (the first bare, each next `image=<picture>`); `vs=<picture>` compares two variants; `--json` one object; the project from `--project`, `ESTEEM_PROJECT` or the pulled folder"
limits = "a picture taller than 3:1 is refused: predict its first screen; a non-PNG, one over 8 MiB or 4096 px a side is prepared on this machine first"
figma = "`esteem station figma predict <kind> <frame link> --yes` does it for a Figma frame, its layers the areas"
never = "never claim clicks, conversions, CTR, recall or sales, a reading order, or an accuracy as a percentage: the map says where the eyes are likely to go first in free viewing, nothing more"

[results]
save = "save into the caller's project where it belongs (`assets/`, `public/img/...`, or the path the user names) with `-o`; never the repo root by default, never a production host"
look = "look at every image before reporting it (the Read tool shows images); say what is wrong (text, fingers, a changed face)"
remote = "if the user cannot reach this machine's files, hand them over the way the setup does, or put them in the project (`esteem work files upload <file> --project <#handle> --to <path> --yes`); locally `--open`"
report = "report the model, the real cost from stderr, the path and the request's total"

[exit]
table = "the CLI's one table, every command (`esteem --help`); the station commands use 1-6 of it; a failure is one `error: ...` line on stderr, `--json` too, stdout empty"
e1 = "1: a local file or directory problem: fix the path"
e2 = "2: the model does not take a field, a name matches nothing, or a `phase=final` clip has no `first-frame=` and no `job=`: the message says what it takes"
e3 = "3: the server or the vendor failed: read the vendor's words; a moderation refusal is not retried as is"
e4 = "4: not signed in: `esteem account status`, then `esteem account login` (a browser, nothing to paste)"
e5 = "5: not allowed: a limit, a model the person may not run, no key for its vendor; tell the user the sentence, do not switch models unasked"
e6 = "6: nothing spent: a video stop, a call over `--max-cost`, or a request left waiting for an approval: ask the person (gate rule 5)"
```
