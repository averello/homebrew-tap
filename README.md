# Averello Tap

## Casks

- `xpra` -- Xpra screen/application forwarding. Upstream `homebrew/cask` disabled it on 2026-09-01 (`fails_gatekeeper_check`, last version 6.5.3); 7.0.x builds from xpra.org are notarized Developer ID and pass Gatekeeper.

```sh
brew install --cask averello/tap/xpra
```

## How do I install packages?

`brew install averello/tap/<package>`

You can also run `brew tap averello/tap` and then install by name.
If a formula and a cask share a name, use `brew install --cask` to select the cask.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "averello/tap"
brew "<formula>"
cask "<cask>"
```

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
