# Unforgetter releases

Download binaries for [Unforgetter](https://unforgetter.com). The app's source
lives in a private repo; this repo only hosts release builds and auto-updates.

## Install (macOS, Apple Silicon)

Easiest, paste into Terminal:

```bash
curl -fsSL https://github.com/pete-life/unforgetter-releases/releases/latest/download/install.sh | bash
```

Or download `Unforgetter.dmg` from the [latest release](https://github.com/pete-life/unforgetter-releases/releases/latest),
drag it to Applications, then run once:

```bash
xattr -dr com.apple.quarantine /Applications/Unforgetter.app
```

This is an unsigned beta, so that command clears macOS's quarantine flag. After
the first launch, in-app updates are seamless.
