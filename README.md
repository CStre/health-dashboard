# health-dashboard

A private, passphrase-protected page, served with GitHub Pages.

Everything it shows is encrypted. This repository holds only what a browser
needs to ask for the passphrase and decrypt the content locally. The page's own
code and layout are inside the encrypted file too, so nothing here describes
what it contains.

## Files

| File | What it is |
|---|---|
| `index.html` | The unlock screen, with the key-derivation library and fonts inlined. |
| `data.enc.json` | The encrypted content: the page's code, styles and data, sealed together. |
| `apple-touch-icon.png` | The icon used when the page is added to a phone's home screen. |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are. |

## How it works

1. You enter the passphrase. It never leaves the browser.
2. A key is derived from it with **Argon2id**: 18 chained passes, each using
   128 MiB of memory and 3 iterations. This is deliberately slow and
   memory-hard, so guessing passphrases is expensive even with dedicated hardware.
3. The file is decrypted with **AES-256-GCM**. A wrong passphrase fails the
   authentication check, so nothing partial is ever decrypted or shown.
4. The decrypted page is rendered from memory. Reloading or closing it discards everything.

There is no server, no account, no analytics and no third-party request: the
page loads nothing beyond the files above.

## Notes

- Security rests entirely on the passphrase. The encrypted file is public, so
  it must be long and random.
- The encrypted content is padded to whole mebibytes, so the file's size says
  little about what it holds.
- This repository is regenerated as a single commit on each update.

## Credits

- [hash-wasm](https://github.com/Daninet/hash-wasm) (MIT) for Argon2id
- [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) (SIL Open Font License)
