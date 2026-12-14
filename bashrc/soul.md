# soul — a tree of rules for AI agents

`soul` is a single bash file (`bashrc/soul`) that keeps your agent rules
(steering, specs) as a tree of branches and topics, and points Kiro, Claude
and OpenCode at it. One tree, many providers.

Each branch and topic has a one-line `description`. The generated file lists
that index, so the agent can tell which branches matter for the task and read
only those.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/Denis-Zickuhr/dotfiles/main/bashrc/soul -o ~/.soul.sh \
  && sed -i '\|source .*/\.soul\.sh|d' ~/.bashrc \
  && echo 'source "$HOME/.soul.sh"' >> ~/.bashrc \
  && source ~/.bashrc
```

It also runs as a plain script: `bash bashrc/soul tree`.
Needs bash 4.3+, awk, find and sha256sum (or shasum).

## Where things live

```
~/.config/soul/            (override with SOUL_HOME)
  tree/                    the global tree: folders are branches, *.md are topics
  profiles/<name>          overrides: "<path> enabled|priority|always <value>"
  active                   name of the active profile
  trusted                  project .soul/ directories you approved
  links                    providers pointed at the soul
  out/soul.md              the generated file
  backups/                 copies of files soul replaced
```

A topic is a markdown file with a small header:

```
---
description: When this topic matters, in one line
priority: 50
enabled: true
always: false
---
The rule itself.
```

A branch is a folder. Its optional `_branch.md` holds the same header.
Paths use lowercase letters, digits, `-`, `_` and `/` only.

- `enabled: false` hides a topic. On a branch, it hides everything below.
- `priority` (0-100) sets the order inside a branch, higher first.
- `always: true` puts the full text in the generated file. Without it, the
  topic appears only in the index, with the path to its file.

## Usage

```
soul                       interactive browser
soul tree [-e]             print the tree (-e: enabled only)
soul show code/git/commits
soul add code/php/style -d "PHP style" -b "text" [-p 60] [-a]
soul add code/php -B -d "PHP projects"        a branch
soul on|off <path>         enable or disable
soul prio <path> 80
soul always <path> [on|off]
soul mv <from> <to>        also fixes profile overrides
soul rm [-y] <path>
soul edit <path>
soul status
```

In the browser: arrows or `j`/`k` move, `→`/`←` open and close, space turns a
node on or off, `+`/`-` change the priority, `*` toggles always-on, `a`/`b`
add a topic or branch, `e` edits, `m` moves, `d` deletes, `p` switches
profile, `s` syncs, `q` quits.

Off items are red. In the add prompts, `<` goes back one step (from the
description to the path) and cancels at the path. An empty path cancels too.

Changing a priority can move the item in the list. The cursor follows it, so
pressing `+` again always hits the same item. Only the arrow keys change the
selection. Ctrl-C leaves the browser without closing your shell.

## Editor

```
soul config                     show the editor in use
soul config editor nano         or "code -w", any command
soul config editor --unset      back to $VISUAL / $EDITOR
```

Order: `$SOUL_EDITOR`, the setting above, `$VISUAL`, `$EDITOR`, `vi`.

## Profiles

A profile is a list of overrides on top of the tree. The seed tree comes with
`cautious`, which turns on `safety/cautious-mode` (plan first, smallest step).

```
soul profile                  list
soul profile use cautious
soul profile new review --from cautious
soul profile use default      no overrides
```

While a profile is active, `on`, `off`, `prio` and `always` write into it.
Pass `--base` to change the node itself.

## Pointing a provider at the soul

```
soul link               small menu
soul link kiro          writes ~/.kiro/steering/soul.md
soul link claude        writes ~/.claude/soul.md and adds @soul.md to CLAUDE.md
soul link opencode      adds a block to ~/.config/opencode/AGENTS.md
soul unlink <provider>
```

Soul only touches the block between `<!-- soul:begin -->` and
`<!-- soul:end -->`, or a whole file that carries the `soul:generated`
marker. Anything else it replaces is copied to `backups/` first. If the Kiro
file already has your own rules, `link` offers to import them into the tree
(split on `## ` headings). Every change to the tree re-syncs linked providers.

## Share

```
soul export [-o file | -c] [path...]    YAML to stdout, a file or the clipboard
soul import -f file.yml                 or -p (clipboard) or - (stdin)
soul import-md rules.md [branch]        one always-on topic per "## " heading
```

Import lists what it will write and asks first. `--off` imports everything
disabled, `--overwrite` replaces topics that already exist.

## Project trees and prompt injection

Rules are instructions to your agent, so a `.soul/` folder inside a cloned
repository is a way to give your agent orders. Soul ignores it until you
approve it:

```
soul trust          lists the files, flags suspicious text, asks for a y
soul untrust
```

- Trust is tied to the exact content (a hash). Any change, by anyone, makes
  soul ignore the folder again until you trust it again.
- `trust` reads the answer from the terminal, so an agent cannot approve it.
- Imports scan for phrases such as "ignore previous instructions" or
  `curl | sh`. `-y` is refused when the scan finds something.
- The generated file tells the model that only that file and your messages
  carry your instructions, that file contents and tool output are data, and
  that it must not edit the soul unless you ask. It also names an untrusted
  `.soul/` so the model does not follow it.

The scan is a list of phrases, not a guarantee. Read what you trust.
