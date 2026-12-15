**English** · [Русский](Как-это-работает)

# How it works

```mermaid
stateDiagram-v2
    state "Sign-in screen" as login
    state "Reading emails" as reading
    state "List of senders" as ready
    [*] --> login: you start the app
    login --> reading: you sign in
    reading --> ready: all emails are read
    reading --> login: Gmail refused
    ready --> reading: you choose a longer period
    ready --> login: Sign out
    ready --> [*]: you close the page
```

## 1. Start

| Where | How |
| --- | --- |
| Windows | Double-click `GmailCleanup.exe` |
| Windows, running the code | Double-click `gmail_cleaner.pyw` (needs Python 3.10 or newer) |
| macOS and Linux | Run `python3 gmail_cleaner.pyw` in the app's folder |

The app has no window of its own. It opens its page in your browser.

## 2. Sign in

![The sign-in screen](https://raw.githubusercontent.com/wiki/sebetelist/gmail-cleanup/images/en-login.png)

Sign in with Google, or with an app password if you don't want to set up a Google key. Both ways are explained in [Sign-in and privacy](Sign-in-and-privacy).

## 3. The app reads your mailbox

![Reading progress](https://raw.githubusercontent.com/wiki/sebetelist/gmail-cleanup/images/en-scan.png)

- It reads only the headers of each email: sender, subject, date, size, Gmail tab and unsubscribe details. The text of an email is read only when you open it, or when the app looks for an unsubscribe link in it.
- It reads the chosen period: the last month, year or 3 years, or all time. If you later choose a longer period, it reads only the emails that are missing.
- Sent emails, drafts and emails from yourself are left out.
- Four connections work at once, because Gmail answers each one slowly but serves them side by side.

## 4. Choose what to clean

![Senders on the left, emails on the right](https://raw.githubusercontent.com/wiki/sebetelist/gmail-cleanup/images/en-main.png)

- **On the left** are the senders, those with the most emails first. Each row shows how many emails there are, how many are unread, how much space they take, and a **subscription** tag for mailing lists.
- **On the right** are the emails of the sender you click. Click a subject to read the email inside the app. Pictures stay blocked until you click **Show images**, so the sender can't see that you opened it, and the email stays unread in Gmail.
- At the top are the Gmail tabs and the period. Search finds senders and subjects. **Subscriptions only** hides everything else.

## 5. Clean up

```mermaid
flowchart TD
    pick["You tick senders or single emails"] --> button{"Which button?"}
    button -->|"Unsubscribe"| unsub["The app unsubscribes you<br>from each sender"]
    button -->|"Spam"| spam["The emails move to Spam"]
    button -->|"Trash"| trash["The emails move to Trash"]
    button -->|"Keep the newest"| keep["Older emails move to Trash"]
    spam --> starred["Starred emails stay where they are"]
    trash --> starred
    keep --> starred
```

| Button | What happens | Can you undo it? |
| --- | --- | --- |
| **Unsubscribe** | The app asks the sender to stop, see below | You can sign up again on the sender's website |
| **Spam** | The emails move to Spam | Yes: **Undo** right away, or in Gmail for 30 days, then Gmail empties Spam |
| **Trash** | The emails move to Trash | Yes: **Undo** right away, or in Gmail for 30 days, Gmail keeps Trash that long |
| **Keep the newest…** | Each sender keeps as many newest emails as you choose, the older ones move to Trash | The same as Trash |
| **Archive** | The emails leave Inbox and stay in All Mail | Yes: **Undo**, or move them to Inbox in Gmail |
| **Mark as read** | The emails become read | Yes: **Undo**, or mark them unread in Gmail |

![The app asks before it moves emails](https://raw.githubusercontent.com/wiki/sebetelist/gmail-cleanup/images/en-confirm.png)

- Nothing is deleted for good.
- After each step a note at the bottom shows what was done. Its **Undo** button takes the step back.
- Starred emails always stay, even when the whole sender is ticked.
- Only the emails in the chosen tab and period move.

### How unsubscribing works

The app tries three ways, in this order:

1. **One click.** If the sender supports it, the app sends one request to the sender's website, and that's all.
2. **An unsubscribe email.** If the sender asks for an email, the app sends it from your address through Gmail.
3. **A link for you.** Otherwise the app finds the unsubscribe link, in the header or in the text of the email, and you open it yourself.

The app uses each sender's latest email, because old links expire.

## 6. Quit

Close the page. The app quits by itself about 20 seconds after the last page is closed and the last action has finished. If the page never opened, it quits after 5 minutes. While you sign in on Google's page, it waits up to 15 minutes.
