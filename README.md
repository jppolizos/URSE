# Universal Racing Setup Engineer (URSE)

Private development repository for the Windows 11 application.

## Baseline

The existing Windows Build Kit is the starting point (2.0 Preview). The source and assets will be imported without changes to the RaceRoom engineer. The installed application is not modified by repository operations.

## Development priorities

- Preserve the 442 original voice recordings and verify their SHA-256 hashes.
- Add Settings with version information, local update selection, backup and rollback.
- Add authenticated GitHub Releases checks and verified installer downloads. Never embed credentials in the source or executable.
- Validate Windows installation and RaceRoom behavior before publishing updates.
- Continue LMU improvements separately.

The updater and release distribution are not yet implemented or verified.
