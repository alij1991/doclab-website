---
title: "DocLab Privacy Policy"
description: "What data DocLab collects, why, and how you control it."
permalink: /privacy/
---

# DocLab Privacy Policy

**Effective date:** 2026-05-26
**Last updated:** 2026-05-26

DocLab is a desktop PDF editor for Windows and macOS, built by Ali
Javdani Rikhtehgar. This policy explains what data DocLab collects,
why, and how you control it.

The short version: **DocLab is local-first.** The PDFs you open,
edit, and save never leave your device unless you explicitly choose
to share them through your own actions (sending the file via email,
uploading to cloud storage, etc.). DocLab itself does not transmit
your documents to any server.

## 1. What we collect

### Data we collect by default

**Nothing.** Installing and using DocLab does not transmit any data
to us or any third party. No analytics, no telemetry, no usage
tracking. The app works fully offline.

### Data we collect with your explicit opt-in

**Anonymous crash reports.** If you opt in via the first-run consent
dialog OR Settings → Diagnostics → "Send anonymous crash reports,"
DocLab sends crash events to a crash-reporting service operated by
the Author (powered by Sentry, an open-source error-tracking SDK).
Each event contains:

- The error message and stack trace
- The DocLab version and build number
- The operating system family (Windows / macOS / Linux)
- The DocLab feature area where the error occurred (e.g.
  "save_with_redactions," "open_document")

Each event **explicitly does NOT contain**:

- The contents of any PDF you have open or have opened
- File names of PDFs you have opened
- File paths (including your username, which can appear in
  Windows paths like `C:\Users\<you>\...`)
- Your IP address (we set `sendDefaultPii=false` in the Sentry
  configuration and scrub `server_name` before transmission)
- Your email, real name, or any other personally identifying
  information
- Screenshots, view hierarchy, or UI state
- Any data from documents you have NOT opened

The full crash-reporting configuration is auditable in
`app/lib/features/crash_reporting/sentry_setup.dart` of the
source repository (private repo; available to Apple/Microsoft
review teams on request).

**You can opt out at any time** in Settings → Diagnostics. Opting
out stops new events from being sent; previously-sent events are
not retroactively deleted (see §3 for retention).

### Data the app processes locally (never transmitted)

- The contents of PDFs you open, edit, save, annotate, redact,
  compress, or OCR
- Your preferences (theme, default tool colors, sidebar widths,
  recent-files list, etc.) — stored via the platform's standard
  local preferences API (Windows Registry / macOS UserDefaults)
- Optional Sentry consent flag (true / false / unset, stored
  locally)

None of this is transmitted to us.

## 2. Third-party services

DocLab uses these third-party services for the limited purposes
listed:

| Service | Purpose | Trigger | Data shared |
|---------|---------|---------|-------------|
| **Sentry** (sentry.io) | Crash reporting | Only when user opts in | Error + stack + app version + OS family (see §1 for the complete list) |
| **GitHub Releases API** | "Check for Updates" version comparison | Manual: when user clicks Help → Check for Updates | Just the HTTP GET request to `api.github.com/repos/.../releases/latest`; we send only the standard User-Agent header (`DocLab-UpdateCheck/<version>`) and the GitHub Accept header. No user identifier. (Mac App Store version: this feature is removed entirely per Apple's policy.) |

Both services are governed by their own privacy policies:

- Sentry: <https://sentry.io/privacy/>
- GitHub: <https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement>

## 3. Data retention

**Locally-stored data** lives on your device for as long as DocLab
is installed. Uninstalling DocLab removes the app's preferences;
your PDF files are unaffected (they're your data, never DocLab's
to delete).

**Opt-in crash reports** sent to Sentry are retained according to
Sentry's standard policy (90 days for free-tier accounts at time
of writing). After 90 days, the events are deleted from Sentry's
servers. To request earlier deletion of crash data attributed to
your device, contact us (§9) — though because crash reports are
anonymous, you will need to supply identifying context (e.g. an
event ID surfaced in the in-app log viewer at the time of the
crash) for us to locate the relevant records.

## 4. Your rights

You can:

- **Stop crash reporting** at any time: Settings → Diagnostics →
  toggle "Send anonymous crash reports" off
- **View the local log** (in-app, `Ctrl+Shift+L`): the full
  per-session log of every event DocLab logged, including any that
  may have been sent to Sentry. Verifies that no PDF content or
  PII is included before transmission.
- **Export your preferences** to JSON: Settings → Diagnostics →
  Export settings (round-trips with Import; useful for moving to
  a new device or as a manual backup)
- **Uninstall** DocLab to remove all locally-stored data tied to
  the app

If you are in the EU (GDPR) or California (CCPA), the following
additional rights apply:

- **Right of access**: request what data has been collected. For
  DocLab, this is limited to whatever Sentry has retained from your
  opt-in (see §3 above).
- **Right of erasure**: request deletion of retained data. Contact
  us (§9); we will remove the requested data from Sentry within 30
  days of verification.
- **Right of portability**: the data is already in standard
  JSON / stack-trace formats; we can supply the raw export on
  request.

DocLab does NOT sell, rent, or share user data with any third
party for advertising or marketing purposes. We have no use case
for "personal information" as defined by the CCPA.

## 5. Children's privacy

DocLab is not directed at children under 13 (US) or 16 (EU). We
do not knowingly collect any data from children. If you believe a
child has used the app and you wish to delete any associated
crash data, contact us (§9).

## 6. Security

Locally-stored preferences are stored using the platform's
standard secure-storage APIs (Windows Credential Manager-style
storage via Windows Settings, macOS Keychain integration where
appropriate). PDF files are stored wherever you save them — DocLab
does not encrypt or relocate them.

Crash reports in transit to Sentry use TLS 1.2+ (Sentry's standard).
At rest within Sentry, encryption follows Sentry's own controls.

The DocLab source code is private, distributed only through the
Microsoft Store + Mac App Store; no third party can introduce code
into the application.

## 7. International transfers

If you opt into crash reporting, the events are sent to Sentry's
servers, which may be in the United States or elsewhere depending
on Sentry's infrastructure choices. By opting in, you consent to
this transfer. If you do NOT opt in, no cross-border transfers
occur.

## 8. Changes to this policy

We may update this policy from time to time (e.g. when adding a
new opt-in feature, or when third-party providers change their
policies). The "Last updated" date at the top reflects the most
recent change. Significant changes (e.g. a new data category
collected) will be announced via:

- An in-app notice on first launch after the update
- A bumped version of the policy URL referenced by the Microsoft
  Store + Mac App Store listings

Continued use of DocLab after a policy change constitutes
acceptance of the new policy.

## 9. Contact

For privacy questions, opt-out requests, or data-deletion
requests:

- **GitHub Issues** (preferred): <https://github.com/alij1991/doclab/issues>
  — even though the source repo is private, the issue tracker is
  reachable. Mark privacy-related issues with the `privacy` label.
- **Microsoft Store / Mac App Store listing** support links

Response time goal: within 30 days for GDPR/CCPA requests; within
72 hours for security issues.

## 10. Jurisdiction

DocLab is developed in the Province of British Columbia, Canada.
Disputes about this policy are governed by British Columbia law.
Users in other jurisdictions retain rights granted by their local
consumer protection + privacy laws (GDPR, CCPA, PIPEDA, etc.)
which take precedence where applicable.
