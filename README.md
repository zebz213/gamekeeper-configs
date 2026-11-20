# Gamekeeper configs

Public, versioned game modules for the Gamekeeper panel. The panel reads
`index.json` as a registry source, shows the versions, and installs the
selected manifest into its local template directory. No release is required to
add or update a title.

## Use

Add this registry source in the panel:

```
github:zebz213/gamekeeper-configs
```

The index is checksummed per manifest (SHA-256) and every version is a separate
directory. `support.json`/`catalogue.yaml` carry the derivation the site uses:

- **Full support** — tested on Windows and Linux.
- **Limited support** — tested on one platform.
- **Basic support** — rendered but untested, both platforms.
- **Basic limited** — rendered but untested, one platform.

`support` and `platforms` are on each index entry.
