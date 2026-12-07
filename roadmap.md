# Repository migration

- [x] Inspect the GitHub repository and identify application capabilities.
- [x] Copy the Binyanyanyanya app, catalogue records, artwork, and tests without repository metadata.
- [x] Run the migrated test suite and resolve any integration issues.
- [x] Verify home, catalogue search, artist/song pages, player controls, downloads, and public endpoints in the preview.
- [x] Update the migration ledger with verified results and any remaining external-media limitations.

# Follow-up

- [x] Link all 7,597 verified Melody Market WebP copies into the artwork manifest, preserving every existing source key and the deterministic two-space JSON format. All 17,216 mappings remain present.
- [ ] Restore the remaining 287 bundled cover images whose local pointers return 404. After the Melody Market links, 16,929 of 30,198 external artwork URLs (56.1%) resolve to protected WebP copies; unbaked or broken images still fall back to the original provider or placeholder.
