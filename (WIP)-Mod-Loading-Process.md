> [!WARNING]
> While functional, the specifics of this feature are still being finalized and may change some.
# Overview

# Caching
To improve subsequent start-up times, Specter caches compiled classes in `<mods>/.cache`. Cached files are automatically invalidated if the original file changes\*. Classes loaded from the cache appear as if they were still loaded from their original location (e.g., for `CodeSource#location` and Groovy's `SourceURI`).

*\* Caching relies on file timestamps which may not always update as expected when downloading, unzipping, or moving files. Manually delete the cache if needed.*