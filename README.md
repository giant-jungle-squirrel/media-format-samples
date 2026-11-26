# Media format samples

Real application documents and their reference exports for preview-extractor
validation. This is a separate Git repository consumed by iCatalog's optional
`samples/` submodule. Ordinary iCatalog tests use generated fixtures and do not
need this repository.

The initial files retain their original names. You can reorganise them into
format/application/version folders: update the paths in `manifest.toml` in the
same commit. All manifest paths are relative to this repository root. Moving a
file does not change its SHA-256 hash.

## Current evidence

- `Clip Studio Paint v1.clip`: owner-supplied single-canvas document.
- `Clip Studio Paint v1.png`: matching owner-supplied full-size PNG export.
- `Rebelle Pro v8.reb` / `.png`: owner-supplied document and export; artwork.xml reports 8.3.4, file format 8.
- `ArtRage Vitae.ptg` / `.png`: owner-supplied document and export; the saved full-canvas PNG is validated against the export.
- `manifest.toml`: provenance, hashes, expected dimensions and comparison limit.

For the CLIP case, the application generation comes from the owner's filename; the precise build
number is unknown. The saved preview is smaller than the export, so the corpus
check compares it with a Lanczos3-resized export rather than requiring identical
pixels. The extracted PNG's hash is checked separately for byte-exact extraction.

## Use from iCatalog

Run `task test:corpus` in iCatalog. The checker reads `samples/manifest.toml`,
verifies source/export hashes, extracts and fully decodes the saved preview,
checks dimensions and compares pixels. It fails if the corpus is absent or a
check fails; it does not write to this repository or fetch files automatically.

After committing changes here, update iCatalog's separate submodule checkout:

```sh
git -C samples fetch origin
git -C samples merge --ff-only origin/main
task test:corpus
git add samples
```

Those commands run from iCatalog. Its submodule records the exact corpus commit;
editing this sibling repository alone does not update that recorded revision.

## Provenance and licensing

The files were supplied by the repository owner for local testing. Their creator,
third-party asset status and redistribution licence have not yet been recorded;
the manifest explicitly marks those facts as unknown. No licence grant is
inferred from iCatalog's MIT licence. Record that information before publishing
or distributing the corpus. No remote is configured by the initial local setup.

Generated outputs belong outside the corpus. Keep each new input paired with
its reference output and record its provenance and expected results in the manifest.

ArtRage Vitae PTG and its PNG export were supplied for local extractor testing on
2026-11-26. The manifest records hashes, geometry and saved-canvas comparison;
exact build, creator and redistribution licence remain unconfirmed.

## ProCraft 0.8.0 comparison (2026-11-26)

`ProCraft v080.png`, `ProCraft_v080.procreate` and
`ProCraft_v080.procraft` are owner-authorized local test examples. Both document
containers use ZIP, a binary `Document.archive` keyed archive and a saved
`QuickLook/Thumbnail.png`, matching the preview layout observed in one private
real Procreate document. This is preview compatibility evidence, not a claim of
full document/layer interchange: the real file uses `.chunk` tile entries while
these ProCraft files use `.lz4`. The two ProCraft saves have byte-identical saved
PNGs and matching multisets of 192 tile payloads, with different UUIDs and elapsed
time metadata. Their 1024 × 683 preview represents a 2880 × 1920 canvas; mean RGBA
difference from the resized export is 0.4970/255.

The private `Procreate.procreate` and its `Procreate.jpg` reference (also guard
`Procreate.png`) are NOT redistributable, are ignored, and must never be staged,
committed or copied into test fixtures. No extracted private artwork is included.
Only structural observations and comparison measurements are retained in iCatalog's
format notes. The ProCraft files' commit permission is not a public artwork
licence; their redistribution licence remains NOASSERTION pending an explicit grant.
