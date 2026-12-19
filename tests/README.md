# Mac 2.8.5 verification

```sh
npx tsc --noEmit
npm run test:security
npm run test:attachments
npm run test:i18n
npm run test:media-cache
npm run test:timeline
npm run test:federated-chat
npm run build
```

The suites use real cryptography with mocked transport and secret storage. They cover signed message tampering, mutual verification, identity replacement, group epochs and membership, offline catch-up, cache-before-cursor ordering, attachment authorization, persistent media cache and eight-language coverage for security, account deletion, password recovery and federation. They do not exercise the native Electron secure-storage bridge or replace two-client acceptance.

Use a server with the upstream friendship fixes and compatible clients. Verify friendship repair, profile add/remove, reconnect refresh, and group messaging between members who have yet to verify each other privately. Verify both directions of the password handshake, profile focus refresh, changed-key rejection, group leave/kick and offline recovery manually. Trust records use the existing macOS secure-storage bridge. A green identity badge requires the mutual password handshake. Cached signature flags are never trusted. Legacy unsigned private history is refused after pinning. Group signatures are checked against server-published keys.

The signed path uses X25519 and Ed25519. Real ML-KEM registration is not implemented. The group attachment suite covers encryption before upload, constrained HTTPS downloads, size limits, and tamper rejection. Previously lost group keys cannot be recovered by upgrading.

应用版本、锁文件根包版本及个人信息页底部均为 **2.8.5**。安装包仅支持 arm64。主说明见 [中文文档](../README_CN.md) 和 [English guide](../README_EN.md)。


## Desktop icon acceptance

- Verify the Profile footer reads `PaperPhonePlus v2.8.5`. Check the verification badge and compare signed, unsigned, and key-pending group message indicators.
- Open the emoji picker and check the category controls and their accessible names. Send an emoji, check Recent, and send a sticker.
- Check the call playback controls, QR scanner, language picker, proxy settings, and the Moments and Timeline entries in the Mac sidebar.

## Media and account acceptance

- Open the packaged app and view avatars, Timeline or Moments media, and chat attachments. Reload offline to verify cached copies, reconnect to verify cached media is reused, and use Profile → Clear cache to verify removal. Verify account and server isolation.
- Upload multiple Timeline images and a video. Check the filename, progress bar, percentage, disabled controls, and recovery from upload failure. Open a post and verify the list returns to its previous position.
- With an isolated 2.6.7 server, check all five inactivity periods, the default of 12 months, successful login timestamp updates, the expiry sweep, and session termination after immediate or automatic deletion.
- Recover a test account with an enrolled authenticator and verify sign-in with the new password. Check handling of invalid or expired codes, disabled enrollment, and revocation of existing sessions.
- Run `npm run verify:mac` to check the signed arm64 app and its notarization, or use `npm run verify:mac -- --allow-unnotarized` to verify architecture and Developer ID signing for a build without a notarization ticket.


## Federated timeline acceptance

- Verify the Moments and Timeline icons in the Discover sidebar against their circular backgrounds in both themes, at rest and on hover. Open both entries.
- Use two federation-enabled test servers with public HTTPS. Enable publishing on the source and allow that source on the reader. Check that a local-only post stays local, a public named post shows the author's username and domain, and a public anonymous post hides the author.
- Confirm enabled sources appear automatically and disabled sources disappear after reopening Timeline. Switch between feeds, load older remote posts, and open a remote post to check that its details are read-only. Verify the local composer hides the public-sharing option when federated publishing is disabled and that it remains usable with a 2.6.8 server.


## Federated contacts and groups

- Use two configured HTTPS test servers. Search for a remote address from the Mac Contacts pane, send and accept a request, compare safety numbers, exchange encrypted text, and remove the relationship.
- Invite a remote contact to an existing group and accept from Contacts → Requests. Try joining via Discover → Scan. Verify the same membership list, text history, and member removal on both servers. Check that voice and video controls remain available for local groups and hidden for remote groups.
- Send an encrypted group image, video, voice clip, and file. Verify playback, single-file save, and batch download. Check that downloaded bytes match the originals and that a recipient missing a key sees the unavailable state.


## LiveKit 2.26.3 acceptance

Use Node.js 22.22 or later for the locked dependency install. On a compatible
server, use two clients to place and receive one-to-one voice and video calls.
Join a group meeting and verify camera, microphone, device switching,
mute/unmute, disconnect, and reconnect.


## Timeline and text appearance

The Timeline suite uses headless Chrome with mocked API responses. Set
`CHROME_BIN` to the Chrome executable if Chrome is installed outside
`/Applications`. The suite checks the desktop back button, snapshot reuse,
video deferral, IndexedDB fallback, cache clearing, and default federation
visibility for enabled and disabled servers.

In the installed app, open a post from a scrolled feed and return to the same
position. Refresh the feed manually and check that reopening a recent post
reuses its snapshot. Enable text appearance and restart the app. Check that it
starts with text appearance locked, then open Message Privacy and unlock it
manually. Verify automatic locking with the selected timeout.


## Video cover and reminder acceptance

- In both composers, select a video that opens on a black frame before showing visible content. Confirm a visible frame is uploaded as the cover. Select an entirely black video and verify it can still be published with the no-cover message. In Timeline, also check the placeholder.
- On Profile, lock text appearance and verify the Message Privacy reminder. Dismiss it and reopen Profile. Verify the reminder returns unless the opt-out was selected. Confirm the Profile footer displays `PaperPhonePlus v2.8.5`.


## 2.8.3 federated chat acceptance

Use two compatible servers with federation enabled. Open an accepted contact
from Contacts and from the chat title. Verify the return action, presence,
signed identity verification, and matching safety numbers. Set a remark and
confirm the other server does not receive it. Verify encrypted media, stickers,
replies, batch download, read receipts, typing, and synchronized expiry.


## 2.8.4 encrypted call acceptance

The security suite covers rejection of legacy call tokens, signed key delivery,
subscription gating, and encryption, decryption, rotation, and tamper
rejection in the installed LiveKit worker.

With a compatible server and multiple upgraded clients, check a direct voice
call, a direct video call, and a group meeting. Verify the encrypted indicator,
participant joins and leaves, reconnect, and call failure when a client cannot
establish encryption.


## 2.8.5 identity reset acceptance

Use a disposable account on a compatible 2.8.5 server. Reset its identity in
the administration console, then sign in on Mac. Check that an enabled second
factor completes before the client installs the new identity and clears old
sender keys. Retry after an interrupted login and verify the same staged keys
are used. Confirm a second device with stale keys receives the localized
enrollment message and verify the new identity with a contact.
