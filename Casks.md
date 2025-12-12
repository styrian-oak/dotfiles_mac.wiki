# Mac Terminal
## Adjust background color to Vim color scheme
1. Profiles -> Duplicate Basic profile
2. Select profile -> Background -> Color & Effects -> RGB sliders -> (28,28,28) for Gruvbox with hard contrast

# Firefox
## Arkenfox
- State (client-side state) = data stored in the browser
- If you need complete protection against stateless tracking (fingerprinting) use Tor

### 1. Backup profile
- Go to `about:support` to locate profile folder
- Close FF
- Copy folder and rename copy

### 2. Install Arkenfox
- The updater downloads the latest version of Arkenfox _and_ appends your overrides, then applies everything
- (If you're not using a new profile run the cleanup script (instructions are in the file))
- Download ZIP
- Close FF
- Put `prefsCleaner.sh`, `updater.sh`, `user.js` and `user-overrides.js` into your profile folder
- Run `updater.sh` then `prefsCleaner.sh`