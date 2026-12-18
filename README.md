# Haoquan Chen Personal Site

Source for Haoquan Chen's portfolio-style personal homepage and writing archive.

## Local Preview

```sh
jekyll build
cd _site
python3 -m http.server 4173
```

Then open `http://127.0.0.1:4173/`.

## Structure

- `index.html`: main CV-style homepage.
- `_posts/`: writing entries used by the homepage modal and standalone post pages.
- `_layouts/post.html`: standalone article layout using the same visual language as the homepage.
- `assets/css/cv-home.css`: shared homepage, modal, tag, and post styles.
- `assets/js/cv-home.js`: homepage motion and writing modal behavior.
- `resume.pdf`: current public resume. All download links use `resume_url` in `_config.yml`.
- `assets/files/Resume-Haoquan_Chen-202608.pdf`: compatibility copy for previously shared links.

To update the resume, replace `resume.pdf`, then run `cp resume.pdf assets/files/Resume-Haoquan_Chen-202608.pdf` and commit both together. Use Git history for previous versions instead of creating dated URLs.

## Build

This site is built with Jekyll through the GitHub Pages gem.
