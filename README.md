# README

## Features

- prints json be default
- fetches cookies from Safari, Arc, Chrome and Crest

## Limitations

- macOS only
- Partitioned cookies (CHIPS) repeat once per embedding site, so a name can
  appear many times with different values. Login cookies are never partitioned.

## Usage

- `cutter list [--browser <name>] [--profile <id>] [--domain <host>] [--format <name>]` **List cookies**
- `cutter profiles [--browser <name>]` **List profiles**

`--browser` accepts `safari` (default), `arc`, `chrome` or `crest`. `--profile`
takes the ID from `cutter profiles`, not the display name. Arc and Chrome IDs are
profile directory names such as `Default` or `Profile 1`, so they need quoting.
Crest has no `Default` profile: each Space is a `Crest-<UUID>` directory, so
`--browser crest` always needs `--profile`.
`--format` accepts `json` (default) or `netscape`. `--domain` keeps only the
cookies a browser would send to a host and its subdomains, so `youtube.com`
also matches `.youtube.com` and `www.youtube.com`. Names are matched case
insensitively.

### Keychain

Arc, Chrome and Crest encrypt cookie values with a key held in the login keychain, so
macOS asks for permission the first time cutter reads them. **Always Allow** is
safe here: the grant is tied to that one cutter binary and that one keychain
entry, and no other program can use it. Upgrading cutter changes the binary, so
macOS asks once more. Safari needs no keychain access.

### Examples

List all domains
```
cutter list | jq -r .[].domain | sort | uniq
```

List all keys for a given domain
```
cutter list | jq -r '.[] | select(.domain==".acme.com") | .name' | sort
```
Get a specific cookie value

```
cutter list | jq -r '.[] | select(.domain==".acme.com") | select(.name=="foo") | .value'
```

List all profile names
```
cutter profiles | jq -r .[].name
```

List cookies for a specific Safari profile
```
cutter list --profile 59869AEE-3D5E-4F8C-87DF-8554461D5221
```

List Arc profiles, then read one of them
```
cutter profiles --browser arc
cutter list --browser arc --profile "Profile 1"
```

List Crest profiles (one per Space), then read one of them
```
cutter profiles --browser crest
cutter list --browser crest --profile Crest-3F2504E0-4F89-11D3-9A0C-0305E82C3301
```

Read Chrome cookies once, then filter repeatedly without a new keychain prompt
```
cutter list --browser chrome > cookies.json
jq -r '.[] | select(.domain==".github.com") | .name' cookies.json
```

Feed cookies to yt-dlp, curl or wget, which read the Netscape format
```
cutter list --browser arc --format netscape > cookies.txt
yt-dlp --cookies cookies.txt 'https://www.youtube.com/watch?v=...'
```

Export one site only, rather than handing the tool every cookie you have
```
cutter list -b arc -d youtube.com -f netscape > yt-cookies.txt
```

That file holds live session tokens in plain text. Treat it like a password and
delete it when done.

## Installation

### nix

```bash
nix profile install github:oschrenk/cutter
```

Prebuilt binaries come from the `oschrenk` Cachix cache, which the flake offers
as a substituter.

### homebrew

```bash
brew tap oschrenk/made git@github.com:oschrenk/homebrew-made
brew install oschrenk/made/cutter
```

### From source

* installs to `$GOBIN/cutter`

```bash
git clone git@github.com:oschrenk/cutter.git
cd cutter
task install
```

