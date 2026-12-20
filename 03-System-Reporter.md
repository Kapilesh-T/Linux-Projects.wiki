## Overview

A Bash CLI that reports OS, CPU, memory, disks, network, logged-in users and top processes. The normal report is offline; `-p` explicitly opts into an external ICMP probe.

## Try it

```bash
bash sysreport.sh -h
bash sysreport.sh -n
bash tests/test_sysreport.sh
```

To write a report, choose a new path with `-o report.txt`; the program refuses existing paths including symlinks and creates private output. Reports may contain hostnames, IP addresses and process details. Redact before sharing.

[Source and detailed guide](https://github.com/Kapilesh-T/Linux-Projects/tree/main/%E2%9A%99%EF%B8%8F%20Applied/03-%20SYSTEM%20REPORTER) · [Wiki home](https://github.com/Kapilesh-T/Linux-Projects/wiki)