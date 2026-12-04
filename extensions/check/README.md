# git check

## Description

`git check` runs commands you define over the files you changed, one run per file. It can also run automatically before `git commit`, `git push` and some extensions, and abort the command when a check fails.

Checks are stored per repository. By default they live in your user config, keyed by the `origin` URL. They can also live in the repo, in `.git.extension/check.yml`, so they can be versioned.

## Usage

```bash
git check                      # run all checks over changed files (staged, unstaged, untracked)
git check -s                   # staged files only
git check -b                   # files in commits not yet on the upstream
git check -n phpstan           # run one check
git check run path/to/file.php # run over specific files
git check add                  # add a check (prompts for command, name, glob, folder, where to save)
git check list                 # checks and enabled steps
git check rm [name]            # remove a check
git check cache [clear [--all]] # show or clear the pass cache
git check edit [name]          # open the file holding that check in your editor
git check export [name...]     # print checks as YAML (all if no name); -o file to write it
git check import <file|url|->  # add checks from a YAML file, URL or stdin
git check at                   # choose which git commands run the checks first
git check at commit=fail push=run   # same, without the menu
```

## Adding a check

```bash
git check add -n lint -c 'vendor/bin/phpstan analyse {{file}}' -m '*.php'
git check add --repo -n lint -c 'npx eslint {{file}}' -m '*.js,*.ts'
```

| Option | Description |
|--------|-------------|
| `-n, --name` | Check name |
| `-c, --cmd` | Command, with placeholders |
| `-m, --match` | Globs (space or comma separated). Only matching files are checked |
| `-d, --dir` | Only files under this folder. The command runs there and `{{file}}` is relative to it |
| `--no-cache` | Always run this check, even if the file did not change |
| `--repo` | Save in `<repo>/.git.extension/check.yml` instead of the user config |

### Placeholders

Values are shell-quoted for you. Do not wrap them in quotes.

| Placeholder | Value |
|-------------|-------|
| `{{file}}` | File path, relative to `dir` (or the repo root). The command runs once per file |
| `{{path}}` | Path relative to the repo root (once per file) |
| `{{abs}}` | Absolute path (once per file) |
| `{{name}}` | File name (once per file) |
| `{{dirname}}` | Folder of the file (once per file) |
| `{{files}}` | All files, space separated, in a single run |
| `{{root}}`, `{{branch}}`, `{{step}}` | Repo root, current branch, git command being wrapped (`manual` when run by hand) |

A command with none of the per-file placeholders runs once. Commands run through `bash -c`, so anything that works in a shell works here, including `docker exec`.

### File format

```yaml
checks:
  - name: phpstan
    run: docker exec -it -w /var/www/html/app mycontainer vendor/bin/phpstan analyse {{file}}
    match: '*.php'
    dir: app
```

`run` can span several lines with a YAML block (`|` keeps the line breaks, `>` folds them into spaces). `export` and `add` write multi-line commands as `|-` blocks. Inside a block the text is passed to `bash -c` as is.

User files are at `~/.config/git-extension/check/repos/<origin>.yml` (with a `repo:` line at the top). When a name exists in both places, the repo file wins.

## Cache

Checks are cached by default. When a check passes on a file, `git check` stores a hash of the file content. The next time the same check meets the same file with the same content, it is skipped and shown as `(cached)`. Only passes are cached, so a failing check always runs again.

- The hash is xxHash (`xxhsum`) when installed, otherwise `md5sum` (or `md5` on macOS). With none of them, the cache is off.
- The entry depends on the check name, its `run` and `dir`, and the file path and content. Changing the command drops the old entries.
- The cache is per file and shared by every step: a file that passed on `git add` is skipped on `git commit` while it stays the same. For `{{files}}` commands only the files that did not pass yet are passed to the command.
- The cache assumes the result depends only on that file. For checks that look at other files too (a type checker, for example), use `cache: false`, or `--no-cache` when adding.
- Stored in `~/.cache/git-extension/check/`. `git check cache clear` wipes this repo, `--all` wipes everything. `git check --no-cache` or `GIT_CHECK_NO_CACHE=1` skips it once.

```yaml
checks:
  - name: phpstan
    run: vendor/bin/phpstan analyse {{file}}
    cache: false
```

## Sharing checks

Share checks without committing them to the repo:

```bash
git check export phpstan -o phpstan.yml        # one check to a file
git check export | xclip -sel clip             # all checks, to the clipboard
git check import phpstan.yml                   # from a file
git check import -p                            # from the YAML in your clipboard
git check import https://example.com/checks.yml
pbpaste | git check import -y -                # from stdin (-y skips the prompt)
```

Import lists the commands and asks for confirmation first, since they run on your machine. Names that already exist are skipped; `--force` replaces them. Imported checks go to your user config, or to `.git.extension/check.yml` with `--repo`. The format is the same `checks:` list described above.

## Steps

`git check at` opens a menu. Space cycles each command through three states:

| State | Effect |
|-------|--------|
| `[ ]` off | The command is untouched |
| `[x]` run | Checks run first. Failures are reported and the command continues |
| `[!]` fail | Checks run first. A failure aborts the command |

Available steps and the files each one checks:

| Step | Files |
|------|-------|
| add | Files `git add` would stage (asked to git with `--dry-run`, so `.`, `-A` and pathspecs work). Skipped with `-p`, `-i` and `-e` |
| commit | Staged files (plus tracked changes when `-a` is used) |
| push | Files in commits not yet on the upstream |
| shh | Changed files in the working tree |

Keys: `↑/↓` or `j/k` move, `space` toggles, `enter` saves, `q` quits.

### How the wrapping works

Saving the menu writes `~/.config/git-extension/check/steps` and creates one global alias per enabled step: `git extension-commit`, `git extension-push`, and so on. Each one calls `git check wrap <step> <args>`, which runs the checks and then the original command with the same arguments. Other tools can call `git extension-<step>` too.

The installer also adds a small `git()` function to `~/.bashrc` (and `~/.zshrc` if it exists). When a step is enabled, it sends `git commit ...` to `git extension-commit ...`. Open a new shell after installing.

Skip checks once with `GIT_CHECK_SKIP=1 git commit ...`, or with `--no-verify`, `--help`, `--dry-run` or `--delete`.

## Requirements

bash 4.4+, awk, git. Checks that use `docker exec -it` need a terminal.
