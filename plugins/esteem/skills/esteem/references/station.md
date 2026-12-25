# esteem: station

Generated from the CLI by `cargo run --example skill`; edit the CLI's help, never this file. `r` reads, `w` writes (`--dry-run`, then `--yes` once the person agrees); `disk` needs a local file, `machine` the person's own machine. Flags: `esteem <command> --schema`.

- `esteem station models` r: The models you can run, with their price; `models <model>` is its inputs
- `esteem station run` w machine: Run any model: `run <model> ["<prompt>"] [name=value ...]`
- `esteem station jobs collect` w machine: Collect the clips left rendering at a vendor (a stopped run, `run --no-wait`) into their files and s...
- `esteem station jobs list` r: The organisation's generations you see (yours, your team's, everyone's), newest first: whose, for wh...
- `esteem station jobs review` w: Put a generation up for review, approve or reject it, or comment on it (at a moment of a clip)
- `esteem station jobs reviews` r: The generations put up for review that you see, newest first, with their comments
- `esteem station jobs cut` w machine: Put a cut up for review (elide's `preview --review`): the file stays here, the server names it by it...
- `esteem station usage` r: A month of Station's spend through your sight, by model, project, person or day
- `esteem station skills list` r: The skills you see: whose, their version, the version here
- `esteem station skills get` r: One file of a skill: `<skill>` (its SKILL.md) or `<skill>/<path>`
- `esteem station skills versions` r: A skill's kept versions, newest first
- `esteem station skills run` w machine: Run a recipe here: `<skill>/<recipe>`, a skill with one recipe, or a .toml
- `esteem station skills delete` w: A skill deleted with its versions (its author, an Owner or Admin)
- `esteem station brands list` r: The organisation's brands, or one project's (`--project prj_...`)
- `esteem station brands get` r: One brand: its project, folder, kit, colours, logos and fonts
- `esteem station brands create` w: A new brand
- `esteem station brands update` w: Change a brand: a list given replaces the whole list
- `esteem station brands delete` w: Delete a brand (its project, folder, kit and fonts stay)
- `esteem station fonts list` r: The library you see: each family, its files, tags, licence, who sees it
- `esteem station fonts share` w: Who sees a family: `--public` everyone, `--private` the people named
- `esteem station fonts delete` w: Delete a family and its files from the library, for good
- `esteem station settings keys list` r: The keys you see
- `esteem station settings keys set` w: Set a vendor's key, read from stdin: `esteem station settings keys set openai --yes < key.txt`
- `esteem station settings keys delete` w: Delete a key (`pky_`)
- `esteem station settings limits list` r: The limits you see, broadest first
- `esteem station settings limits set` w: Set one target's limit whole
- `esteem station requests list` r: The requests: yours, and as a decider the others' of seven days
- `esteem station requests get` r: One request; a skill's with every file it would publish
- `esteem station requests approve` w: Approve a pending request that is not yours
- `esteem station requests decline` w: Decline a pending request that is not yours
