# Projects

A home-screen web app for your projects. Each project gets a card with its emoji and next step. Every change is saved on your phone straight away and backed up automatically to a private GitHub repository.

## One-time setup (about 10 minutes, on a computer)

### 1. Make the private repository for your data
1. On GitHub, click **New repository**.
2. Name it `projects-data`, set it to **Private**, and tick **Add a README file**.
3. Click **Create repository**.

### 2. Put the app online with GitHub Pages
1. Make another repository called `projects-app`. Make it **Public**: free GitHub Pages needs a public repository. This one holds only the app's code, never your data or your key.
2. Click **Add file → Upload files**, drag in every file from this folder, and commit.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute or so the app is at `https://YOUR-USERNAME.github.io/projects-app/`.

### 3. Make an access key that can only touch `projects-data`
1. Go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name: `Projects app`. Expiration: the longest you're comfortable with. Put a reminder in your calendar to renew it.
3. Repository access: **Only select repositories**, then pick `projects-data`.
4. Permissions → Repository permissions → **Contents: Read and write**. Leave everything else off.
5. Generate it and copy the key (it starts with `github_pat_`).

### 4. Install it on your iPhone
1. Open the Pages address in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open **Projects** from the new home-screen icon. The icon keeps its own storage, separate from Safari, so always use the icon.
4. Tap the gear icon, enter your GitHub username, `projects-data`, and the key, then tap **Connect**.

The status line under "Projects" then says **Backed up to GitHub**.

## How your data is protected
- **On the phone:** saved the moment you change anything, and it works offline.
- **On GitHub:** a second or two after each change, `projects.json` is saved to `projects-data`. Each save becomes a commit, so every earlier version is kept.
- **Undo anything:** open `projects-data → projects.json → History` on GitHub, pick a version, copy its contents into a file, then use **Settings → Restore from file** in the app.
- **Extra copy:** **Settings → Save a copy** writes a dated file to Files or iCloud Drive whenever you like.
- **Two devices:** if both changed before syncing, the newer version wins. The other device's version is saved to `conflicts/` in the repository, so nothing is lost.
- **Lost phone:** delete the key on GitHub (Fine-grained tokens → Delete). Your data is safe in the repository.

## Using it
- **+** starts a new project. Tap the emoji square and pick any emoji from your keyboard.
- Tap a card to open the project. Tick the big circle to finish the next step; the following step moves up.
- **Waiting on something?** turns the card dashed and shows what you're waiting for in place of the next step. Tap **Clear** when it arrives.
- Tap a step's text to edit it. Use the arrow to move it earlier and × to delete it. Undo appears at the bottom for a few seconds.
- **Categories:** tap **+ Category** under a project's name, or pick one when you create it. The home screen then groups projects by category, and the buttons at the top show one category at a time. A category disappears when no project uses it.
- **Light or dark:** **Settings → Appearance** has System (follows your iPhone), Light and Dark. Each device remembers its own choice.
- **Focus:** open a project and tap the star to put it in the Focus group at the top of the home screen. Tap it again to take it out.
- Tap the project's name to rename it, or its emoji to change it.

## Updating the app later
Upload the changed files to `projects-app` again. Your data isn't touched, because it lives on your phone and in `projects-data`.
