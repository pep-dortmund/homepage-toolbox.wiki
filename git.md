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

## Show git usage with `gource` ([TW #171](https://github.com/pep-dortmund/toolbox-workshop/issues/171))
`gource -f -1920x1080 --camera-mode overview --seconds-per-day 0.5 --auto-skip-seconds 1`