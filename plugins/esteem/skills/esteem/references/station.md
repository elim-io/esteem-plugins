# esteem: station

Generated from the CLI by `cargo run --example skill`; edit the CLI's help, never this file. `r` reads, `w` writes (`--dry-run`, then `--yes` once the person agrees); `disk` needs a local file, `machine` the person's own machine. Flags: `esteem <command> --schema`.

- `esteem station models` r: The models you can run, by words or by medium, with their price; `models <model>` is its inputs
- `esteem station run` w machine: Run any model: `run <model> ["<prompt>"] [name=value ...]`, checked against the model's schema befor...
- `esteem station jobs` w machine: What this machine ran; `jobs <id>` one run; `jobs --yes` collects what a stopped run left at the ven...
- `esteem station usage` r: A month of Station's spend through your sight, by model, project, team, person, kind, key or day
- `esteem station skills list` r: The skills you see: whose, their version, the version here
- `esteem station skills show` r: One file of a skill: `<skill>` (its SKILL.md) or `<skill>/<path>`; with no name, the list
- `esteem station skills history` r: A skill's kept versions, newest first
- `esteem station skills run` w machine: Run a recipe on this machine: `<skill>/<recipe>`, a skill with one recipe, or a local .toml; checked...
- `esteem station skills rm` w: A skill deleted with its versions (its author, an Owner or Admin)
- `esteem station skills requests` r: The requests to publish that wait (Owners and Admins); with a name, what it would publish
- `esteem station skills approve` w: A request published as you read it (Owners and Admins)
- `esteem station skills decline` w: A request declined (Owners and Admins), or your own taken back
- `esteem station brands list` r: The organisation's brands, or one project's (`--project prj_...`)
- `esteem station brands show` r: One brand: its project, folder, kit, colours, logos and fonts
- `esteem station brands new` w: A new brand
- `esteem station brands set` w: Change a brand: a list given replaces the whole list; `--no-project`, `--no-folder`, `--no-kit` clea...
- `esteem station brands rm` w: Delete a brand (its project, folder, kit and fonts stay)
- `esteem station fonts list` r: The library you see: each family, its files, tags, licence, who sees it and who added it
- `esteem station fonts share` w: Who sees a family: `--public` the whole organisation, `--private` its author, owners, admins and the...
- `esteem station settings keys list` r: The keys you see
- `esteem station settings keys set` w: Set a vendor's key, read from stdin: `esteem station settings keys set openai --yes < key.txt`
- `esteem station settings keys delete` w: Delete a key (`pky_`)
- `esteem station settings limits list` r: The limits you see, broadest first
- `esteem station settings limits set` w: Set one target's limit whole
- `esteem station requests list` r: Airlock's requests: yours, and as a decider (an admin, a team lead) the others' of seven days
- `esteem station requests decide` w: Approve (`--approve`) or decline a pending request that is not yours
