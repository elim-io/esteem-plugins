```toml
[google]  # `esteem apps google`, part of the `esteem` CLI: Sheets, Docs, Drive, Calendar; over the connector `esteem_apps_read` and `esteem_apps_write`
auth = "the person's own Google connection, through the server: `esteem apps connect google` gives the link once; no token on the machine (ADR-0710)"
cmd = "commands are written without the leading `esteem apps google` (`sheets tabs <id>` = `esteem apps google sheets tabs <id>`)"
output = "compact TSV/text by default (tabs between cells, newline between rows; no JSON noise), saves context tokens; `--json` on any command gives raw Google JSON"
id = "`<id>` accepts a bare id or a full Google URL (`…/d/<ID>/edit`)"
inputs = "`VALUES` / `REQUESTS` / `TEXT` accept an inline string, `@file`, or `-` (stdin)"

[thrifty]  # token-thrifty rules, important
read = "read NARROW ranges, never whole sheets: `\"Sheet1!A1:D50\"`, not `\"A:Z\"`"
write = "big tables: write from `@file.tsv`, not a giant inline arg"
templating = "docs templating: `docs replace`, don't fetch + diff the whole doc"
formula = "a single formula/cell: `sheets formula`, don't round-trip the table"

[sheets]
tabs = "`sheets tabs <id>`: gid, title, rows x cols (tab-separated)"
read = "`sheets read <id> \"Sheet1!A1:D\"`: TSV; `--formulas` gives =FORMULAS, not values"
write = "`sheets write <id> \"Sheet1!A1\" $'a\\tb\\nc\\td'`: TSV in; `@grid.tsv`: whole table from a file; `'[[\"x\",1,true]]'`: typed JSON 2D"
append = "`sheets append <id> \"Sheet1!A1\" $'new\\trow'`: append rows after the table"
formula = "`sheets formula <id> \"Sheet1!E2\" \"=SUM(A2:D2)\"`"
clear = "`sheets clear <id> \"Sheet1!A1:D\"`"
create = "`sheets create \"Title\"`: prints id, url"
add_tab = "`sheets add-tab <id> \"2026\"`: prints gid"
batch = "`sheets batch <id> @requests.json`: raw spreadsheets.batchUpdate; takes a bare `[...]` requests array or a full `{\"requests\":[...]}` body; for merges, formatting, conditional rules, freezing, etc."
entered = "writes default to USER_ENTERED so `=FORMULA()`, numbers and dates parse; `--raw` stores strings literally"
types = "TSV input makes every cell a string (USER_ENTERED interprets it); use JSON 2D input when you need explicit numbers/bools"

[model]  # a spreadsheet that is a model (a financial model, a forecast, many tabs of formulas): read it as one, never range by range
map = "`sheets model <id>`: the whole file in one look - each tab, its sections, its lines (`*` = a line of values), the tabs it reads; read once a version (two calls), then from `~/.cache/esteem/sheets` (one small call); `--fresh` reads again"
tab = "`sheets model <id> \"P&L\"`: the tab's lines, each its formula once for its run of columns over names: `Выручка [₽] J:BQ =SUM({Выручка/Подписка Week}:{Выручка/Pro})`; the run most lines share (the years) said once on top; `--values` adds each line's shown values, `--cols BS:BX` narrows them"
line = "`sheets model <id> \"P&L!Выручка\"`: one line - its runs with the first cell in A1, its values by column title, what it reads, who reads it"
find = "`sheets model <id> --find LTV`: the lines whose name or section holds the words, every tab"
names = "`{Line}` the same column, `{Tab!Line}` another tab, `{@}` its own row, `[-1]` a column left, `[$D]` a fixed column, `[$J:$BQ]` a span of one row, `{A}:{B}` the rows between; a label twice in a tab reads `Section/Label`, then `Label r72`; no label `r72`; `Sep-26..Aug-31 (x60)` = rows of one formula, `↓` = moves down the block (`K↓:BQ` starts a column later each row), `1→` = a number counting up cell by cell"
set = "`sheets set <id> \"P&L!Выручка\" \"=SUM({Выручка/Подписка Week}:{Выручка/Pro})\" --dry-run`: shows was, now and the first and last cell in A1; without `--dry-run` writes the line's run (or `--cols J:K`) in one request, reads every tab again, prints the changed cells by tab, the new error cells and the changes on dashboard or checks tabs; a new error cell puts the old cells back and exits 1 (`--keep` keeps it); a value instead of a formula fills the cells (a value line: `sheets set <id> \"Assumptions!Горизонт\" 48`)"
comments = "before reworking a model read what people asked of it: `drive comments <id>` names each comment's line ([drive] comments)"
flow = "read the map, then the tab, then write by names with `--dry-run` first; one line of rows of one formula is written row by row (`set` names one row)"

[docs]
read = "`docs read <id>`: plain text (`--json` for structure)"
append = "`docs append <id> \"text to add\"`: add to the end"
replace = "`docs replace <id> \"{{name}}\" \"Maria\"`: replace ALL occurrences, swap specific text / fill a template; `--match-case`"
update = "`docs update <id> notes.md` (file path or `-` stdin): REWRITE the whole doc from Markdown; Drive re-converts in place, so the doc id/URL stay the same while content + formatting (headings, bold, lists, tables, links) are fully replaced (\"переписать целиком из md\")"
import = "`docs import notes.md --title \"Q3 Notes\"`: a NEW doc from Markdown (Drive converts)"
clear = "`docs clear <id>`: empty the body"
create = "`docs create \"Title\"`: prints id, url"
batch = "`docs batch <id> @requests.json`: raw documents.batchUpdate; surgical / styled edits (insert at index, delete a range, format runs, tables, images)"
markdown = "`update`/`import` let Drive do the conversion; don't parse markdown yourself"
middle = "there is no \"insert markdown into the middle of an existing doc\" primitive: edit the source .md and `docs update`, or `batch` with explicit structural requests"

