# Homebrew tap for Sightglass

[Sightglass](https://github.com/lvlohammadi/sightglass) is a macOS menu bar monitor that
answers one question: what is using this Mac, and why. Apple silicon, macOS 27 or later.

```bash
brew install lvlohammadi/tap/sightglass
```

The formula builds Sightglass from its tagged source with the Swift toolchain (the Xcode
Command Line Tools are enough) and takes about two minutes. It installs:

- the app, at `$(brew --prefix)/opt/sightglass/Sightglass.app`;
- the command-line tool, `sightglass`, on your `PATH`.

To find the app in Launchpad and Spotlight, link it into Applications:

```bash
ln -sf "$(brew --prefix)/opt/sightglass/Sightglass.app" /Applications/Sightglass.app
```

A copy built on your Mac opens without the approval a downloaded copy needs.

Update with `brew upgrade sightglass`; remove with `brew uninstall sightglass` (and the link
in Applications, if you made one).

## Why a formula and not a cask

Sightglass is signed ad hoc, not by Apple, and is not notarised. Since Homebrew 5,
`--no-quarantine` is gone and casks that fail Gatekeeper are no longer accepted in the main
cask repository, so a cask of the prebuilt zip would arrive quarantined and need approval
in System Settings on every update. Building from source avoids that.

Prebuilt zips and their checksums are on the
[releases page](https://github.com/lvlohammadi/sightglass/releases).
