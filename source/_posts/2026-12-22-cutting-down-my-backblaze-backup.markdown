---
layout: post
title: "Cutting a Backblaze backup from 2.2 million files to 240,000"
date: 2026-12-22 06:00
comments: true
categories:
---

Backblaze's `bztransmit` process was using 2.6 GB of memory and 95% CPU on my
Mac, though little had changed on the disk. So I looked at what it was really
backing up.

## What was in the backup

2,248,804 files, 314 GB. In the previous two weeks it had uploaded about
163 GB. Around 65 GB of that was a handful of large database and disk image
files that apps change constantly, so they were uploaded again and again.

Most of the rest I can regenerate or download again:

| What                                   | Files | Size  |
|----------------------------------------|-------|-------|
| Code editor extensions                 | 152k  | 5 GB  |
| Photos library, except the originals   | 119k  | 16 GB |
| Telegram media                         | 114k  | 25 GB |
| Bun download cache                     | 107k  | 9 GB  |
| Autodesk Fusion program files          | 98k   | 12 GB |
| Claude desktop app disk images         |       | 25 GB |
| macOS usage databases                  | 7k    | 4 GB  |

Plus `node_modules`, SDKs, toolchains and build output. The macOS usage
databases are small, but 14 GB of them went up in two weeks.

## What I excluded

| Excluded so far                          | Files left |
|------------------------------------------|------------|
| Nothing                                  | 2.25M      |
| `node_modules` and app caches            | 1.74M      |
| Photos previews, Telegram and similar    | 1.22M      |
| Dev tools, SDKs and cloud drives         | 289k       |

iCloud Drive went too: files that exist only in the cloud were queued as 125 GB
to upload, and Backblaze failed to read them.

Excluded files are no longer backed up, so only exclude what you can get back.

I also cleaned the disk itself. About 180,000 frame mask files from CapCut
(10.5 GB) went to the Trash, and one git repository's 51,180 loose
object files were packed into a single one.

## How to exclude a folder name everywhere

The app's settings only exclude folders you pick one by one. Rules in
`/Library/Backblaze.bzpkg/bzdata/bzexcluderules_editable.xml` can match a name
anywhere. Keep a copy, then add yours before the closing `</bzexclusions>`:

```xml
<excludefname_rule plat="mac" osVers="*" ruleIsOptional="t" skipFirstCharThenStartsWith="users/" contains_1="/node_modules/" contains_2="*" doesNotContain="*" endsWith="*" hasFileExtension="*" />
```

A file must match every criterion, `*` means the criterion is ignored, and
paths are written in lowercase without the leading slash.

With version 10.0.4, the running process kept the old rules until I killed it.
Backblaze starts it again:

```bash
sudo killall bztransmit
```

Then check the newest log, named after the day of the month. The line gives
the number of rules read from `editable_rules`:

```bash
grep "SUCCESSFULLY PARSED" /Library/Backblaze.bzpkg/bzdata/bzlogs/bztransmit/bztransmit22.log
```

## Results

|                     | Before              | After                              |
|---------------------|---------------------|------------------------------------|
| Files               | 2,248,804           | 240,689                            |
| Size                | 314 GB              | 111 GB                             |
| `bztransmit` memory | 2.6 GB              | 1.1 to 1.3 GB                      |
| Uploads             | 163 GB in two weeks | 10 to 270 MB in most hourly queues |

Memory is roughly halved. CPU is not: it still uses a full core during parts
of a scan.

## What it didn't fix

Each scan still takes about 20 minutes: around 13 re-reading 508 upload history
files (40 GB, going back to 2021), about 6 loading a 7 GB index of file IDs,
and a minute or two on the disk itself. Excluding files doesn't shrink that.
Only a fresh backup would, and it loses the old file versions. I left it.
