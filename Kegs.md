# Calcurse
- On macOS/Homebrew, calcurse dotfiles are not located in `$HOME/.calcurse/`, but in `$HOME/.config/calcurse/`
- The data (appointments and to-dos) are located in `$HOME/.local/share/calcurse/`

[Source](https://apple.stackexchange.com/questions/423852/cannot-find-files-for-calcurse-calendar-application-installed-with-homebrew)

# Mpv
- Mpv comes with sensible defaults
- According to the man page, system-wide config files are in `/etc/mpv` or `/usr/local/etc/mpv`
- But after installing with Homebrew, the files don't exist
- A directory was created under `~/.config/mpv`, but it is empty

# GnuPG
- `gnupg` needs `pinentry-mac` for the GUI password prompt
- Tell `gnupg` to use `pinentry-mac`:
```zsh
echo "pinentry-program $(which pinentry-mac)" >> ~/.gnupg/gpg-agent.conf
gpg-connect-agent reloadagent /bye
```
- Create GPG Key: `gpg --full-generate-key`
    - Press `Enter` for default key type and `Enter` again for default elliptic curve
    - Press `Enter` to prevent key from expiring
    - The email doesn't actually have to exist

[Source](https://alexnorell.com/post/set-up-gpg)

# Pass
## Explanation
- Pass uses GPG; you have to have a key pair
- See [GnuPG](https://github.com/styrian-oak/dotfiles_mac/wiki/Kegs#gnupg)
- You can only view passwords when you have your private key
- Each password is in a GPG-encrypted file
- You can organize these into folder hierarchies like any normal file
- Or copy them to another computer
- They live in `~/.password-store`
- The files can contain anything you want
    - The `-c` option only copies the first line of the file
- Pass can handle QR codes (see Luke Smith video)
- You can synchronize the password store using Git

## Commands
- `pass init max@email.com`: create new password store
    - The email is the ID of the GPG key
    - It doesn't have to exist
- `pass add <name>`: add new entry; you will be prompted for a password
- `pass edit`: edit entry with default text editor
- `pass generate <entry>`: generate strong password
    - Use the `-n` flag for a password without symbols
- `pass rm`: delete entry

# Vim
## Spell check
- `z=` to open suggestions
- `zg` to add a word to the list of good words
- `zug` to remove it again (it is actually commented out)
- `zw` to put a word on the bad list (`zuw` to remove it)
## Vim-plug
- Once you have added a new plugin, restart Vim and enter `:PlugInstall`
- `:PlugUpdate` updates or installs the plugins on the list
- `:PlugClean` deletes plugins that are no longer on the list

# Boot.dev CLI
- Boot.dev CLI was installed in the default `GOBIN` directory with:
```
go install github.com/bootdotdev/bootdev@latest
```
- Next, the `GOBIN` directory (where `go` installs programs) must be added to the PATH
- To upgrade: `bootdev upgrade`
- The default config file is located at `~/.bootdev.yaml`
    - If you want to undo changes you've made to settings, just delete the config; the program will regenerate it ([see](https://github.com/bootdotdev/bootdev?tab=readme-ov-file#troubleshooting-the-config))

# GitHub CLI
- *Reinstall using Boot.dev guide*
- When I signed in to `gh` with my GitHub account, I selected SSH

# uv
- Virtual environments (venv) isolate Python projects and their dependencies from the rest of the system
- `uv init project_name` 
- `cd project_name`
- `uv venv` (create a new venv)
- `source .venv/bin/activate` to activate the venv
- `uv add dependency_name` to install a library

# Maven
- create a new Maven project
```sh
mvn archetype:generate \
  -DgroupId=berlin.tu.eecs \
  -DartifactId=as_abgabe2 \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5 \
  -DinteractiveMode=false
```
- Sources:
https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html
https://www.freecodecamp.org/news/how-to-get-started-with-maven-36851d8cfd96
https://www.baeldung.com/maven

# basictex (md to pdf)
Sym link executable to a directory already in the PATH

```
ln -s -v /Library/TeX/texbin/pdflatex /opt/homebrew/bin/pdflatex
```

[Source](https://gist.github.com/ilessing/7ff705de0f594510e463146762cef779)