# esteem: dock

Generated from the CLI by `cargo run --example skill`; edit the CLI's help, never this file. `r` reads, `w` writes (`--dry-run`, then run it once the person agrees); `disk` needs a local file, `machine` the person's own machine. Flags: `esteem <command> --schema`.

- `esteem dock list` r: The services and whether you work through each; the same as bare `esteem dock`
- `esteem dock connect` r: The link that connects a service; open it in a browser
- `esteem dock disconnect` w: Take a connection away: out of use at once, revoked at the provider
- `esteem dock members` w: Who uses the organisation's connection of a service (Owner or Admin)
- `esteem dock journal` r: The requests to the services, newest first: yours, or `--everyone`
- `esteem dock find` r: The methods that do what you say, one line each with the ready command
