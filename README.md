# Yalni S — Portfolio

## Technologies used
- Frontend: HTML5, CSS3, JavaScript (Vanilla JS)
- Assets: profile photo, project preview, certificate images/documents, resume PDF
- Backend: Not used. This is a static portfolio website; GitHub Pages can host it directly.

## Run locally
Open `index.html` in Chrome. Keep the `css`, `js`, and `assets` folders beside it.

## GitHub Pages deployment
1. Create a **Public** repository (for example `my-portfolio`).
2. Extract this ZIP. Upload the contents of this folder to the repository root (not the ZIP itself).
3. Commit the files.
4. Open **Settings → Pages**.
5. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the public URL.

## Update assets
- Profile image: replace `assets/img/yalni-profile.jpg` (keep the same name/extension).
- Resume: replace `assets/resume/Yalni_S_Resume.pdf` (keep the same filename).
- Certificates: add files under `assets/certificates/`.

## Backend note
No backend/API/database is connected in this portfolio. The contact action opens the visitor's email app; it does not send or store messages on a server.
