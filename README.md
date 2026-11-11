# Zachary Prager ePortfolio

Plain HTML/CSS, no build step. Pages share `assets/style.css`.

| Requirement | Where |
|---|---|
| Welcome statement | `index.html` |
| About Me | `about.html` |
| Resume (view + download) | `resume.html`, `assets/ZacharyPrager_Resume.pdf` |
| Career Goals | `goals.html` |
| Projects + Discovery Project Feature | `projects.html`, `projects/claudewatch.html` |

## Before submitting
- Add `assets/img/headshot.jpg`, `assets/img/about.jpg`, `assets/img/claudewatch-build.jpg`
  (the last one must be a photo you took) and swap the `.placeholder` divs for `<img>` tags (search for `TODO`).

## Adding a project
Copy a `.card` in `projects.html`. For a full write-up, copy `projects/claudewatch.html`.

## Deploy (GitHub Pages)
    git init && git add . && git commit -m "Initial ePortfolio"
    gh repo create ZacharyPrager.github.io --public --source . --push
Site goes live at https://zacharyprager.github.io
