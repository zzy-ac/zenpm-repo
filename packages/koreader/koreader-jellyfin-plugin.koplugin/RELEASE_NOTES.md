# v1.3.0 · 2026-10-26

Features:
- Added optional top menu tab for easy plugin access (thanks @Tewelus!).
- Ability to sort by date added to Jellyfin (requested by @edent).
- Added option to browse books as structured in folders under the 'Sort & filter' settings (requested by @dirkson).
- Hid 'Logout' button if not logged in.
- Moved 'Configure server' setting under 'Login' menu.

Fixes:
- Fixed reading progress sync for relative book paths (thanks @Tewelus!).
- Fixed crashes in some cases when sorting (thanks @edent and @Meas for reporting).

**Full Changelog**: https://r.m-l.cc/https://github.com/DeclanChidlow/KOReader-Jellyfin-Plugin/compare/v1.2.0...v1.3.0

# v1.2.0 · 2026-09-13

- Overhaul the interface.
- Allow sorting and filtering when browsing books.
- Show the cover, genre, series, and other metadata when browsing books.
- Automatically send current book progress to the Jellyfin server (and fetch current progress too).
- Allow setting desired download location for books.
- Improve error messages.
- Fix assorted bugs and performance issues.

The plugin now depends on Jellyfin v12.0 or later due to features introduced in v12.0.

**Full Changelog**: https://r.m-l.cc/https://github.com/DeclanChidlow/KOReader-Jellyfin-Plugin/compare/v1.1.0...v1.2.0

# v1.1.0 · 2026-03-21

- Improves handling and display of errors returned by the API.
- Moves to Jellyfin's new [authentication system](https://r.m-l.cc/https://gist.github.com/nielsvanvelzen/ea047d9028f676185832e51ffaf12a6f), adding support for Jellyfin instances with `EnableLegacyAuthorization` set to `false`, such as versions 10.12 and later.

**Full Changelog**: https://r.m-l.cc/https://github.com/DeclanChidlow/KOReader-Jellyfin-Plugin/compare/v1.0.0...v1.1.0

# v1.0.0 · 2025-12-12
