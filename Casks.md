# Mac Terminal
## Adjust background color to Vim color scheme
- Profiles -> Duplicate Basic profile
- Select profile -> Background -> Color & Effects -> RGB sliders -> (28,28,28) for Gruvbox with hard contrast
---
- Cursor: vertical bar

# Focus
- Allow Focus to control Safari and system events

# Firefox
- Change default search engine

## Extensions
### uBlock
- Choose a [blocking mode](https://github.com/gorhill/uBlock/wiki/Blocking-mode)
- [Enable](https://github.com/arkenfox/user.js/wiki/4.1-Extensions) `AdGuard URL Tracking Protection`
- Enable `EasyList/uBO - Cookie Notices`

### LeechBlock
- In block set options under advanced options:
    - Prevent access to options, general options and `about:addons`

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

### 3. Maintain
- Every time there is a new Arkenfox version or you change `user-overrides.js`, you must run `updater.sh` and `prefsCleaner.sh` (with FF closed)
- Subscribe to Arkenfox's RSS feed
- Don't wait on Arkenfox to update FF