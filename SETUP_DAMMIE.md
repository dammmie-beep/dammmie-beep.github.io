# Putting your site live

Your site will be at **https://dammmie-beep.github.io**.

## 1. Create the repo
1. On GitHub, create a new **public** repository named exactly `dammmie-beep.github.io`, with no README.
2. Open the repo's **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions**, and save.

## 2. Push these files
From inside this folder:

```bash
git init -b main
git add .
git commit -m "Initial portfolio site"
git remote add origin https://github.com/dammmie-beep/dammmie-beep.github.io.git
git push -u origin main
```

## 3. Turn on Pages
1. Open the **Actions** tab and wait about 4 minutes for **Deploy site** to show a green tick.
2. Go to **Settings → Pages**, set Source to **Deploy from a branch**, and choose the branch **gh-pages** (not main).
3. After about a minute, visit https://dammmie-beep.github.io.

## Things to fill in (search the files for `TODO`)
| What | File |
|---|---|
| Your photo (keep the filename `prof_pic.jpg`) | `assets/img/prof_pic.jpg` |
| Email, LinkedIn, Medium handle | `_data/socials.yml` and the top of `_data/cv.yml` |
| University name | `_data/cv.yml` → Education |
| EqualyzAI start date; DSN internship dates and bullet points | `_data/cv.yml` → Experience |
| Full co-author list for the arXiv paper | `_bibliography/papers.bib`, `_data/cv.yml` |
| Medium feed (this switches on the Writing page) | `_config.yml` → `external_sources`, then `nav: true` in `_pages/blog.md` |
| PDF CV download button | add the PDF to `assets/pdf/`, then uncomment `cv_pdf` in `_pages/cv.md` |
| Results, screenshots, and tech stack for each project | `_projects/*.md` |

## Editing later
- New project: copy any file in `_projects/` and change its front matter.
- News item: add a dated file to `_news/`.
- New paper: add a BibTeX entry to `_bibliography/papers.bib`, with `selected = {true}` if you want it on the home page.
