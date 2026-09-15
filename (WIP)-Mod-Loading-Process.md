> [!WARNING]
> While functional, the specifics of this feature are still being finalized and may change some.

# Overview
Specter recursively searches the `<mods>` folder to discover files (depth-first, lexicographically).
+ Folders and files starting with a `.` or ending with `*.disabled` are skipped.
+ `*.zip` files directly in `<mods>` (but not subdirectories) are searched as if they were folders. 
+ `*.jar` files are added to the classpath.
+ `*.groovy`, `*.gvy`, `*.gy`, and `*.gsh` files are compiled as Groovy.
  + All annotated [Class Transformers](https://github.com/SianaBeeblebrox/Specter/wiki/Class-Transformers) are loaded.
  + If the top level class is a `groovy.lang.Script` (either explicitly or by having top level statements), it is executed (initialize mods, access tweakers, and event listeners here).
+ All other files (e.g., `README`s, `LICENSE`s, and assets) are ignored.

# Caching
To improve subsequent start-up times, Specter caches compiled classes in `<mods>/.cache`. Cached files are automatically invalidated if the original file changes\*. Classes loaded from the cache appear as if they were still loaded from their original location (e.g., for `CodeSource#location` and Groovy's `SourceURI`).

*\* Caching relies on file timestamps which may not always update as expected when downloading, unzipping, or moving files. Manually delete the cache if needed.*

# Notes
+ All `*.jar` files are loaded in a first pass before any Groovy files so that scripts can use them.
+ As an alternative to including `*.jar` dependencies directly, Groovy's `Grab` annotation can be used to load from maven repositories.
+ To force a specific load order, prepend `00_`, `01_`, `02_`, etc... to entries.