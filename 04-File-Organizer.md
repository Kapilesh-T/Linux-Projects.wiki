## Overview

Categorize files by extension, with dry-run, recursion, duplicate-safe naming, per-run logs and single-run undo.

## Safe first exercise

```bash
work=$(mktemp -d)
touch "$work/example.pdf" "$work/photo.jpg"
bash organizer.sh "$work" --dry-run
```

Inspect the planned actions rather than touching your real downloads. The CLI supports `--recursive`, `--undo`, `--config` and `--include-hidden`; review the full usage guide before real moves. Use trusted config files only.

Tests: `bash tests/test_organizer.sh` and `bash tests/test_installer.sh`.

[Source and detailed guide](https://github.com/Kapilesh-T/Linux-Projects/tree/main/%E2%9A%99%EF%B8%8F%20Applied/04-%20FILE%20ORGANIZER) · [Wiki home](https://github.com/Kapilesh-T/Linux-Projects/wiki)