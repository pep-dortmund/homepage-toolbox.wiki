# git
## ssh-config GitHub Host ([#327](https://github.com/pep-dortmund/homepage-toolbox/issues/327))
Configure `~/.ssh/config` to
```
Host github.com
    User git
    HostName github.com
    IdentityFile ~/.ssh/<FileName>
    AddKeysToAgent yes
    IdentitiesOnly yes
```