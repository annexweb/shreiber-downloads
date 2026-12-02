# shreiber-downloads

Installer files for **Shreiber for Windows** (Yiddish dictation by Annex NY).
The app downloads its updates from here; there is no source code in this repository.

Each version is in `windows/<version>/`, split into parts of up to 40 MB
(GitHub limits single files to 100 MB). The app downloads the parts in order,
joins them, and checks the SHA-256 before installing.
