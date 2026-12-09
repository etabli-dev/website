---
title: "Doc privacy"
app: "Doc"
tool: "/outils/doc"
description: "What Doc stores on your device, which servers it connects to, and how to delete its data."
summary: "Your own Paperless-ngx server, an optional chat server you set up, your Établi hub for the assistant, and scanners on your local network."
lede: "Doc is a client for your own Paperless-ngx server. It keeps settings and the offline copies you choose on your device, keeps tokens in the Keychain, connects only to servers you set up, and has no analytics or tracking."
checked: 2026-12-09
---

## On your device

- Server addresses and display options are stored as app preferences.
- Documents you preview are downloaded to temporary files, limited to 256 MiB.
- Offline copies you choose, and imports or scans waiting to be uploaded, are
  kept in protected app storage that is excluded from device backups.
- A diagnostics list of up to 100 recent requests records only the time, the
  request type, the area (such as "documents") and the HTTP status: no server
  address, document numbers, content or credentials.
- On iPhone and iPad, the favourites and recently used commands of the LaTeX
  reference are stored as app preferences. The reference itself is bundled and
  works offline.
- Chat conversations are not saved. They stay in memory while the app is open.
- On iPhone and iPad, App Lock (off unless you turn it on) uses Face ID,
  Touch ID or your passcode through iOS. Doc only learns whether unlocking
  succeeded.

## Passwords and tokens

- On iOS, the active connection, saved accounts, the chat session and optional
  connection settings (extra request headers and client certificates) are
  stored in the Keychain, readable only on this device after it has been
  unlocked once since starting.
- When you sign in with a password, Doc exchanges it for a token and does not
  keep the password. The chat sign-in also keeps only the session it receives.
- On Android, the API token is encrypted with an app-specific key in the
  Android Keystore and is excluded from backups.

## Network connections

Doc connects only to servers you set up:

- **Your Paperless-ngx server**, at the HTTPS address you enter: searching,
  previews, downloads, uploads and edits, and the background refresh of offline
  copies if you turn it on. Normal certificate checks stay on, and redirects
  that would carry your credentials to another address are refused.
- **Your identity provider**, if your Paperless-ngx server offers single
  sign-on (OIDC). Sign-in opens in the system's web sign-in sheet.
- **An Open WebUI server, for the optional chat.** When you connect the chat
  with its address and your account there, your question, the recent
  conversation and text excerpts from up to five matching documents (up to
  10,000 characters each) are sent to that server, which passes them to the
  model you select.
- **Scanners on your local network.** When you open Network Scanner, Doc looks
  for eSCL (AirScan) scanners with Bonjour and talks directly to the scanner you
  choose. Scans stay on the device until you upload them.
- **Your Établi hub, for the assistant.** On iPhone and iPad, the Assistant
  button connects to an Établi hub, a server you run yourself, at the address in
  Settings → Assistant, which is stored with the app preferences. Doc asks the
  hub whether the assistant is set up, in a request that carries no content and
  names only the app and its version, and shows the button only when it is. Only
  when you tap Start does Doc send your request to the hub. From a document, it
  also sends the document's number and the host name of its Paperless-ngx
  server, never its full address or your token. Nothing else from the app goes
  along. The hub reads what the assistant needs from your servers under the
  rules set there and passes the request to the language models configured on
  it. Changes the assistant proposes are made only after you approve them. Runs
  and saved templates stay on the hub; Doc keeps no copy of them.
- Links in Settings → About open in your browser only when you tap them.

## No analytics or tracking

Doc contains no analytics, advertising, crash-reporting or tracking code, and
needs no Établi account.

## Deleting your data

- **Disconnect** (or **Forget** for a saved account) removes the sign-in from
  the Keychain. Disconnect the chat in the same way.
- **Remove Local Copy** in Offline Documents deletes an offline copy. Offline copies stay when you
  switch accounts, so remove them before you forget an account.
- **Clear Diagnostics** empties the diagnostics list.
- Deleting the app removes its files and preferences. iOS can keep Keychain
  items after an app is deleted, so disconnect first if you want the sign-in
  removed as well. On Android, **Disconnect** in Settings removes the token, and
  uninstalling removes everything.
- Documents on your Paperless-ngx server are not affected by any of this.
