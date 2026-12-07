# Repository migration

- [x] Inspect the GitHub repository and identify application capabilities.
- [x] Copy the Binyanyanyanya app, catalogue records, artwork, and tests without repository metadata.
- [x] Run the migrated test suite and resolve any integration issues.
- [x] Verify home, catalogue search, artist/song pages, player controls, downloads, and public endpoints in the preview.
- [x] Update the migration ledger with verified results and any remaining external-media limitations.

# Follow-up

- [ ] Restore the 7,904 bundled cover images whose pointers still target the source project's asset store and return 404. The image bytes are not in the repository, so they need re-fetching from the external CDN or re-uploading.
