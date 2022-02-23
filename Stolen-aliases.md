g anon
```bash
# aliases
alias ls='ls --color=auto -CF'
alias hd='hexdump -C'
alias grep='grep --color=auto'
alias egrep='egrep --color=auto'
alias rigrep='grep --color=auto -Ri'
alias bye="sudo poweroff"
alias brb="sudo reboot"
alias which="command -v"

alias tableflip="echo '(°□°)︵ ━'"
alias tabledown="echo '─ノ( º _ ºノ)'"
alias fuck=tableflip
alias shit=tableflip

# git stuff
alias gps="git push"
alias gpl="git pull"
alias gc="git commit"
alias gadd="git add"
alias gst="git status"
alias glog="git log --pretty=format:\"%ar - %an  - %s\" --graph"

# docker stuff
dosh() {
    docker exec -it "$@" /bin/bash || \
    docker exec -it "$@" /bin/sh || \
    echo "Unable to run dosh: no such container, or no /bin/[ba]sh on this container"
}

dosu() {
    docker exec -u root -it "$@" /bin/bash || \
    docker exec -u root -it "$@" /bin/sh || \
    echo "Unable to run dosu: no such container, or no /bin/[ba]sh on this container"
}

dorsh() {
    docker run -it --entrypoint=/bin/bash "$@" || \
    docker run -it --entrypoint=/bin/sh "$@" || \
    echo "Unable to run dorsh: no such image, or no /bin/[ba]sh on this image"
}

alias dops="docker ps"
alias dlog="docker logs"
alias dlogf="docker logs -f"

# prefer ncat over nc
if which ncat 1> /dev/null 2> /dev/null ; then
    alias nc=ncat
fi


# prefer content-disposition on wget
unalias wget 1> /dev/null 2> /dev/null || true
if which wget 1> /dev/null 2> /dev/null ; then
    alias wget="wget --content-disposition"
else
    # in platforms with no wget, use curl as equivalent
    if which curl 1> /dev/null 2> /dev/null ; then
        wget () {
            echo "WARNING: Using curl as wget equivalent" ;
            curl -JL --remote-name-all "$@" ;
        }
    else
    # neither curl or wget, really?
        echo "WARNING: neither curl or wget in this session"
    fi
fi
```