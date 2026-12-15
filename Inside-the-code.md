**English** · [Русский](Как-устроен-код)

# Inside the code

The app is written in Python and uses only its standard library, so there is nothing to install besides Python itself. The page is one HTML file with its CSS and JavaScript.

## The files

```text
gmail_cleaner.pyw   starts the app
cleanup/            the app's code
  server.py         the page in the browser and the requests it sends
  app.py            the scan, the list of senders, moving emails, unsubscribing
  gmail.py          talking to Gmail: finding, reading and moving emails
  signin.py         signing in with Google or with an app password
  emails.py         reading an email: sender, subject, date, unsubscribe details, text
  unsubscribe.py    one-click requests, unsubscribe emails, finding the link
  updates.py        new versions from GitHub
  common.py         shared basics: texts in the chosen language, errors, saving files
  texts.py          every English and Russian text
  page.html         the page: HTML, CSS and JavaScript
tests.py            the tests
docs/               the icon and the pictures for the README
.github/            GitHub's checks, the build and the release notes
```

## How the parts fit together

```mermaid
flowchart TD
    start["gmail_cleaner.pyw<br>starts the app"] --> server["server.py<br>page and requests"]
    start --> app["app.py<br>scan, list, actions"]
    server --> page["page.html"]
    server --> updates["updates.py<br>new versions"]
    server --> signin["signin.py<br>sign-in"]
    app --> signin
    app --> gmail["gmail.py<br>talks to Gmail"]
    app --> unsub["unsubscribe.py<br>unsubscribing"]
    app --> emails["emails.py<br>reads emails"]
    gmail --> emails
    shared["common.py and texts.py<br>used by most parts"]
```

An arrow means "uses". `emails.py` and `updates.py` use no other part, so they are the easiest to test on their own.

## What happens when you click Trash

```mermaid
sequenceDiagram
    actor You
    participant Page as page.html
    participant Server as server.py
    participant App as app.py
    participant Imap as gmail.py
    participant Gmail
    You->>Page: Trash
    Page->>Server: POST /api/trash with the page's key
    Server->>App: move these senders to Trash
    App->>Imap: which of these emails are starred now?
    Imap->>Gmail: SEARCH FLAGGED
    App->>Imap: move the rest, 400 at a time
    Imap->>Gmail: UID MOVE to Trash
    Gmail-->>Imap: done
    App-->>Server: 680 moved, 0 failed
    Server-->>Page: the result
    Page-->>You: the senders leave the list
```

The app checks for stars again right before it moves anything, because you may have starred an email in Gmail after the app read it.

## How the mailbox is read

```mermaid
flowchart TD
    find["Find the emails of the period<br>and the Gmail tab of each"] --> batches["Split them<br>into batches of 400"]
    batches --> c1["Connection 1"]
    batches --> c2["Connection 2"]
    batches --> c3["Connection 3"]
    batches --> c4["Connection 4"]
    c1 & c2 & c3 & c4 --> parse["emails.py reads<br>the headers"]
    parse --> group["app.py groups<br>the emails by sender"]
```

If a connection breaks, its batch goes back in the queue and another connection reads it. Each connection also tries again by itself after a short pause.

## The page's requests

The app is a small web server at `127.0.0.1`, which only this computer can reach. The page talks to it with these requests, and each one carries the page's key:

| Request | What it does |
| --- | --- |
| `GET /api/state` | Where the app is: signing in, reading or ready, and the list of senders |
| `GET /api/messages` | The emails of one sender |
| `GET /api/message` | One email to read |
| `GET /api/search` | How many emails of each sender have this text in the subject |
| `GET /api/open` | Stays open while the page is open, so the app knows when to quit |
| `GET /api/update` | Whether there is a new version |
| `POST /api/google`, `/api/login` | Sign in with Google or with an app password |
| `POST /api/client` | Save the Google key |
| `POST /api/trash`, `/api/spam` | Move emails |
| `POST /api/unsubscribe`, `/api/find` | Unsubscribe, or find the unsubscribe link |
| `POST /api/period`, `/api/lang`, `/api/theme` | Change the period, the language or the theme |
| `POST /api/update`, `/api/logout` | Install the new version, or sign out |

## Errors

- An error for the user is a `UserError` with the key of its text, so it is shown in the chosen language.
- A `GmailError` is a failure that often goes away by itself, so the app repeats the request.
