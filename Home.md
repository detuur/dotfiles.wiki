# Useful shell things I've found

## tool settings

Colorizing `less` output: https://unix.stackexchange.com/questions/119/colors-in-man-pages

### tmux

#### ~/.tmux.conf

<details>
  <summary>Show file</summary>

```
# Attaching with no sessions creates a new session                                                                                                                                                               new-session                                                                                                                                                                                                                                                                                                                                                                                                                    setw -g mouse on                                                                                                                                                                                                 set  -g history-limit 99999                                                                                                                                                                                                                                                                                                                                                                                                       # start with window 1 (instead of 0)                                                                                                                                                                             set -g base-index 1                                                                                                                                                                                                                                                                                                                                                                                                               # start with pane 1                                                                                                                                                                                              set -g pane-base-index 1                                                                                                                                                                                                                                                                                                                                                                                                          # Don't auto name windows                                                                                                                                                                                        set-option -g allow-rename off                                                                                                                                                                                                                                                                                                                                                                                                    # Alternative, more visual pane splitting commands                                                                                                                                                               bind \\ split-window -h -c '#{pane_current_path}'                                                                                                                                                                bind -  split-window -v -c '#{pane_current_path}'                                                                                                                                                                                                                                                                                                                                                                                 bind S-c new-window -c '#{pane_current_path}'                                                                                                                                                                                                                                                                                                                                                                                     # Vim style pane selection                                                                                                                                                                                       bind h select-pane -L                                                                                                                                                                                            bind j select-pane -D                                                                                                                                                                                            bind k select-pane -U                                                                                                                                                                                            bind l select-pane -R                                                                                                                                                                                                                                                                                                                                                                                                             # Use Alt-vim keys without prefix key to switch panes                                                                                                                                                            bind -n M-h select-pane -L                                                                                                                                                                                       bind -n M-j select-pane -D                                                                                                                                                                                       bind -n M-k select-pane -U                                                                                                                                                                                       bind -n M-l select-pane -R                                                                                                                                                                                                                                                                                                                                                                                                        # switch panes using Alt-arrow without prefix                                                                                                                                                                    bind -n M-Left  select-pane -L                                                                                                                                                                                   bind -n M-Right select-pane -R                                                                                                                                                                                   bind -n M-Up    select-pane -U                                                                                                                                                                                   bind -n M-Down  select-pane -D                                                                                                                                                                                                                                                                                                                                                                                                    # Control-Shift-Arrow to switch between panes                                                                                                                                                                    bind -n C-S-Left  select-pane -L                                                                                                                                                                                 bind -n C-S-Right select-pane -R                                                                                                                                                                                 bind -n C-S-Up    select-pane -U                                                                                                                                                                                 bind -n C-S-Down  select-pane -D                                                                                                                                                                                                                                                                                                                                                                                                  # Shift arrow to switch windows                                                                                                                                                                                  bind -n S-Left  previous-window                                                                                                                                                                                  bind -n S-Right next-window                                                                                                                                                                                                                                                                                                                                                                                                       # Easy auto-reloads                                                                                                                                                                                              bind r source-file ~/.tmux.conf \; display "Reloaded ~/.tmux.conf"`
```
</details>

#### controls
Command sequence: `C-b`  
After command sequence, any of these:

* `c` create new window
* `n` and `p` switch between windows
* `t` screensaver? ish?
* `d` detach
* `%` horizontal split panes
* `"` vertical split panes
* arrow keys: move between panes
* `,` rename current window
* `z` (un)fullscreen current pane
* `C-arrows` resize pane in direction of arrow
* `:` internal prompt

Internal prompt:

* `set mouse [on|off]` does what it says on the box

Command line:

* `tmux ls` list sessions
* `tmux attach` attach to the first session
* `tmux attach -t 0` attach to the session 0
* `tmux new -s database` create named session
* `tmux rename-session -t 0 database` rename session

## nice tools to have

* exa
* mosh
* tmux


## Aliases
```bash
eval "$(direnv hook bash)"

# Note arthur: some of these aliases need changing into functions
#              so that they can take parameters before the pipe
#
# This will allow using git on a shared device without using a fixed user config.
alias gitastuur='alias git="git -c user.name=\"Arthur Jochems\" -c user.email=\"arthur.jochems@veoware.space\""'
alias ipbra='ip -br -c -4 a' # List all ipv4
alias gnp='git --no-pager'
alias suu='sudo -i'
alias vimrc='vim ~/.bashrc && source ~/.bashrc && echo "new bashrc sourced"'
# Wide variety of 'ls', 'll', and 'tree' replacements
alias ll='exa -laF'
alias llg='exa -laFg'
alias lls='exa -lFg'
alias lless='exa -laFg --across --color=always | less -R'
alias tree='exa -TlF'
alias tree2='exa -TlF -L 2'
alias tree3='exa -TlF -L 3'
alias tree4='exa -TlF -L 4'
alias tlee='exa -TlaF --color=always | less -R'
alias tlee2='exa -TlaF -L 2 --color=always | less -R'
alias tlee3='exa -TlaF -L 3 --color=always | less -R'
alias tlee4='exa -TlaF -L 4 --color=always | less -R'
# Much more sensible defaults for lsblk
alias lsblk='lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,UUID,LABEL'
# Project specific aliases
alias jenkins-bash='sudo docker exec -it jenkins bash'
alias jenkins-bash-root='sudo docker exec -u 0 -it jenkins bash'

# Functions which perform similarly to aliases
function hgrep {
        history | grep $1
}

function hgrephead {
        history | grep $1 | head
}

function mkcdd {
        mkdir $1
        cd $1
}
```

## shell programming snippets

### check for missing binaries

Got this from https://apt.llvm.org/llvm.sh

```bash
needed_binaries=(lsb_release wget add-apt-repository)
missing_binaries=()
for binary in "${needed_binaries[@]}"; do
    if ! which $binary &>/dev/null ; then
        missing_binaries+=($binary)
    fi
done
if [[ ${#missing_binaries[@]} -gt 0 ]] ; then
    echo "You are missing some tools this script requires: ${missing_binaries[@]}"
    echo "(hint: apt install lsb-release wget software-properties-common)"
    exit 4
fi
```