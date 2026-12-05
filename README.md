# Zora

File-based local memory indexer for Markdown vaults. Written in Rust (2024 edition) as both a standalone CLI and an embeddable library crate.

Zora treats plain Markdown files in a Git repository as the sole source of truth and builds strictly derived, file-based indexes with no local database (no SQLite, no vector store, no hidden state).

## Why "Zora"

The name comes from **Zora** (*Cities & Memory 4*) in Italo Calvino's *Invisible Cities*. In the book, Zora is a city no one can forget—not because it is extraordinary, but because its streets, houses, doors, and landmarks follow a clear, addressable order like a musical score or a memory palace. Anyone who has walked it can traverse it in their mind point by point.

Yet Calvino ends Zora with a warning: *"forced to remain motionless and always the same, in order to be more easily remembered, Zora has languished, disintegrated, disappeared. The earth has forgotten her."*

That tension is the reason for this name and the design constraint behind this project:

- **Addressable by structure, not buried in a database:** A personal memory vault should remain readable, browsable, and traversable point by point as ordinary Markdown files—organized by topics, headings, dates, and links rather than trapped behind an opaque local DB schema.
- **Never freeze the city to protect the index:** Memory systems rot when people have to keep their notes rigid so tooling won't break. By making Zora's index purely file-based, derived, and disposable—rebuilt directly from the living Markdown tree—the vault stays free to grow, reorganize, and archive history without languishing in place.

## Status

Early Rust skeleton.

```sh
cargo check
```

## License

Licensed under the [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`).
