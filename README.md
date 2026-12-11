# Fuse Open Photo

Fuse Open Photo is a desktop image editor written in Rust, with the Studio look of the Fuse suite
(Home, new-document screen, top bar, Codex panel).

It is based on [PhotoCraft](https://github.com/storytold/photocraft) by the ArtCraft team, licensed
**MIT OR Apache-2.0** like upstream. It is not an ArtCraft product, and it does not carry the
ArtCraft name, wordmark or logos. The original README is kept in
[docs/upstream-README.md](docs/upstream-README.md).

## Download

Windows installer (MSI and zip): the latest pre-release on this repository's Releases page, built by
`.github/workflows/build-windows.yml`.

## Build

```sh
cargo run --release -p photocraft                 # the desktop app
cargo xtask ci                                    # fmt, clippy -D warnings, tests, layers, assets
```

## More

Fuse suite guides: [docs/fuse-suite/](docs/fuse-suite/). Contributor rules: [AGENTS.md](AGENTS.md).
