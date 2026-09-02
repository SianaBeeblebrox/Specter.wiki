> [!IMPORTANT]
> Resource Transformers may not work with all target programs depending on how they load data! See compatibility notes below.
# Overview
Resource Transformers are a utility for programmatically modifying static assets bundled into a running JAR (or ZIP) file. Most methods require passing any outer class to target the owning JAR and an absolute string path (using `/`) to the resource within.

# Operations
All methods below can be found in [`io.github.sianabeeblebrox.specter.Resources`](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java).

## Read
## Write
## Delete
## Transform
## Copy

# Notes
+ The [`Resources`](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java) class is fully self-contained and can be used independent of the rest of Specter!
+ For more details, see the [Javadoc](https://github.com/SianaBeeblebrox/Specter/blob/main/src/main/java/io/github/sianabeeblebrox/specter/Resources.java).