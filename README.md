# wsl-bash-profile
Bash profile for Windows Subsystem for Linux

Open/Create the `.bash_profile` file with your favorite editor again and paste the following content:

```sh
test -f ~/.profile && . ~/.profile
test -f ~/.bashrc && . ~/.bashrc


# location for your cli tools

export PATH=$PATH:/n/tools/

# git aliases
alias gst="git status"
alias gp="git push"
alias gb="git branch"
alias ga="git add ."
alias gc="git commit -m $1"


# "gcsm" Assume you have setup signing commits. Details under https://medium.com/@lcmartinez_/sign-commits-with-gpg-key-fc10a5e2f2ec

alias gcsm="git commit -S -m $1"
```
