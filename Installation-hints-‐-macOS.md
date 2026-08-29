# macOS
## integrated Terminal in VSCode uses wrong python installation ([#259](https://github.com/pep-dortmund/homepage-toolbox/issues/259))
* https://superuser.com/questions/1422185/visual-studio-code-integrated-terminal-path-different-than-normal-terminal

Add
```
"terminal.integrated.env.osx": {
        "PATH": ""
}
```
to the settings.json and restart VSCode.

Some older macs had an alias linking `python` to `/bin/python3` in `~/.zshrc`.