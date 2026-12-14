# dotfiles

Git extensions with an interactive installer.

## Install

```bash
bash <(curl -sL https://raw.githubusercontent.com/Denis-Zickuhr/dotfiles/main/installer)
```

## Extensions

| Name | Description |
|------|-------------|
| ctx | Unified branch context: ticket link and PR status |
| pinch | Open, edit, and ship changed files |
| marry | Branch creation, commit, and push in one flow; `--kip` for Kai |
| torch | Burn local branches except protected ones |
| rebirth | Hard-reset current branch to match origin |
| cbn | Commit message auto-generated from branch name |
| quiver | Interactive branch manager: fullscreen picker, Enter switches, Tab runs commands; `--kip` for Kai |
| hotfix | Cherry-pick commits into multiple targets with PR links |
| copen | Open modified files in your editor |
| fresh | Switch to main and sync with remote |
| pr | Create or list PRs, with template body and interactive label picker; `--kip` for Kai |
| wip | Quick work-in-progress commits |
| sync | Rebase or merge upstream into current branch |
| standup | Show recent commits for daily standups |
| shh | Stage, amend into last commit, and safe force-push |
| split | Split a branch into one branch (and PR) per commit, reverse cbn naming |
| check | Per-file checks (linters, static analysis) run by hand or before commit, push and other commands |

## Manager

```
git extension              Interactive UI
git extension update       Update all installed
git extension list         List installed with versions
git extension remove       Uninstall extensions
git extension self-update  Update the manager itself
```

## Soul

Commands to manage the rules tree for AI agents (full docs: [bashrc/soul.md](bashrc/soul.md)):

```
soul                  Interactive browser
soul status           Active profile and linked providers
soul tree [-e]        Print the tree (-e: enabled only)
soul show <path>      Show a topic
soul add <path>       Add a topic (-B for a branch)
soul edit <path>      Edit a topic
soul on|off <path>    Enable or disable
soul prio <path> <n>  Set priority (0-100)
soul mv|rm <path>     Move or remove
soul profile list     List profiles (use, new, rm, show, edit)
soul sync             Regenerate the file and every linked provider
```

The same commands are in `kai.yml` under the `Soul` folder.

## Structure

```
installer                  Extension manager
extensions/
  registry.json            Metadata for all extensions
  <name>/
    install                Installation script
    README.md              Documentation
bashrc/
  nav                      Directory navigation helper (interactive picker: `nav`)
  README.md                nav documentation and install guide
  can, trackr              Junk cleaner and Jira worklog (docs: can.md, trackr.md)
  soul                     Tree of rules for AI agents: Kiro, Claude, OpenCode (docs: soul.md)
```

See [bashrc/README.md](bashrc/README.md) for `nav`'s full command reference,
its interactive picker mode, and curl-based install instructions.

## License

MIT