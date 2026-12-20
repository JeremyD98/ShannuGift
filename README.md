# Shannu's Scrapbook

A password-protected Christmas scrapbook.

`index.html` holds the whole scrapbook, with every note and photo, encrypted (AES-256). Only the password unlocks it.

## Publish on GitHub Pages

1. Create a new repository and upload `index.html` (this README is optional).
2. Go to **Settings → Pages**, set the source to **Deploy from a branch**, pick `main` and `/ (root)`, then save.
3. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Give the password to the recipient separately, not in this repo.
- The page needs `https` to unlock, which GitHub Pages provides.
- Unlocking takes a second or two on purpose, which makes password guessing slow.
