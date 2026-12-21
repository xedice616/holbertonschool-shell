# Shell, I/O Redirections and filters

Bash scripts practicing standard input/output redirection, pipes and text filters
(`head`, `tail`, `find`, `wc`, `sort`, `uniq`, `grep`, `tr`, `rev`, `cut`).

All scripts are tested on Ubuntu 20.04 LTS, are exactly two lines long and start with `#!/bin/bash`.

| File | Description |
|------|-------------|
| `0-hello_world` | Prints `Hello, World` followed by a new line. |
| `1-confused_smiley` | Displays the confused smiley `"(Ôo)'`. |
| `2-hellofile` | Displays the content of `/etc/passwd`. |
| `3-twofiles` | Displays the content of `/etc/passwd` and `/etc/hosts`. |
| `4-lastlines` | Displays the last 10 lines of `/etc/passwd`. |
| `5-firstlines` | Displays the first 10 lines of `/etc/passwd`. |
| `6-third_line` | Displays the third line of the file `iacta`. |
| `7-file` | Creates a file named `\*\\'"Best School"\'\\*$\?\*\*\*\*\*:)` containing `Best School`. |
| `8-cwd_state` | Writes the result of `ls -la` into the file `ls_cwd_content` (overwrites it if it exists). |
| `9-duplicate_last_line` | Duplicates the last line of the file `iacta`. |
| `10-no_more_js` | Deletes all regular files with a `.js` extension in the current directory and its subfolders. |
| `11-directories` | Counts the directories and sub-directories in the current directory (hidden ones included, `.` and `..` excluded). |
| `12-newest_files` | Displays the 10 newest files in the current directory, one per line, newest first. |
| `13-unique` | Prints, sorted, only the words from the input that appear exactly once. |
| `14-findthatword` | Displays the lines of `/etc/passwd` containing the pattern `root`. |
| `15-countthatword` | Displays the number of lines of `/etc/passwd` containing the pattern `bin`. |
| `16-whatsnext` | Displays the lines of `/etc/passwd` containing `root` and the 3 lines after each. |
| `17-hidethisword` | Displays the lines of `/etc/passwd` that do not contain the pattern `bin`. |
| `18-letteronly` | Displays the lines of `/etc/ssh/sshd_config` that start with a letter. |
| `19-AZ` | Replaces every `A` with `Z` and every `c` with `e` in the input. |
| `20-hiago` | Removes all letters `c` and `C` from the input. |
| `21-reverse` | Reverses its input. |
| `22-users_and_homes` | Displays all users and their home directories from `/etc/passwd`, sorted by user. |
