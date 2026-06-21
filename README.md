# Rotom for Zed

Language support for [Rotom](https://github.com/KalaayPT/rotom) — a scripting language for Pokémon Generation 4 field scripts.

## Prerequisites

This extension provides syntax highlighting, language configuration, and LSP integration. It does **not** bundle the `rotom-lsp` binary. You must install it separately so Zed can find it on `PATH`.

## Archive CodeLens

Rotom text archives are regular `.json` files. Zed does not let extensions associate JSON with a glob path from `config.toml`, so archive CodeLens is not enabled by default. To enable reference counts for archive JSON, add the following to your project or user `settings.json`:

```json
{
  "file_types": {
    "Rotom Text Archive": ["**/textArchives/**", "**/res/text/**"]
  }
}
```

Do not attach `rotom-lsp` to Zed's built-in `JSON` language globally; that interferes with normal JSON support.

## Development

Build the extension with:

```sh
cargo build --target wasm32-wasip1 --locked
```

Then install as a dev extension: in Zed, run `zed: install dev extension` and select this directory.
