**English** · [Русский](Подсчёт-и-подписки)

# Counts and subscriptions

## Why Gmail shows fewer emails

The app counts every email you received, archived ones too. Gmail's tabs show only the inbox, and they count conversations rather than emails.

| | Gmail's tabs | Gmail Cleanup |
| --- | --- | --- |
| Archived emails | Not shown | Counted |
| A conversation of 5 emails | 1 | 5 |
| Sent emails and drafts | Not in the tabs | Not counted |

So a sender with 3 emails in the inbox and 7 in the archive shows 10 in the app.

## How emails are counted

```mermaid
flowchart TD
    all["All Mail in Gmail"] --> skip["Leave out sent emails, drafts<br>and emails from yourself"]
    skip --> period["Keep the chosen period"]
    period --> tab{"Which Gmail tab?"}
    tab --> promotions["Promotions"]
    tab --> social["Social"]
    tab --> updates["Updates"]
    tab --> forums["Forums"]
    tab --> primary["None of these: Primary"]
```

Gmail's settings can limit what other apps see to 1,000, 2,000, 5,000 or 10,000 emails. When the app gets one of these numbers of emails, or just under it, it tells you where to turn the limit off.

## How senders are grouped

| Emails from | One row for |
| --- | --- |
| `news@mail.example.com`, `offers@example.com` | `example.com`: one company, all its addresses |
| `news@mail.shop.co.uk` | `shop.co.uk`: endings like `.co.uk` count as one |
| `friend@gmail.com`, `someone@yahoo.com` | Each address on its own: many people use these services |
| `writer@substack.com` | Each address on its own: newsletter services send for many people |

## How subscriptions are found

```mermaid
flowchart LR
    email["Every email of a sender"] --> check{"Sent through a mailing list?<br>It has List-Unsubscribe or List-Id"}
    check -->|"yes, even once"| sub["The sender is a subscription"]
    check -->|"never"| person["A person or an ordinary service"]
```

- One such email is enough, as in Gmail: a person who also sends you a newsletter counts.
- Gmail's own **Manage subscriptions** page lists only senders that wrote in the last few months. The app also counts lists that went quiet long ago, because their emails still take up space.
- The app looks at all tabs and the whole period it read, not only at what is on the screen.
