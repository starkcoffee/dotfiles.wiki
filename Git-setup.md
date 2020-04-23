```
[user]
  email = EMAIL
  name = NAME

[alias]
  st = status
  ca = commit -am
  co = checkout
  branch-name = !git branch 2>/dev/null | grep -e ^* | tr -d '* '
  lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
  implode = !"BN=`git branch-name` && [ $BN != 'master' ] && git co master && git branch -D $BN && git push origin :$BN"
  un = !git status --porcelain | grep '??' | awk '{ print $2}'
  corb = !git checkout -t
[color]
  ui = auto

[core]
  excludesFile = ~/.gitignore
```