# Text Locker 🔒

Lock text, notes or links with a password and share them as a single link. Everything runs in your browser. There is no server, no account and no tracking.

**Live:** <https://vidkuralt.github.io/text-locker/>

## What it does

- **Lock**: type any text (links, notes, a message), choose a password, and get a link you can share.
- **Unlock**: open the link (or paste it), enter the password, and read the text. Links inside the text are clickable.
- The locked data travels in the part of the link after `#`. Browsers never send that part to a server, so not even the page host sees it.
- One file, no dependencies, works offline. You can download `index.html` and open it from your disk.

## How to use it

### Lock something

1. Open the page and stay on the **Lock** tab.
2. Paste or type your text.
3. Enter a password twice. Several random words (for example `maple rocket tundra violin`) are much stronger than a short complex password.
4. Press **Lock**.
5. Copy the result:
   - **Copy link**: a link that opens directly in the Unlock tab.
   - **Copy as text block**: the same data as JSON, for pasting into a message or file.
   - **Copy as YAML**: the same data as YAML, handy for config files (for example a Jekyll `_data/*.yml` file).
6. Send the link and the password **through different channels** (for example the link by email and the password by phone).

### Unlock something

1. Open the link. The page switches to the **Unlock** tab by itself.
   (Or open the page, go to **Unlock** and paste a link, a JSON block or a YAML block.)
2. Enter the password and press **Unlock** (or Enter).
3. The text is hidden again after 5 minutes unless you untick the option. **Hide now** clears it right away.

## Host your own copy

**GitHub Pages (2 minutes)**

1. Click **Fork** at the top of this repository.
2. In your fork go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
3. After a minute it is live at `https://<your-username>.github.io/text-locker/`.

**Any web server or locally**

Copy `index.html` anywhere and open it. It needs a modern browser (Chrome, Edge, Firefox or Safari from 2020 onward) and must be served over `https://` or opened as a local file, because browsers only expose Web Crypto in secure contexts.

## Security

| | |
| --- | --- |
| Key derivation | PBKDF2-SHA-256, 600,000 iterations, random 16-byte salt |
| Encryption | AES-256-GCM, random 12-byte IV (authenticated: a wrong password or a modified link is rejected) |
| Implementation | The browser's built-in Web Crypto API, no third-party code |
| Network | The page loads nothing from other sites and sends nothing anywhere |

**Know the limits:**

- **The password is the only protection.** Anyone who has the link can try passwords offline as fast as their hardware allows. A weak password can be guessed. Use a long passphrase.
- **There is no recovery.** A forgotten password cannot be reset.
- **A link is not a secret store.** If you post a locked link publicly, assume people will try to break it. Revoke or change whatever it points to if the password may have leaked.
- **Your device matters.** A compromised computer or browser extension can read what you type. Use a device you trust for locking.
- This is a personal project and has not been independently audited.

## Data format

Locked data is a small JSON object:

```json
{ "v": 1, "iter": 600000, "salt": "<base64>", "iv": "<base64>", "data": "<base64 ciphertext + GCM tag>" }
```

In a link it is UTF-8 encoded, then base64url-encoded, and placed after `#`:

```
https://vidkuralt.github.io/text-locker/#eyJ2IjoxLCJpdGVyIjo2MDAwMDAs...
```

To decrypt it yourself: derive a 256-bit key with PBKDF2-SHA-256 from the password, `salt` and `iter`, then AES-GCM-decrypt `data` with `iv`. The plaintext is UTF-8 text.

## Contributing

Issues and pull requests are welcome. Please keep it a single dependency-free file.

## Licence

[MIT](LICENSE) © 2026 Vid Kuralt
