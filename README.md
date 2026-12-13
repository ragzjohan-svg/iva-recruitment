# IVA Recruitment

Quiz page and phone admin app for recruiting new IVA contractors.

- `index.html`  the quiz (send this link to applicants)
- `admin.html`  the admin app (open on your phone, then Add to Home screen)
- `config.js`   the ONLY file to edit: paste the Apps Script web app link here
- The scoring, the answer key and all applicant data stay in Apps Script and the Google Sheet, never in this repo.

## Put it online (GitHub Pages)
1. GitHub > New repository, name it `recruitment`, set it to Public.
2. Add all the files in this folder (Add file > Upload files), then Commit.
3. Settings > Pages > Deploy from a branch > `main` / root > Save.
4. After a minute the links are:
   - Quiz:  https://YOUR-USERNAME.github.io/recruitment/
   - Admin: https://YOUR-USERNAME.github.io/recruitment/admin.html
5. Deploy the Apps Script web app (see Code.gs header), paste its link into `config.js`, commit.
