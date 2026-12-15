**English** · [Русский](Вход-и-личные-данные)

# Sign-in and privacy

## Two ways to sign in

| | Sign in with Google | App password |
| --- | --- | --- |
| What you need | Your own free Google key, made once in Google Cloud | 2-Step Verification and an app password |
| Does the app see your password? | No: Google gives it a temporary access key | It sees the app password, never your main password |
| How long the sign-in lasts | Until you close the app | Until you close the app |
| How to take access back | The [connections page](https://myaccount.google.com/connections) of your Google account | Delete the [app password](https://myaccount.google.com/apppasswords) |

The steps to make a Google key are in the [README](https://github.com/sebetelist/gmail-cleanup#sign-in-with-google).

## Signing in with Google, step by step

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant App as Gmail Cleanup
    participant Google
    You->>App: Sign in with Google
    App->>Google: opens Google's page and asks which account
    You->>Google: choose the account
    Google->>App: a one-time code
    App->>Google: the code and the proof
    Google-->>App: your email address
    App->>Google: asks for access to this account's mail
    You->>Google: Continue
    Google->>App: a one-time code
    App->>Google: the code and the proof
    Google-->>App: an access key, kept in memory only
    App->>Google: reads and moves your emails with that key
```

- The app asks twice, so that the mail permission is asked for exactly the account you chose.
- For each sign-in the app makes a random secret and proves it when it exchanges the code. This is called PKCE: a code that someone else catches is useless to them.
- Google sends your browser back to the app at `http://127.0.0.1`, an address that only your own computer can reach.

## What stays where

```mermaid
flowchart LR
    subgraph disk["Saved next to the app"]
        key["google_client.json<br>your Google key"]
        settings["settings.json<br>language, period, theme"]
    end
    subgraph memory["In memory, gone when the app quits"]
        token["The access key<br>or the app password"]
        list["Senders and email headers"]
    end
    subgraph gmail["In your Gmail"]
        mail["Your emails"]
    end
```

- `google_client.json` tells Google which app is asking. It gives no access to mail by itself, but don't share it.
- Your emails stay in Gmail. The app keeps only what it needs to show the list, and only while it runs.

## Who the app talks to

| Whom | When | What for |
| --- | --- | --- |
| Google | While you sign in and work | Signing in, reading headers, opening an email, moving emails, sending unsubscribe emails |
| Senders' websites | Only when you click **Unsubscribe** | One request to the unsubscribe link from the sender's own email |
| GitHub | When the page opens | To see whether there is a new version. GitHub learns nothing about your mail |

There is nobody else, and no server of ours in the middle.

## Protection

- **Other websites can't use the app.** It listens only on this computer, and every request must carry a random key that only the app's own page knows.
- **Emails come from strangers,** so the app limits how much of each email it reads. It sends unsubscribe requests only to public websites, never to your router or to this computer, and doesn't follow redirects.
- **Reading is private.** Emails open with pictures blocked and stay unread in Gmail.
- **Nothing is lost by mistake.** Emails go to Trash or Spam and are never deleted for good. Starred emails stay.
