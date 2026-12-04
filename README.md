# Outlook Team Manager

One window for a whole list of Outlook mailboxes. See which accounts are healthy, open any inbox and read the mail, without signing in and out.

**Made by [X3KLE](https://github.com/X3KLE)** · about 3,100 lines of JavaScript, HTML and CSS

> Not made by or connected to Microsoft. Every account and message shown here is made up.

![An account list, an inbox and an open email side by side](images/inbox.png)

## What it does

- **Every account in one list**, with a live status for each: green for working, yellow for a temporary problem, red for an expired sign-in.
- **Six folders per mailbox:** Inbox, Junk, Sent, Drafts, Archive and Deleted.
- **A full reading view** that shows emails with their original formatting.
- **A filter box** that finds an account as you type, and running totals for each status.
- **Read-only access to mail.** It asks Microsoft for permission to read, so it can't send, change or delete a message.

| The whole list at a glance | Filter as you type |
|---|---|
| ![Accounts with green, yellow and red status](images/accounts.png) | ![Three accounts matching the filter](images/filter.png) |

## How it's built

```mermaid
flowchart LR
  A["Desktop window<br/>Electron"] --> B["Local server<br/>Node.js and Express"]
  B --> C["Background checker<br/>every 5 minutes"]
  B --> D["Encrypted<br/>token store"]
  B --> E["Microsoft Graph<br/>read-only mail"]
  C --> E
```

- **The interface** is plain HTML, CSS and JavaScript, with no framework.
- **The server** runs on your own PC. It holds the account list, talks to Microsoft and passes mail to the window.
- **The checker** visits every account in the background, five at a time by default, so a long list doesn't flood Microsoft with requests.

## The hard parts

- **Staying signed in.** Microsoft's access tokens run out quickly. The app renews them quietly and only marks an account red when Microsoft says a person has to sign in again.
- **Telling "slow down" from "broken".** When Microsoft limits requests, the account turns yellow and is tried again on the next round. It isn't reported as a failed sign-in.
- **Many accounts, one token store.** Two renewals at the same moment could overwrite each other, so everything that touches the store waits its turn.
- **Showing emails safely.** An email is a web page written by a stranger. Each one opens in a sealed frame, and the email's own scripts are blocked.

## Security

- Sign-in tokens are encrypted on disk with AES-256-GCM, which also detects tampering.
- Sign-in uses OAuth with PKCE, so there's no app secret to leak.
- The desktop window runs sandboxed, with no direct access to the computer.

**Accounts are added by an automated sign-in.** It drives a browser using a saved list of logins, so this isn't a passwordless tool. The encryption above covers the sign-in tokens, not that list.

## Where it stands

It's a personal tool, not a released product, and it has no automated tests yet. It works with personal Microsoft accounts by default.

## Built with

Node.js, Express, Electron, MSAL (Microsoft's sign-in library), Microsoft Graph and Puppeteer.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
