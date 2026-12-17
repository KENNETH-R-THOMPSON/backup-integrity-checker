# Personal software and cybersecurity portfolio

This portfolio covers AI-assisted personal practice projects and an academic team project. The public personal repositories contain source code, setup instructions, tests, and limitations. Hosted GitHub Actions and local academic rehearsal results are identified separately.

## Backup Integrity Checker (Python)

[Repository](https://github.com/KENNETH-R-THOMPSON/backup-integrity-checker)

Checks a copied folder against a saved SHA-256 manifest and reports changed, missing, and extra files. It detects common file changes during hashing, rejects links and junctions, and includes a temporary-file copy-and-restore exercise. [PR #19](https://github.com/KENNETH-R-THOMPSON/backup-integrity-checker/pull/19) added terminal-safe error messages and two regression tests, raising the suite to 33. [Merged-main Python 3.11 CI](https://github.com/KENNETH-R-THOMPSON/backup-integrity-checker/actions/runs/41372752361) passed: 32 tests and one skip on Linux and macOS; 28 tests and five skips on Windows. A real restore, NAS use, and owner Mac testing remain unverified.

## Security Log Explorer (Java 17)

[Repository](https://github.com/KENNETH-R-THOMPSON/security-log-explorer)

Reads fictional sign-in logs and flags addresses with repeated failures. Supports rolling time windows, quoted CSV, UTF-8 BOM headers, and JSON reports. CLI and text output escape unsafe characters. All 71 checks and sample demonstrations passed in [hosted Java 17 CI](https://github.com/KENNETH-R-THOMPSON/security-log-explorer/actions/runs/41362268297) on November 1, 2026. Live monitoring and owner Mac testing remain unverified.

## Document Intake Automation (C#/.NET 10)

[Repository](https://github.com/KENNETH-R-THOMPSON/document-intake-automation)

Previews file sorting, copies fictional documents into category folders, and checks copied contents using SHA-256. The read-only exact verification mode detects extra files and empty destination folders. The Release build, all 27 tests, and fictional CLI examples passed on hosted Linux, macOS, and Windows in [merged-main CI](https://github.com/KENNETH-R-THOMPSON/document-intake-automation/actions/runs/41357277707). Owner Mac/NAS testing and real document verification remain unverified.

## AssetTrack Pulse (Python/Django; academic team project)

Indiana University Southeast, CSCI-C308 Systems Analysis and Design, Fall 2026. My assigned Role C workstream covers the domain, data model and lifecycle behavior of an IT asset management application, including inventory, staff, custody history, device health and service desk workflows. I prepared an AI-assisted local rehearsal with 28 fictional assets, 40 staff members across five departments, and 23 simulated tickets. The rehearsal demonstrated data integrity, checkout and return rules, and closed-ticket transition validation; 49 asset/service desk automated tests passed locally. Additional Quick Assign and employee checkout restrictions were developed and validated in the isolated rehearsal copy. Team source and course materials remain private; the rehearsal is not a published production deployment.

## Sharing status

The public personal repositories are suitable for reviewing code and limitations. The academic entry is a descriptive showcase only; team code and school assignments, patient records, credentials, and private documents stay outside public project repositories. LinkedIn Projects and Featured publication haven't been verified.

Personal repositories last reviewed November 1, 2026. Academic entry added December 17, 2026.