[drive]  # find, share, permissions, delete
find = "`find \"Q3 Budget\"`: prints id, kind, name, url (also `drive find …`); `find \"Roadmap\" --type doc` filters, sheet | doc | vid"
vids = "Google Vids (docs.google.com/videos/d/<id>) are Drive files of kind `vid`: `find \"Recording\" --type vid`, `drive share|perms|rm` take their id or link; no editing API, the content is not readable"
ls = "`drive ls https://drive.google.com/drive/folders/<id>`: a folder by id or folder URL, `root` = My Drive; prints id, kind, name, url; folders first, `--limit 100`"
comments = "`drive comments <id>`: the open comments of a Doc or a Sheet with their replies (`--all` adds resolved ones): `[id] author · Выручка!AB22 Реклама брендов [Jan 29]`, `> the text it quoted`, the comment, `  ↳ author: reply`; a Sheet's cell comes from its xlsx export (no API gives it) and is named as `sheets model` names lines; a Doc's place is its quoted text; `--json` = Drive's fields plus `cell`, `line`, `column`"
share = "`drive share <id> [scope] [--role R] [--notify]`: scope = who, `--role` = how; `<id>` is id or URL"
anyone = "`share <id> --anyone`: ALL, anyone with the link"
domain = "`share <id> --domain acme.co`: ORGANIZATION, the whole domain"
user = "`share <id> --user maria@acme.co`: PRIVATE, a specific user; repeatable: `--user a@x.co --user b@x.co --role editor`"
combine = "scope flags combine freely in one call; each becomes its own grant"
roles = "`editor` (writer), `commenter` (default), `viewer` (reader): `share <id> --user maria@acme.co --role viewer --notify`"
notify = "notifications are off by default: users get silent access unless `--notify`"
owner = "sharing with the file's owner is a no-op (returns the existing owner grant)"
perms = "`drive perms <id>`: prints permId, type, role, who"
rm = "`drive rm <id>`: to trash (recoverable in Drive); `rm <id> --hard`: permanent delete, irreversible"

[calendar]  # the person's own Google Calendar; nobody is invited and nobody is mailed (sendUpdates=none), except the guests named by `add --attendee`
list = "`calendar list`: id, summary, accessRole, primary, timeZone of every calendar on the list"
events = "`calendar events --from 2026-11-23 --to 2026-11-30`: id, start, end, summary, status, transparency; `--json` prints the whole event resources (attendees with email and responseStatus, location, description, conferenceData, htmlLink), the TSV only those six fields; recurring events expanded, by start; times in the calendar's zone with the offset, an all-day event shows its date; --from defaults to now, --to is exclusive; a bare date or YYYY-MM-DDTHH:MM is read in the calendar's zone; `--calendar a@elim.io` (default primary), `--limit 100` (pages followed up to it)"
add = "`calendar add --title \"Deep work\" --start 2026-11-24T10:00 --end 2026-11-24T12:00`: prints id, htmlLink; a wall time is read in `--tz` (default Europe/Moscow), RFC 3339 with an offset as is; `--description`, `--location` (a place or a Zoom link), `--color 1-11`, `--calendar`; no attendees unless `--attendee x@elim.io` (repeatable): then Google mails each one the invitation (sendUpdates=all), so only when the person asked to invite them; `--dry-run` shows them first"
import = "`calendar import @events.json`: MANY events in one call, never a loop of `add`; a JSON array of Calendar event resources (`{\"summary\":..,\"start\":{\"dateTime\":\"2026-11-24T10:00:00+03:00\"},\"end\":{..},\"colorId\":\"5\",\"transparency\":\"transparent\"}`), @file or `-`; prints id, start, summary a line; a failed one goes to stderr with its position, the rest are still added, then exit 1; `attendees` and `conferenceData` are removed (a stderr line says so), nobody becomes a guest"
all_day = "an all-day event: `\"start\":{\"date\":\"2026-11-24\"},\"end\":{\"date\":\"2026-11-25\"}`; the end date is EXCLUSIVE (the day after the last day)"
rm = "`calendar rm <event id>`: deletes it, nobody mailed; `--calendar`"
scope = "a connection made before the calendar scope answers 403 on calendar: `esteem apps connect google` once more"

[flow]  # typical: locate, inspect, act (read narrow, write narrow)
locate = "`find \"Projects\" --type sheet`"
inspect = "`sheets tabs <id>`, then the header row only: `sheets read <id> \"Projects!A1:F1\"`"
act = "`sheets append <id> \"Projects!A1\" $'NewCo\\tActive'`"

[errors]
exit = "non-zero exit on failure, message on stderr (`error: Google API 403: …`)"
auth = "the person's own Google connection, through the server: `esteem apps connect google` gives the link once; no token on the machine (ADR-0710)"
forbidden = "403 usually means the relevant API isn't enabled or the file isn't shared with the authenticated account"
```
