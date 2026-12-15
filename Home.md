**English** · [Русский](Главная)

# Gmail Cleanup

Gmail Cleanup shows who fills your Gmail, unsubscribes you from mailing lists and moves the emails you don't need to Trash or Spam. It is a small program that runs on your own computer and shows its page in your browser.

![Senders on the left, the emails of the selected sender on the right](https://raw.githubusercontent.com/wiki/sebetelist/gmail-cleanup/images/en-main.png)

## The big picture

```mermaid
flowchart TD
    you(["You"]) --> page["The app's page<br>in your browser"]
    page <--> app["Gmail Cleanup<br>on your computer"]
    app <--> gmail[("Your Gmail")]
    app <--> google["Google sign-in"]
    app -.->|"only when you unsubscribe"| senders["Senders' websites"]
    app -.->|"is there a new version?"| github["GitHub"]
```

There is no server in the middle. The app talks to Google directly, and your mail goes nowhere else. It contacts senders' websites only when you click **Unsubscribe**, and asks GitHub only whether a new version is out.

## Pages

| Page | What it explains |
| --- | --- |
| [How it works](How-it-works) | Every step from the first start to a cleaner mailbox |
| [Sign-in and privacy](Sign-in-and-privacy) | The two ways to sign in, what the app keeps and what it sends |
| [Counts and subscriptions](Counts-and-subscriptions) | Why the numbers differ from Gmail's, and how subscriptions are found |
| [Inside the code](Inside-the-code) | The files, what each one does and how a click reaches Gmail |
| [Tests and releases](Tests-and-releases) | How every change is checked, how the `.exe` is built and how the app updates itself |

How to download and set up the app is in the [README](https://github.com/sebetelist/gmail-cleanup#readme).
