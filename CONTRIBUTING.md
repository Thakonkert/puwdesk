# Contributing to puwdesk

Bug reports, translation fixes and small pull requests are welcome. New here? Look for issues labelled [good first issue](https://github.com/erikpuw/puwdesk/labels/good%20first%20issue).

Please open an issue before you start on a new feature, a new theme or a change to how something looks. puwdesk is kept small on purpose, and some ideas will be turned down.

For a security problem, follow [SECURITY.md](SECURITY.md) and do not open a public issue.

## Build

puwdesk only builds on 64-bit Windows 10 or 11. You need:

- [Rust](https://rustup.rs) stable with the MSVC toolchain (`x86_64-pc-windows-msvc`)
- Visual Studio Build Tools with the "Desktop development with C++" workload

```powershell
git clone https://github.com/erikpuw/puwdesk.git
cd puwdesk
cargo build --release --locked
```

The app is then at `target\x86_64-pc-windows-msvc\release\puwdesk.exe`.

The theme artwork is not in this repository, so your build can show videos and pictures but cannot open the themes. The theme code is here and has tests. If your change affects how a theme looks, say so in the pull request and the maintainer will check it with the artwork.

`scripts/package.ps1` makes the released installer. It needs the artwork too, so it only works on the maintainer's PC.

## Try your build

This opens the settings and shows the wallpaper in an ordinary window for 60 seconds. Your desktop stays as it is:

```powershell
cargo run --locked -- --preview --settings --seconds 60
```

A theme is selected the first time, so you get a message that it could not be loaded. Close it and choose a video or picture in the settings.

To try it on the real desktop, first quit any running copy from the tray icon, because a second copy closes right away. Then run `cargo run --locked`.

Your build shares its settings with an installed puwdesk. Both use `%LOCALAPPDATA%\PuwDesk`.

## Test

Run these before you open a pull request:

```powershell
cargo test --workspace --locked
cargo clippy -p puwdesk --all-targets --locked -- -D warnings
cargo fmt -p puwdesk -- --check
```

`--workspace` matters: plain `cargo test` skips the installer's tests. The other two commands leave the installer out because it does not pass them yet.

Some tests are marked `#[ignore]` because they need a graphics card, the theme artwork, a video file or a person looking at the result. The reason is written next to each one.

GitHub Actions runs the same checks for every pull request.

## Where things are

- `src/desktop.rs` puts the wallpaper behind the desktop icons and decides when to pause.
- `src/settings_window.rs` is the settings window. `src/settings.rs` reads and saves the settings file.
- `src/video.rs` and `src/picture.rs` open the user's videos and pictures.
- `src/themes/` holds the rules of each theme: time of day, weather, animals and chores.
- `installer/` is the installer and uninstaller.

## Code

- Add a test when you fix a bug in code that can be tested without a desktop.
- Text shown to the user goes in `src/i18n.rs`, or `installer/src/words.rs` for the installer. Both need all six languages, and the build fails if one is missing. Say in the pull request if you need help with one.
- Themes run at 30 frames per second and must stay light on integrated graphics.
- The wallpaper must stop drawing while a maximized or fullscreen window covers it.
- Remove code that your change leaves unused.

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep each pull request to one change.
3. Write commit messages like the existing ones, for example `fix: keep the covered wallpaper ready so it moves again at once`.
4. Say what changed and how you tested it. Add before and after pictures for a visual change.
5. Leave the version number alone. It is raised at release time.

Contributions are released under the [MIT License](LICENSE).
