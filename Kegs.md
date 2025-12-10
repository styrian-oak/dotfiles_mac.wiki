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