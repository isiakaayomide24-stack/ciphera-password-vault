# Ciphera — Password Generator & Vault

A modern, self-contained password generator and on-device vault built with plain HTML, CSS, and JavaScript. No build tools or dependencies required.

Created by **Ayomide Isiaka**. 🔐

## Features
- 🔑 Cryptographically secure generation via `crypto.getRandomValues`
- 🎚️ Adjustable length from 8 to 64 characters
- ✅ Uppercase, lowercase, numbers, and symbols toggles
- 🚫 Optional "avoid ambiguous characters" mode (`O`, `0`, `l`, `1`, `I`, `|`)
- 📊 Live strength meter with entropy (bits) estimate
- 💾 Save generated passwords to a built-in **Vault** with custom names
- 👁 Reveal, copy, or delete individual saved passwords
- 🧹 Clear the whole vault at once
- ⧉ One-click copy for the current password
- 🌗 Light/dark theme (saved in localStorage)
- 📱 Responsive layout for desktop and mobile

## Run it
Open `index.html` in any modern browser.

Or serve locally:
```bash
cd password-generator
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## The vault
Generated passwords are **not** saved automatically. Click **Save** on the generator, give the password a name (e.g. *Gmail*), and it appears in the **Vault** tab. From there you can reveal, copy, or delete entries.

Vault entries are stored in your browser's `localStorage` under `ciphera-vault-v1`. They stay on this device and are never sent anywhere.

> ⚠️ **Security note:** `localStorage` is not encrypted. This vault is convenient for personal use, but for real-world credentials you should use a dedicated password manager (such as Bitwarden or 1Password) or add client-side encryption. Do not store high-value passwords in a browser vault on a shared computer.

## Put it on GitHub
This folder is GitHub-ready. See [SETUP_GITHUB.md](SETUP_GITHUB.md) for three ways to publish it:
- Drag-and-drop upload via the GitHub website (no Git needed)
- GitHub CLI (`gh repo create ... --push`)
- Plain Git (`setup-git.ps1` → `git push`)

Includes a `.gitignore` and an MIT `LICENSE` under Ayomide Isiaka's name.

## Files
- `index.html` — app structure and views
- `styles.css` — theme, layout, vault, and animations
- `script.js` — generation, strength meter, vault storage, and UI controls
- `.gitignore` — keeps OS/secret files out of the repo
- `LICENSE` — MIT license
- `setup-git.ps1` — initializes the repo and makes the first commit
- `SETUP_GITHUB.md` — step-by-step publishing guide

## Customize
- Change the character pools in `CHAR_SETS` inside `script.js`.
- Adjust the length range on the `lengthRange` input in `index.html`.
- Tweak colors via the CSS variables at the top of `styles.css`.
