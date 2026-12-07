# Li-Ting Ku — personal website

Live at **https://litingku.github.io**. Built with [Academic Pages](https://github.com/academicpages/academicpages.github.io) (Jekyll), the same template as primoku.github.io.

## Where to edit things

You can edit every file below right on GitHub: open the file, click the ✏️ pencil, then **Commit changes**. The site rebuilds by itself in 1–2 minutes.

| What | File |
|---|---|
| Name, sidebar bio, location, hometown, school, email, GitHub/LinkedIn/Scholar links | `_config.yml` (the `author:` section) |
| "About me" text | `_pages/about.md` |
| Publications (paper and code links) | `_pages/publications.md` |
| Talks, posters and awards | `_pages/talks-awards.md` |
| Leadership and service | `_pages/service.md` |
| Profile photo | replace `images/profile.jpg` (a square photo works best) |
| CV | replace `files/LitingKu_CV.pdf` with the new PDF (keep the same file name); the CV tab (`_pages/cv.html`) shows it automatically. Same for the résumé: `files/LitingKu_Resume.pdf` |
| Top menu links | `_data/navigation.yml` |
| Software and Projects pages | one file per item in `_portfolio/`; put `kind: software` or `kind: project` in its header to choose the tab (for a project, also add `permalink: /projects/short-name/` so the Projects tab stays highlighted) |

## Publishing settings

In the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**. The workflow in `.github/workflows/jekyll.yml` builds and publishes the site on every push to `main`.
