Conventions for the user-facing surface of the `beegfs` CLI: output streams, structured output,
errors, exit codes, commands, flags, help text, and message tone. This supplements the project-wide
Go coding standards (`CONTRIBUTING.md`); where they overlap, those are authoritative.

Where the code is the clearer reference this guide names the symbol (e.g. `cmdfmt.Printomatic`) and
leaves you to find it, rather than linking a file and line that goes stale silently.

## Architecture

- The backend (`ctl/pkg/ctl/…`) returns data and errors; it must never print or call `os.Exit`. It
  is an importable library.
- The frontend (`ctl/internal/cmd/…`) prints. A command returns an `error` — optionally a
  `util.CtlError` carrying an exit code — and only `Execute()` prints it and sets the process exit
  code.

## Output streams

Pick the stream deliberately:

- **stdout** is for results a script might parse: rows and JSON via `cmdfmt.Printomatic`, or
  free-form human results via `fmt.Print*` (in which case you must also provide JSON — see below).
- **stderr** is for everything else — status, progress, warnings, hints, confirmations — via
  `cmdfmt.Printf`. Errors go there too: return them and let `Execute()` print them behind an
  `Error: ` prefix.

A per-item result (one node's/file's/target's outcome, success *or* failure) is stdout content,
sitting with the other results. stderr is for operational messages about the run itself (can't
connect, can't read config, "skipping…"). A command's overall failure is a returned error, never
printed content.

Litmus: with `--output=json`, `beegfs <cmd> >out.json` leaves only parseable JSON in the file;
status, warnings, and errors still reach the terminal.

## Structured output (tables & JSON)

- Row/tabular output uses `cmdfmt.Printomatic`, which provides
  `--output table|json|json-pretty|ndjson`, `--columns`, `--page-size`, and `--sort` for free. Don't
  hand-roll rows with `fmt` — that silently drops `--output`.
- Non-tabular output (nested reports) is modelled once and rendered two ways — human text and
  `json.Marshal` — so the two can't drift. Give any status enum a `MarshalJSON` so it serializes to a
  stable string (see Enums). `health check` is the reference. A command that prints human results with `fmt` owns
  its own `--output json` path.
- Column names are lowercase `snake_case`; they double as JSON keys, so keep them stable.

## Enums

A `String()` a user reads is a display name, not a sentence: it returns the variant in lowercase
`kebab-case` with no spaces, underscores, angle brackets or trailing numeric value — `needs-resync`,
`buddy-mirror`, `not-supported`, never `NeedsResync`, `Buddy Mirror`, `<invalid>` or `Not Supported
(4)`. Acronyms are not special-cased: `tcp`, `rdma`, `raid0`.

This is the same casing as the flag values a user types and the column names they sort by, so one
rule covers everything a user reads or types. It is also why enums need no exceptions for the places
a display string doubles as something else — `LegacyId.String()` builds `m:1` straight from
`NodeType.String()`, the kernel client's ping ioctl passes it through, and generated aliases like
`buddy_group_meta_1_2` embed it as-is. Under a capitalized convention each of those had to lowercase
it again by hand, which is a coupling waiting to break.

- Name the zero/sentinel variant in the enum and render it as that name — `invalid`, `unknown` or
  `unspecified`, whichever the constant is called.
- A value matching no variant is the one place a number belongs: `unknown(<n>)`. An impossible value
  stays diagnosable without putting a number in front of every good one.
- Give the enum a `MarshalJSON` returning `String()`. `Printomatic` hands row values straight to
  `json.Marshal`, so an enum without one is a word in the table and a bare integer under
  `--output=json`.
- A value composed of two enums joins them with `/` — `FileState` renders as
  `locked-read-write/auto-restore`.
- Where two enums describe the same thing, share one vocabulary rather than inventing a second.
  `EntryType` prints `file`/`directory`/`symlink`/`block`/`char`/`fifo`/`socket` because that is
  what the `type ==` clause of `--filter-files` already accepts, so a type read out of `entry info`
  can be pasted into a filter.

### Accepting an enum as input

Anything the CLI prints must be typeable back in. An enum parser accepts the exact `kebab-case` form
plus its `snake_case` and no-separator spellings, all case-insensitively, so `needs-resync`,
`needs_resync`, `needsresync` and `NeedsResync` all select the same value. Recommend the printed
form in help and docs; the rest exist so nobody is caught out by a habit or an older script.

Get that from the helpers in `common/beegfs` rather than by hand: `NormalizeEnumInput` folds the
spellings, `MatchEnumInput` picks a variant out of a set, and `EnumInputMatches` tests one variant
plus extra aliases. They compare against the variant's own `String()`, so adding a variant makes it
typeable with no parser edit and the accepted input can't drift from the display form.

- Never drop a token an enum used to accept. Pass it to `EnumInputMatches` as an alias — `mirrored`
  for `buddy-mirror`, `read-lock` for `locked-read`, `auto` for `auto-restore`, the raw `0`-`7` for
  `--data-state`. Renaming what users type is a breaking change; accepting a second spelling isn't.
- Aliases are required where the two forms name different things: `read-lock` says what is *blocked*
  and `locked-read` says what is *locked*, so no normalization can derive one from the other.
- Help and error messages advertise the display form, since that's what the user just read in the
  output; build them from `String()` so they can't go stale. Mention legacy tokens as also-accepted
  rather than leading with them.
- Single-word enums (`NodeType`) need only case folding — don't reach for `NormalizeEnumInput`
  there, or separator noise like `me_` starts matching a prefix.

### Not enum output

Two things look like enum output and follow their own rules:

- **Error enums.** `OpsErr` and `StorageBenchError` implement `error`, so their `String()` is an
  error message and follows the Errors section, not this one.
- **Values crossing a boundary.** A wire, ABI or third-party field keeps its own literal even when
  the display form now happens to match it — the license server's `net_proto` parameter spells out
  `"tcp"` and `"rdma"` rather than calling `NicType.String()`. Pinning an external contract to a
  display string is how a cosmetic change becomes a protocol break.

Litmus: the table and `--output=json` show the same word for a given value; that word has no spaces,
no capitals and no digits unless the value is genuinely out of range; and pasting it back into the
flag it came from works.

## Errors

Go's error conventions apply; the CLI adds a few because `Execute()` post-processes every returned
error.

- Lowercase fragment, no trailing punctuation, wrapped with `%w` (never `%v`). Proper nouns and
  acronyms (`BeeGFS`, `RST`, `SQL`) stay capitalized.
- `Execute()` already prepends `Error: `, so don't start a string with `error`, and don't stack
  `failed to`/`unable to`/`error` fragments. One leading `unable to` at the top level is fine;
  repeating it in the wrapped cause is not.
- Wrap only to add information the cause doesn't already carry; otherwise `return err`. Shared helpers
  such as `config.ManagementClient()` already return specific messages — add just the operation, not
  a re-description.

## Exit codes

Return non-zero results with `util.NewCtlError(err, code)` using the named `util.CtlExitCode`
constants, never raw integers. A new code must be added to the enum (with a `String()`) and listed in
the root help's "Exit Codes" section before use.

## Commands

- `Short`: imperative, capitalized, no trailing period — `"List buddy groups"`, not `"Lists the
  buddy groups."`. Group commands use `"Manage …"`.
- `Long`: full sentences expanding on `Short` (behavior, defaults, caveats); destructive commands
  state the risk. Written in the help format below.
- `Example`: every non-trivial command has one — an `Example: ` label, a capitalized description with
  no trailing punctuation, a blank line, then the command indented two spaces with a bare `beegfs`
  (no `$`). The blank line is required, or the renderer collapses the command onto the description:

  ```
  Example: List all targets in a specific pool

    beegfs target list --pool 2
  ```

- `Use` matches the `Short` verb. Assign every top-level command a Cobra group.
- Commands are root-only by default; add the `authorization.AllowAllUsers` annotation for read-only
  commands safe for any user, and `health.SkipAlerts` where trailing health alerts would be redundant
  (e.g. `version`).

## Flags

- Names are lowercase `kebab-case` and env-var-friendly (each maps to `BEEGFS_<FLAG>`). Prefer long
  flags; add a short flag only when it's genuinely common.
- Flag *values* are lowercase `kebab-case` too (`json-pretty`, `read-write-lock`), which is also how
  enums print, so a value read out of the output can be typed straight back into a flag (see Enums).
- Descriptions are capitalized and end with a period — deliberately the opposite of `Short`.
- Use the shared BeeGFS pflag types (`common/beegfs`) for BeeGFS values (node types, entity IDs, …),
  and standard `pflag` otherwise. Reach for `bflag` only when a command wraps an external CLI utility
  (e.g. `copy`).
- Hide a flag or command only for a stated reason (note it in a comment): developer-only,
  support-only by design, or dangerous-without-guidance (documented in `Long`, guarded by `--yes`).
  Don't hide something merely to deprecate it — use Cobra's `Deprecated`.

## Messages

Confirmations, warnings, notes, and progress all go to stderr via `cmdfmt.Printf`.

- Confirmations: `"<Noun> <past-tense>: <id>"` for object lifecycle (`"Pool deleted: 2"`);
  `"Successfully <verb-ed> …"` for other actions. Not `"Success: …"` or `"… complete."`.
- Warnings: `WARNING: ` (all caps) followed by a normal sentence.
- Notes: `Note: ` is only for a runtime aside — a caveat about the output that's outside what the
  user asked for (e.g. quota values may be slightly stale). Never use `Note:` in help text; the whole
  block is already explanatory, so the label distinguishes nothing.
- Progress/status: plain sentences (`"Starting storage benchmark…"`), never on stdout.

## Help-text format

`Long` and flag descriptions use a lightweight markdown-like source that is re-wrapped to the
terminal width when help is rendered:

- A blank line is a paragraph break; single line breaks within a paragraph collapse to spaces, so you
  can wrap the source freely.
- Indented lines are preserved verbatim — use leading spaces for command/example blocks.
- Bullet lists (`-`, `*`, `•`, `1.`) are preserved.
- A line ending in `\` forces a break; a line ending in `:` starts a labeled block; tabs are stripped
  from flag usage.

## Terminology

Canonical terms for user-facing strings (code identifiers are out of scope). Most of this is
project-wide rather than CLI-specific, and would be better kept in a shared project style guide if
one is created.

| Use | Not |
|-----|-----|
| node — `metadata`/`storage`/`management node` | "server", "daemon" (except `stats`, which keeps "server") |
| Remote Storage Target (RST) for the feature (`remote target` casually); BeeGFS Remote for the service | "BeeRemote" |
| buddy group in prose (`mirror` is the command name) | "storage mirror", "buddy mirror group" |
| delete (permanent) / clean up (verb, for transient artifacts) | mixing delete / remove / cleanup |
| I/O | "IO" |
| filesystem | "file system" |

The CLI standardizes on *node* (not server/service) and one-word *filesystem*; this intentionally
differs from the user docs, so don't "reconcile" it back.

## Review checklist

- [ ] Streams: results → stdout (`Printomatic`, or `fmt` plus a JSON path); everything else → stderr (`cmdfmt.Printf`).
- [ ] Backend returns data/errors — no printing, no `os.Exit`.
- [ ] Enums: `String()` is lowercase `kebab-case` with a matching `MarshalJSON`; only error enums differ.
- [ ] Enum input goes through `NormalizeEnumInput`/`MatchEnumInput`/`EnumInputMatches` and keeps every previously accepted token as an alias.
- [ ] Errors: lowercase, no trailing punctuation, `%w`, no leading/stacked `error`/`failed to`/`unable to`.
- [ ] Exit codes via named `util.CtlExitCode` constants.
- [ ] `Short`: imperative, no period. Flag descriptions: capitalized, with a period.
- [ ] `Example:` present for non-trivial commands, with the required blank line.
- [ ] `Use` verb matches `Short`; root-only unless `authorization.AllowAllUsers`.
- [ ] Flags: `kebab-case`, env-var-friendly; shared BeeGFS pflag types (`bflag` only when wrapping an external CLI).
- [ ] Messages: `"<Noun> …: <id>"` / `"Successfully …"`; `WARNING: `; `Note:` only for runtime asides.
- [ ] Canonical terminology throughout.
