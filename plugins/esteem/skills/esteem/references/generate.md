# Generating: images, the models, the month's spend, predict

Station (Esteem's generation, from Enchime): a generation runs from the person's machine under a lease of their
project's limits. The prompt and the pictures never reach the server; it sees the ask and the vendor's usage.

## Before a paid run

1. Price from the registry, never from memory: `esteem models --search "<words>"` (best first, each with its price),
   then `esteem models --model <key> --json` for one model's whole card: what a run does (`hints.spends`, a draft
   lane, a final one) and what it can be asked for (sizes, qualities, `max_n`, formats).
2. An image runs without asking: name the price in one line, run it, report the cost the command prints.
3. A project is always named: `--project <#handle|prj_>`, else `ESTEEM_PROJECT`, else the folder `esteem pm
   projects pull` made. None: the command refuses with the person's recent projects; ask which, never guess.
4. Past a limit the server refuses and names the limit in words: tell the person, stop.
5. Past an approval threshold the command asks the person's team lead or an admin and waits for their word (up to
   half an hour); approved, it goes on by itself. Without a word it ends with the request id (`sap_`): asked again
   with `--approval <sap_>` once approved. Never re-ask to get past it.

## Commands

- `esteem gen "<prompt>" -m <model> -s <size> -q <quality> -n <count> --phase draft|final --project <#handle> --yes
  -o <dir>`: the files in `-o`, one line of cost. Draft is the default.
- `esteem models [image|video|speech|sound|music|transcription|audio]`: what may run, with its price.
- `esteem usage [--month YYYY-MM] [--by model|project|team|person|kind|key|day]`: the month through the reader's
  sight.
- `esteem predict <picture.png> --kind web|ad|app|photo [--project <#handle>] --yes`: where people will look first, on
  the box's GPU; free; the result saved beside the picture as JSON.

## A settle that did not arrive

The vendor's usage is sent after the call; when the server cannot be reached it is kept and sent by the next
command for the same API. Never run a generation again to "settle" one.
