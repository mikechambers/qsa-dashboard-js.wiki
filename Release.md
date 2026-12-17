The version is set in one place, `version` in `package.json`. The desktop app reads it from there (`tauri.conf.json` points to `package.json`), so don't set it anywhere else. The `version` in `src-tauri/Cargo.toml` is a placeholder that Cargo requires, and isn't used.

## Prepare

1. Commit or stash any changes, then make sure you are on an up to date `main`:

```
$ git checkout main
$ git pull
$ npm ci
```

2. Make sure the libraries are updated and installed

```
$ npm update
```

3. Check the dependencies for security issues:

```
$ npm audit
```

If it finds any, fix the ones that can be fixed without breaking changes:

```
$ npm audit fix
```

4. Check for newer callsign country data. This prints nothing if it is up to date:

```
$ npm outdated @ham2k/lib-country-files @ham2k/lib-dxcc-data
```

If there is a newer version, update it:

```
$ npm update @ham2k/lib-country-files @ham2k/lib-dxcc-data
```

5. [Sync the offline maps](https://github.com/mikechambers/qsa-dashboard-js#sync-offline-maps), using the date of a recent build from the [Protomaps builds page](https://maps.protomaps.com/builds/). The date is the file name, so for `20261216.pmtiles` it is `20261216`.

```
$ npm run fetch-map -- YYYYMMDD
```

Note the date, as every desktop build needs the same one. Most map builds are deleted after about a week, so finish the desktop builds before then.

6. Run the tests and the web build:

```
$ npm test -- --run
$ npm run build
$ cargo test --manifest-path src-tauri/Cargo.toml
```

7. If `package.json` or `package-lock.json` changed, commit them.

## Tag

8. Set the new version:

```
$ npm version 0.86.0
```

This updates `package.json` and `package-lock.json`, then makes a commit and a `v0.86.0` git tag. It stops if there are uncommitted changes.

9. Push the commit and the tag:

```
$ git push --follow-tags
```

## Desktop

10. Build the app on Mac, Windows and Linux. On each one, use a git clone (not the zip file), the new tag and the map date from step 4:

### Requirements

### Mac (Intel and Arm)

- macOS on Apple Silicon or Intel. Either one can build both versions.
- Xcode Command Line Tools
- Node.js 24 LTS (22.22 or newer also works)
- Rust 1.90 or newer, installed with [rustup](https://rustup.rs), not Homebrew
- pmtiles, to download the offline map

### Linux (All Distros)

- [Node.js](https://nodejs.org) 20.19+ or 22.12+, with npm
- [Rust](https://rustup.rs) (stable)
- [pmtiles](https://github.com/protomaps/go-pmtiles/releases), to download the offline maps, which aren't in git
- WebKitGTK 4.1 and the system packages below

### Arch / CachyOS

    sudo pacman -Syu --needed webkit2gtk-4.1 base-devel curl wget file openssl appmenu-gtk-module libappindicator-gtk3 librsvg xdotool

### Debian / Ubuntu

    sudo apt update
    sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev



```
$ git fetch --tags
$ git checkout v0.86.0
$ npm ci
$ npm run fetch-map -- YYYYMMDD
$ npx tauri build
```

The installers are written to `src-tauri/target/release/bundle`.

11. Install and open each one. Check that About shows the new version, spots arrive, and the map loads with **Use offline map** on and off.

12. Create a [GitHub release](https://github.com/mikechambers/qsa-dashboard-js/releases/new) from the tag. Add release notes, including the offline map date, and attach the installers.

## Web

13. Build the site from the same tag:

```
$ git checkout v0.86.0
$ npm ci
$ npm run build
```

14. Upload the contents of `dist` to the web server.

15. Check the live site: About shows the new version, and a direct link such as [/dashboard/W6MSH/FN31](https://w6msh.mikechambers.com/dashboard/W6MSH/FN31) loads.

16. Go back to `main`:

```
$ git checkout main
```

## Offline maps (desktop app)

The web version loads its map from [Maptoolkit](https://maptoolkit.org), and so does the desktop app by default. The desktop app also bundles map files from [Protomaps](https://protomaps.com), used when **Use offline map** is on in Settings > Map, so the map works without an internet connection. These files are not checked into git, so you need to sync them locally before you build the desktop app.