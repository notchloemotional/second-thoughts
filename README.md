# Second Thoughts

A small web app for objects you feel attached to but want to let go of.

1. **Start an object.** Add a photo and a name, choose a pronoun (or skip it), and pick how long to be apart.
2. **Find a box at home.** Put the object away and out of sight.
3. **During the trial.** Tap a counter each time you think of it, open the box or use it. You can also add your own question.
4. **Decision day.** Look at your numbers, then let it go, keep it on purpose, or take one more week.
5. **Memo board.** If you let it go, make a board with sticky notes, text, photos and videos, and share it with a QR code or a link.

## How it works

- Everything is in one file: `index.html`. It doesn't need a server, a build step or any accounts.
- Data is saved in the visitor's own browser: objects, counters and boards in `localStorage`, videos in `IndexedDB`.
- **Limit of this version:** each board is saved on the device that made it. The next owner can open the link, but they won't see the board unless they're on the same device. To make boards truly shared, the next step is to add a small database such as Supabase or Firebase.

## Put it online with GitHub Pages

1. Sign in at github.com, then click **New repository**. Name it, for example `second-thoughts`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**. Drag in `index.html` and this `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, set Branch to `main`, set the folder to `/ (root)`, and click **Save**.
4. Wait a minute or two, then refresh the page. Your site's address appears at the top, for example `https://YOUR-USERNAME.github.io/second-thoughts/`.

To update the site later, upload a new `index.html` to the same repository. GitHub Pages republishes it automatically.
