# Options in Other Tools

The survey behind Wile's [[Options Dictionary|Options-Dictionary]]:
what option names and short letters mean in the tools a Wile user
actually types, and where they collide. The survey's one-line
result: long names converge, short letters do not.

## How the survey was done

The survey has two halves, and they answer different questions.

**The standards half** asks what the *names* should be. POSIX.1-2024,
Utility Conventions (sections 12.1–12.2), defines the short-option
mechanics: one alphanumeric character after a single `-`, bundleable
(`-la` is `-l -a`), a value attached or separate (`-ofoo` is `-o foo`),
and `--` ending option parsing. POSIX has no long options at all. The GNU
Coding Standards add the long layer on top: every short should have a
long twin, the long spelling of a common idea should be the *same*
spelling in every program ("users should be able to expect the `verbose`
option of any GNU program which has one, to be spelled precisely
`--verbose`"), output files go through `-o` / `--output`, and every
program supports `--help` and `--version`. GNU's Table of Long Options
is the closest thing Linux has to a dictionary, and it is explicitly
incomplete — it records usage, it does not legislate it.

**The `--help` half** asks what the letters actually mean in practice.
Checked on this VM, from the tools' own `--help` / `-h` output:
GNU coreutils 9.4 (`ls`, `cp`, `mv`, `rm`, `mkdir`, `cat`, `sort`, `head`,
`tail`, `du`, `df`, `chmod`, `chown`, `ln`), grep 3.11, diffutils 3.10,
tar 1.35, git 2.43, curl 8.5, rsync, `sed`, `wget`, `man`, and the
toolchain Wile shells out to — rubocop 1.92.2, reek 6.6.0, cucumber
12.0.1 — plus `bundle`/`gem`. This is a survey of the tools a Wile
user actually types, not a census of Linux. Where a letter's meaning
varies, the page says so and names the tools; where a long name is
stable, the page says that too.

## The finding: long names converge, short letters do not

Long names are the consensus layer. `--help`, `--version`, `--verbose`,
`--quiet`, `--force`, `--output`, `--format`, `--config`, `--all`,
`--dry-run`, and `--recursive` mean the same thing everywhere they
appear, with at most the kind of local variation a reader expects
(`--output` writes a file, `--format` picks a rendering, `--force`
overrides a guard). A user who guesses the long name guesses right.

Short letters are not a consensus layer. They are a scarce, contested
resource, and the same letter routinely means different things — often
in tools that sit next to each other in one workflow:

| Letter | What it means out there (examples) |
| ---: | --- |
| `-v` | **verbose** in `cp`, `rm`, `mkdir`, `tar`, `curl`, `rsync`, `chmod`, `ln`, `git add`, `git status`, `cucumber`, `wget`; **version** in `git` (global), `diff`, `reek`, `rubocop`, and `help_parser` |
| `-h` | **help** in `git`, `reek`, `rubocop`, `cucumber`; **human-readable** in `ls`, `du`, `df`, `rsync`; **no-filename** in `grep`; **dereference** in `tar`; **human-numeric-sort** in `sort` |
| `-f` | **force** in `cp`, `mv`, `rm`, `ln`, `git add`; **file** in `grep`, `tar`, `sed`; **format** in `rubocop`, `reek`, `cucumber`; **fail** in `curl`; **filter** in `rsync` |
| `-c` | **config** in `rubocop`, `reek`, `man` (`--config-file`), `git -c name=value`; **check** in `sort` (`--check`); **catman** in `man` |
| `-r` | **recursive** in `cp`, `rm`, `grep`, `diff`, `rsync`; **reverse** in `ls`, `sort`; **append** in `tar`; **require** in `cucumber`; **relative** in `ln` |
| `-a` | **all** in `ls`, `du`, `df`, `git add`; **archive** in `cp`, `rsync`; **autocorrect** in `rubocop`; **append** in `tar`/`wget` |
| `-l` | **list** in `reek` (list detectors); **long format** in `ls`; **link** in `cp`; **files-with-matches** in `grep`; **lint** in `rubocop` |
| `-t` | **list** in `tar`; **todo** in `reek`; **tags** in `cucumber`; **times** in `rsync`; **separator** in `sort`; **sort-by-time** in `ls`; **type** in `df` |
| `-d` | **debug** in `man`, `rubocop`; **dry-run** in `cucumber`; **directory** in `ls` |
| `-s` | **silent** in `sed`/`grep` families; **stdin** in `rubocop`; **single-line** in `reek`; **summarize** in `du` |
| `-q` | **quiet** in `grep`, `head`, `tail`, `rsync`, `chmod`, `cucumber`, `wget`; **silent** as its synonym in `sed`, `grep`, `head`, `tail` |
| `-y` | **yes** in `apt-get` (`-y` / `--yes`, `--assume-yes`) and the package-manager family; **side-by-side** in `diff`; **fuzzy** in `rsync` |
| `-n` | **dry-run** in `rsync`, `git add`; **line-number** in `grep`; **numeric-sort** in `sort`; **no-clobber** in `mv`; **no-dereference** in `ln` |
| `-o` | **output** in `sort`, `curl`, `cucumber`, `wget` (`-O` for document); **owner** in `rsync`; **long-without-group** in `ls` |
| `-i` | **interactive** in `cp`, `mv`, `rm`, `ln`, `git add`; **include** in `curl`; **ignore-case** in `grep`/`diff` |
| `-R` | **recursive** in `cp`, `rm` (alongside `-r`) |

Two further collisions are long-only, and therefore safe, but worth
recording because a future author might try to shorten them:

- `--format` is `-f` in rubocop, reek, and cucumber — all three tools
  Wile shells out to or alongside.
- `--version` is long-only in cucumber (`-v` there is verbose, and
  `--version` has no short) and in `bundle` (`--verbose` is `-V`,
  verbose-version). Either resolution of the `-v` collision is
  defensible; mixing them — `-v` for verbose in one tool and version
  in another — would not be.
