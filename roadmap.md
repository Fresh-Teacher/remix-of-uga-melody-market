# Repository migration

- [x] Inspect the GitHub repository and identify application capabilities.
- [x] Copy the Binyanyanyanya app, catalogue records, artwork, and tests without repository metadata.
- [x] Run the migrated test suite and resolve any integration issues.
- [x] Verify home, catalogue search, artist/song pages, player controls, downloads, and public endpoints in the preview.
- [x] Update the migration ledger with verified results and any remaining external-media limitations.

# Follow-up

- [x] Link all 7,597 verified Melody Market WebP copies into the artwork manifest, preserving every existing source key and the deterministic two-space JSON format. All 17,216 mappings remain present.
- [x] Bake the next 1,500 unbaked catalogue images with resumable checkpoints: 1,494 succeeded and 6 source images failed.
- [x] Automatically continue `batch3` with the queued 5,000 images: 4,999 succeeded and 1 failed. The queue completed all 6,500 slots without expanding its target.
- [ ] Restore the remaining 287 bundled cover images whose local pointers return 404. The queue raised protected coverage to 23,422 of 30,199 external artwork URLs (77.6%); 6,490 catalogue images remain unbaked, and broken or unbaked images still fall back to the original provider or placeholder.
