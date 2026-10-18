# backup

Client-side encrypted backup and restore. "Client-side" is the point: the data is
encrypted before it leaves the site, so a backup at the central tier, an object
store, or a USB disk in a health post is useless to whoever holds it without the
key. The key never leaves the site (BLUEPRINT §12 and §14).

```text
backup/
├── README.md      ← this file
└── scripts/       ← the backup and restore scripts
```

## What is backed up

| Item | Where it lives | Encrypted |
| --- | --- | --- |
| The SQLite database | the site's data directory | yes, before it moves |
| Uploaded attachments (images, scans) | the site's data directory | yes |
| The site configuration | the site | yes, so it can be restored |

The encryption key is **not** in a backup and **not** in this repository. A backup
that contains its own key is not a backup; it is a disclosure.

## Rules

- **Test a restore before trusting a backup.** An untested backup is a hope, not a
  plan.
- Never write a key, a password or a passphrase into a script, a repository file or
  a log line. Keys are read from the site's environment or from a file the site owns.
- No real hostnames. A host is a placeholder in an example and a setting at the site.
- Backups of real patient data do not go into any repository, any ticket and any chat.
  The scripts here are the only thing committed.
- Record what a backup contains and how long it is kept before writing the first
  script: retention is a data-protection decision (decision `D-10`).

The scripts arrive with the backup task, after `D-10`.
