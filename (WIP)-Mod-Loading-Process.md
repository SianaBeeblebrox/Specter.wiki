> [!WARNING]
> While functional, the specifics of this feature are still being finalized and may change some.
# Overview

# Caching
To improve subsequent start-up times, Specter caches compiled classes in `<mods>/.cache`. Cached files are automatically invalidated if the original file changes.

*Note: This is done using the modified date of the file which may not always update as expected when downloading, unzipping, or moving files. Manually delete the cache if needed.*