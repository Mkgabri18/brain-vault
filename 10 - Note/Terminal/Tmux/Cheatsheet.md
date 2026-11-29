---
title: "Tmux — Cheatsheet e Configurazione"
aliases: ["Tmux Cheatsheet", ".tmux.conf"]
tags: ["devops", "productivity", "documentation", "external-resource"]
area: "resources"
status: "evergreen"
created: 2026-11-29
updated: 2026-11-29
---

# Usage Commands

## Sessions
Create a simple session
```bash
tmux
```

Create new session with a name 
```bash
tmux new -s <session_name>
```

List Sessions
```bash
tmux ls
```

Attach 
```bash
tmux a -t <session_name>
```

kill session:
```bash
tmux kill-session -t <session_name>
```


## Manage Session

First of all active mode with prefix <kbd>Ctrl</kbd>+<kbd>b</kbd>, and then :

```
:new<CR>  new session
s  list sessions
$  rename session

<CR> = <Enter>
```



## Manage Window
Active mode <kbd>Ctrl</kbd>+<kbd>b</kbd>
```
c           new window
,           name/rename window
w           list windows
f           find window
&           kill window
n           swap next window
p           swap previous window
.           move window - prompted for a new number
:movew<CR>  move window to the next unused number
```

## Manage Panes
Active mode <kbd>Ctrl</kbd>+<kbd>b</kbd>
```
%  horizontal split
"  vertical split

o  swap panes |  Arrowkeys  swap panes
q  show pane numbers
x  kill pane
⍽  space - toggle between layouts
```

## Misc
Active mode <kbd>Ctrl</kbd>+<kbd>b</kbd>
```
d  detach
t  big clock
?  list shortcuts
:  prompt
```

shorcut is for help key combinations

Swap pane layout: <kbd>Ctrl</kbd>+<kbd>b</kbd> + <kbd>Ctrl</kbd>+<kbd>o</kbd>

## Customize configuration
Set a configuration file  `.tmux.conf` in home.
```bash
# Set prefix key to Ctrl + a
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix

# Enable mouse mode
set -g mouse on

# Use vi key bindings in copy mode
setw -g mode-keys vi
```

after save file config can reload tmux without restart with:
```bash
tmux source-file ~/.tmux.conf
```



## Links 
[TMUX Cheatsheet](https://tmuxcheatsheet.com/)