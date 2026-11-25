# Ciphera — Password Generator & Local Vault

A password generator and on-device vault built with plain HTML, CSS and JavaScript. No framework, no build step, no dependencies.

Ciphera treats the password as the primary object on the page: large type, a readable entropy readout, and a vault that lives beside the generator instead of behind a settings menu.

## Features

- Cryptographically secure generation with `crypto.getRandomValues`
- Length from 8 to 64 characters
- Upper-case, lower-case, number and symbol sets
- Optional avoidance of ambiguous characters (`O`, `0`, `l`, `1`, `I`, `|`)
- Live strength label, entropy estimate and guidance
- Save generated passwords to a named local vault
- Reveal, copy and delete individual entries
- Clear the entire vault at once
- One-click copy for the current password
- Light and dark themes, stored in `localStorage`
- Responsive layout for desktop and mobile

## Run it

Open `index.html` in any modern browser.

Or serve it locally:

```bash
cd password-generator
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## The vault

Generated passwords are not saved automatically. Choose **Save to vault**, name the entry, and it appears under the **Vault** tab. Entries can be revealed, copied or deleted from there.

Entries are stored in the browser under the `ciphera-vault-v1` key and never leave the device.

**Security note:** `localStorage` is not encrypted. This vault is convenient for personal, low-risk use. For real credentials, use a dedicated password manager or add client-side encryption before storing. Avoid a browser vault on a shared computer.

## Publishing

This folder is ready for GitHub. See `SETUP_GITHUB.md` for website upload, GitHub CLI, and plain Git workflows. The repository already includes an MIT `LICENSE`, a `.gitignore`, and a `setup-git.ps1` helper with the author details filled in.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App shell, generator, vault, save dialog |
| `styles.css` | Design tokens, layout, controls, responsive rules |
| `script.js` | Generation, strength calculation, vault storage, interface state |
| `SETUP_GITHUB.md` | Publishing walkthrough |
| `setup-git.ps1` | Initialises the repository and first commit |
| `LICENSE` | MIT licence |
