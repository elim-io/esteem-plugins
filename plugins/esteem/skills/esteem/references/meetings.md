# esteem: meetings

Generated from the CLI by `cargo run --example skill`; edit the CLI's help, never this file. `r` reads, `w` writes (`--dry-run`, then `--yes` once the person agrees); `disk` needs a local file, `machine` the person's own machine. Flags: `esteem <command> --schema`.

- `esteem work meetings list` r: The calls you can read, newest first: 30 days, 50 rows. Start here
- `esteem work meetings get` r: One call's card: header, access basis, participants, shares and links
- `esteem work meetings transcript` r: What was said; --range a part of it, --speakers who talked and how much
- `esteem work meetings summary` r: The provider's own summary of the whole session, as markdown
- `esteem work meetings digest` r: A window of calls as one document: date, topic, overview, next steps
- `esteem work meetings people` r: Who you have been in calls with, most often first
- `esteem work meetings rename` w: Give a call its own name, or --clear it back to the session's topic
- `esteem work meetings visibility` w: Who may read a call: private or participants; --default for new calls
- `esteem work meetings split` w: Cut a call at one or more timecodes; --suggest proposes where
- `esteem work meetings merge` w: Join a call to the one beside it; the earlier one survives
- `esteem work meetings recording get` r: Where the recording is and what it holds; --passcode prints the code
- `esteem work meetings recording set` w: Record where your own copy of a recording lives
- `esteem work meetings links list` r: The calls attached to a project, a lead or a company that you can read
- `esteem work meetings links add` w: Attach a call to its work: one of --project, --lead, --company
- `esteem work meetings links delete` w: Detach one, by the `mlk_` id `links list` prints
- `esteem work meetings shares list` r: Who a call has been given to
- `esteem work meetings shares add` w: Give a call to the team or to named people; --range cuts a stretch out
- `esteem work meetings shares delete` w: Take a share back, by the `msh_` id `shares list` prints
- `esteem work meetings connection status` r: Is the sync healthy, and how much has it fetched? Exits 1 when broken
- `esteem work meetings connection connect` w: Connect a provider account; the secret comes from the environment. [admin]
- `esteem work meetings connection disconnect` w: Stop syncing, keeping the archive. [admin]
- `esteem work meetings connection sync` w: Ask for a sync now; --full or --from re-walk the archive. [admin]
- `esteem work meetings connection transfer-owner` w: Hand the integration to another member. [its owner]
- `esteem work meetings connection users list` r: Every provider user, busiest first, with the sessions each hosted
- `esteem work meetings connection users refresh` w: Re-read the account's user list and match the e-mails again
- `esteem work meetings connection users map` w: Say which member a provider user is
- `esteem work meetings connection users unmap` w: Say that a provider user is nobody here; their calls go back to private
