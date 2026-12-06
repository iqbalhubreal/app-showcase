# App showcase

A static site (GitHub Pages) with a Pages CMS admin for adding apps, links and downloads.

## Set up (about 5 minutes)
1. Create a GitHub repo and upload everything in this folder, including the hidden `.pages.yml` and `.nojekyll`.
2. Repo **Settings > Pages**: set Source to "Deploy from a branch", branch `main`, folder `/ (root)`. Your site goes live at `https://USERNAME.github.io/REPO/`.
3. Open https://app.pagescms.org, sign in with GitHub and add your repo.
4. In Pages CMS, open **My apps**, set your site title and add apps:
   - **Web app**: paste the Live link.
   - **Android or Windows**: upload the zip, apk or exe in "Download file", or paste a link in "External download link".
5. Save. Pages CMS commits to GitHub, and the site updates in a minute or two.

## Notes
- Uploaded files go in `media/`. GitHub rejects files over 100 MB, so for big builds create a GitHub Release and paste its link in "External download link".
- Keep the repo public so visitors can download the files.
- No build step is needed. Edit `index.html` to change the design.
