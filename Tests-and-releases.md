**English** · [Русский](Тесты-и-выпуски)

# Tests and releases

## Tests

`python -m unittest tests` runs 31 tests in under a minute. They need neither a mailbox nor the internet: a made-up mailbox stands in for Gmail.

| Group | What it checks |
| --- | --- |
| Parsing | Senders, dates, subjects, attachments, unsubscribe links, grouping by sender, subscriptions |
| HostileEmails | Broken and malicious emails can't freeze or crash the app, and one-click requests reach only public websites |
| Mailbox | Only the chosen emails move, starred ones stay, unsubscribing works, broken settings files are ignored and the theme is remembered |
| LocalPage | Nothing works without the page's key, and the page's protection is in place |
| Quitting | The app quits after the last page is closed, and waits while you sign in on Google's page |
| Updates | Only a newer, complete and checked file is installed, and the old app comes back if something fails |
| Languages | English and Russian have the same texts |

## What GitHub does with every change

```mermaid
flowchart TD
    push["A change reaches main on GitHub"] --> tests["Tests run on Linux, macOS and Windows"]
    tests --> starts["The app starts and refuses requests without its key"]
    starts --> exe["GmailCleanup.exe is built and started once"]
    exe --> tag{"Is it a version tag, such as v1.3.0?"}
    tag -->|"no"| test_build["The .exe is kept for 7 days as a test build"]
    tag -->|"yes"| release["A release is published with the .exe"]
```

The tests run with Python 3.10 and 3.14 on Linux, and with Python 3.14 on macOS and Windows. For a version tag, GitHub also checks that the tag matches `VERSION` in the code. Only the last step may change the repository, and it runs nothing but GitHub's own tools.

## Releasing a new version

1. Set `VERSION` in `cleanup/updates.py`, for example `1.3.0`.
2. Describe what's new in `.github/release-notes.md`.
3. Push the change, then push the tag `v1.3.0`.

GitHub builds the `.exe` and publishes the release by itself.

## How the app updates itself

```mermaid
sequenceDiagram
    participant App as GmailCleanup.exe
    participant GitHub
    actor You
    App->>GitHub: what is the latest release?
    GitHub-->>App: v1.3.0 and the checksum of its file
    App-->>You: "Version 1.3.0 is out" and an Update button
    You->>App: Update
    App->>GitHub: download the new GmailCleanup.exe
    App->>App: compare the checksum (SHA-256)
    App->>App: rename the old file, put the new one in its place
    App->>App: start the new version
    Note over App: If the new version doesn't start,<br>the old file is put back
```

- Nothing is installed without your click.
- After the update the app restarts, and you sign in again.
- Only `GmailCleanup.exe` updates itself. When you run the code, the app shows a link to the new version instead.
- Versions 1.1.0 and older can't update themselves: download the new file and put it in place of the old one.
