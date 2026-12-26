# Scanner

ProScan database for a Uniden BCD396XT scanner.

## Setup after cloning

Run this once in each clone, from the repo folder:

```
git config --local include.path ../.gitconfig
```

(The path is relative to the `.git` folder, which is why it starts with `../`.)

### Why

Each upload to the scanner gives every system, site, group, channel and
talkgroup a new memory slot number. ProScan saves those numbers in the database
file, so nearly every line looks changed even when nothing real is different.

`.gitattributes` tells git to compare `.txt` files using a filter named
`proscan`, and `.gitconfig` defines that filter. It shows the slot numbers as
`#`, so diffs contain only real edits. Git never loads settings from a cloned
repo by itself, because a filter is a command that runs on your computer. The
command above is how you opt in.

Without it nothing breaks. The diffs are just noisy.

### Good to know

- Only the display changes. The file and the commits keep the real slot numbers.
- `git status` still lists the database as changed after an upload, even if
  `git diff` shows nothing.
- To see the unfiltered differences, use `git diff --no-textconv`.
- GitHub's website doesn't use the filter, so it still shows every change.
