## 2024-05-24 - Hidden Regex Compilation Bottleneck
**Learning:** Compiling `Regex` objects inside functions that are called frequently during Jetpack Compose recompositions (or in tight loops like processing large lists of items) creates significant CPU overhead and garbage collection pressure due to continuous allocation and compilation of the same regular expression pattern.
**Action:** Always extract static or reusable `Regex` patterns to a `companion object` or a top-level constant so they are compiled exactly once when the class is loaded.
