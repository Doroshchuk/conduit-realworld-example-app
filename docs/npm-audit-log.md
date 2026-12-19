# npm audit log

Dated results of `npm audit` for this repository. What the command does, and why its result belongs to the day it was run, is explained in [Check known vulnerabilities](local-setup.md#check-known-vulnerabilities).

The counts are a record, not a target. They can rise or fall between two entries without any change to this repository, because advisories are published, revised and withdrawn independently of it. Findings are left unfixed by default, so the application under test stays the same. A fix is a deliberate, reviewed change, and the last column of the first table names it.

## How to add an entry

1. From the repository root, run both reports:

   ```bash
   npm audit
   ```

   ```bash
   npm audit --omit=dev
   ```

2. Each report ends with a summary line such as `32 vulnerabilities (1 low, 12 moderate, 13 high, 6 critical)`. Copy the numbers into a new row at the bottom of each table below.
3. In the last column of the first table, say whether `package-lock.json` changed since the previous entry. If it did not, any difference between the two rows comes from the advisory database. If it did, name the package and its old and new version.

Do not run `npm audit fix`; it rewrites the lockfile.

## Results: all packages

Command: `npm audit`

| Date | Total | Critical | High | Moderate | Low | `package-lock.json` since the previous entry |
|---|---|---|---|---|---|---|
| 2026-11-25 | 30 | 4 | 14 | 11 | 1 | First entry |
| 2026-12-16 | 32 | 6 | 13 | 12 | 1 | Unchanged |
| 2026-12-18 | 31 | 5 | 13 | 12 | 1 | Changed: `vite` 7.3.5 → 7.3.8. Before that change, on the same day: 32 (6 critical, 13 high, 12 moderate, 1 low) |
| 2026-12-18, second entry | 29 | 5 | 12 | 11 | 1 | Changed: `body-parser` 2.2.2 → 2.4.0, and with it `qs`, `type-is`, `iconv-lite`, `side-channel`, `side-channel-list` and `object-inspect` |

## Results: runtime packages only

Command: `npm audit --omit=dev`. This leaves out development and test tools and counts only what the running application uses.

| Date | Total | Critical | High | Moderate | Low |
|---|---|---|---|---|---|
| 2026-11-25 | 13 | not recorded | not recorded | not recorded | not recorded |
| 2026-12-16 | 14 | 1 | 7 | 6 | 0 |
| 2026-12-18 | 14 | 1 | 7 | 6 | 0 |
| 2026-12-18, second entry | 12 | 1 | 6 | 5 | 0 |
