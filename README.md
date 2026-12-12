# YourF Mail for Claude

Connects Claude to your own [YourF](https://yourf.com) account: filter and classify mail, create folders and file messages, save drafts and send, read in batches and search, manage your calendar and meetings with in-app invitations, start chess games, read and answer messages and Teams channels, and write notes.

## What the server's tools can do

The YourF server (`https://yourf.com/mcp`) has tools that change things. Every one is first prepared and runs only after you approve the exact content and targets in YourF.

- **Send:** send email, send direct messages, post in Teams channels, send in-app meeting invitations, and send an unsubscribe request to a mailing list.
- **Publish:** optionally create a public share link (title and cover) for a chess game, visible to anyone with the link.
- **Delete or remove:** move mail to Trash (recoverable), move or archive mail, and end a meeting you host.
- **Create or change:** drafts, mail folders, read/unread state, calendar events, meetings, chess games, notes and note folders.
- **Not possible:** permanent deletion of mail, payments, or changing account access or passwords.

## Setup
Install the plugin, then connect the `yourf-mail` server and approve the permissions you want on yourf.com. Every change must be approved in YourF before it runs.

## Limits
Google-connected mail, encrypted chats, shared notes and attachment contents are not available. Meeting invitations go to YourF accounts only.


## Install in Claude Code

```
/plugin install yourf-mail --marketplace Guydesalomon/yourf-claude-plugin
```

## Links

- [Privacy policy](https://yourf.com/privacy)
- [Terms of service](https://yourf.com/terms)
- [Support](https://yourf.com/support)
