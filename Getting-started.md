## Prepare your mailbox

Newskill reads newsletters from one or more IMAP folders. The usual setup:

1. Use a mailbox that receives your newsletters: your own, or a separate address just for newsletters.
2. Create a folder per newsletter (or per topic).
3. Add a filter rule at your mail provider that moves each newsletter into its folder, e.g. by sender.

Newskill marks imported mails as read. It never deletes mails.

> Many providers require an app password for IMAP instead of your normal password.

## First login

Log in with your OIDC account, or with username and password ([Local accounts](Local-accounts), since v14.2). The start page shows **Getting started** with three steps. The card stays until you set a feed reader in your profile or hide it.

1. **Add a mailbox:** enter the IMAP server and login, then check it with **Test connection**. Newskill only connects via IMAPS (encrypted). Errors are explained in plain words: login, server, port, certificate or folder.
2. **Create your first feed:** pick the mailbox and the folder. Newskill loads the folders from the server; none is preselected, and the page warns you if you pick the inbox. Sent, drafts, spam and trash are hidden.
3. **Subscribe in your reader:** the feed page shows the RSS link with **Copy RSS link**. Add it to your reader, or import the OPML file once to get all feeds.

The first fetch runs in the background within about a minute. Until then the feed page says when to expect it.

Forms warn you when you leave a page with unsaved changes.

## Language

The interface is available in English and German. It follows your browser language; you can change it under **Profile › Appearance**. Admins choose the fallback for everyone else under **Admin › General**.
