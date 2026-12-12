# esteem: station

Generated from the CLI by `cargo run --example skill`; edit the CLI's help, never this file. `r` reads, `w` writes (`--dry-run`, then `--yes` once the person agrees); `disk` needs a local file, `machine` the person's own machine. Flags: `esteem <command> --schema`.

- `esteem gen` w machine: Make an image under a lease of your project's limits: the vendor called from here with the key the l...
- `esteem models` r: The models you can run, by medium, with their price
- `esteem keys list` r: The keys you see
- `esteem keys set` w: Set a vendor's key, read from stdin: `esteem keys set openai --yes < key.txt`
- `esteem keys delete` w: Delete a key (`pky_`)
- `esteem limits list` r: The limits you see, broadest first
- `esteem limits set` w: Set one target's limit whole
- `esteem requests` r: Airlock's requests: yours, and as a decider (an admin, a team lead) the others' of seven days
- `esteem decide` w: Approve (`--approve`) or decline a pending request that is not yours
- `esteem usage` r: A month of Station's spend through your sight, by model, project, team, person, kind, key or day
- `esteem predict` w disk: Where people will look on a picture (a web page, an ad, an app screen, a photo), on the box's GPU; f...
- `esteem fonts list` r: The library you see: each family, its files, tags, licence, who sees it and who added it
- `esteem fonts share` w: Who sees a family: `--public` the whole organisation, `--private` its author, owners, admins and the...
- `esteem skill list` r: The skills you see: whose, their version, the version here
- `esteem skill show` r: One file of a skill: `<skill>` (its SKILL.md) or `<skill>/<path>`; with no name, the list
- `esteem skill history` r: A skill's kept versions, newest first
- `esteem skill rm` w: A skill deleted with its versions (its author, an Owner or Admin)
- `esteem skill requests` r: The requests to publish that wait (Owners and Admins); with a name, what it would publish
- `esteem skill approve` w: A request published as you read it (Owners and Admins)
- `esteem skill decline` w: A request declined (Owners and Admins), or your own taken back
