## Overview

Inspect local Linux identities and practise defensive account administration with predictable validation and dry-run defaults. Administrative operations are lab-scoped; applying changes requires root and an explicit `--apply`.

## Read-only exercise

```bash
bash bin/usergroup.sh --help
bash bin/usergroup.sh list-users
bash bin/usergroup.sh list-groups
bash bin/usergroup.sh audit
bash tests/test.sh
```

Only perform identity changes in a disposable Linux VM or isolated container. The lab-name prefix is not a security boundary. Use the project threat/safety limitations and test evidence rather than assuming production support.

[Source and detailed guide](https://github.com/Kapilesh-T/Linux-Projects/tree/main/%E2%9A%99%EF%B8%8F%20Applied/05-%20USER%20AND%20GROUP%20MANAGEMENT) · [Wiki home](https://github.com/Kapilesh-T/Linux-Projects/wiki)