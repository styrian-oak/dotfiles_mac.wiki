# Calcurse
- On macOS/Homebrew, calcurse dotfiles are not located in `$HOME/.calcurse/`, but in `$HOME/.config/calcurse/`
- The data (appointments and to-dos) are located in `$HOME/.local/share/calcurse/`

[Source](https://apple.stackexchange.com/questions/423852/cannot-find-files-for-calcurse-calendar-application-installed-with-homebrew)

# Mpv
- Mpv comes with sensible defaults
- According to the man page, system-wide config files are in `/etc/mpv` or `/usr/local/etc/mpv`
- But after installing with Homebrew, the files don't exist
- A directory was created under `~/.config/mpv`, but it is empty