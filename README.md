# CSC 324 Portfolio

This is my CSC 324 (Software Design and Development, Fall 2026) portfolio, built as a [Hugo](https://gohugo.io/) website with the [hugo-book](https://github.com/alex-shpak/hugo-book) theme. There is one page per competency.

## A note on generative AI

- **The competency content is mine.** Everything written on the competency pages is my own writing, based on my own work. Claude (Anthropic) only did light grammar and typo checks on it: spelling, punctuation, capitalization, and a few small fixes such as a repeated phrase or a wrong method name. Each list of what I changed was shown to me before I published it.
- **Claude Code helped me build the website itself.** That means the Hugo setup, the theme configuration, the page layout code, the styling, the status icons and the key on the home page, and the build workflow.
- **Claude also helped with presentation.** It formatted code snippets, made the links to our project repo, and wrote the image captions, the image descriptions for screen readers, and the short labels in the status key.
- **AI use in the project itself** (the code, tests and documents the competencies point to) is described on each competency page under "Generative AI use."

## View it without installing anything

A ready-to-open copy of the site is in the [`site/`](site/) folder, so Hugo is not needed.

1. Download this repo: on GitHub, click **Code → Download ZIP**, then unzip it. (Cloning with `git clone https://github.com/mitchydev/portfolio.git` also works, and `--recurse-submodules` is not needed for this.)
2. Open `site/index.html` in any web browser (double-click it).

The links between pages work offline. The search box in the sidebar may not work when the page is opened as a file. This copy is a snapshot of the latest build. It is regenerated with:

```bash
HUGO_UGLYURLS=true HUGO_RELATIVEURLS=true hugo --minify --baseURL "/" --destination site
```

## Or run it with Hugo

You need [Hugo](https://gohugo.io/installation/) (the **extended** edition, version 0.158 or newer; I built it with 0.169.0) and Git.

```bash
git clone --recurse-submodules https://github.com/mitchydev/portfolio.git mitchydev-portfolio
cd mitchydev-portfolio
hugo server
```

Then open the address Hugo prints on the line that starts with `Web Server is available at`. It is usually **http://localhost:1313/portfolio/**. The `/portfolio/` at the end is required. Press `Ctrl+C` in the terminal to stop the server.

If the page says "Page not found" or is blank:

- **Clone into a new folder.** The commands above clone into `mitchydev-portfolio` on purpose. If you already have a folder named `portfolio`, for example another student's portfolio, a plain `git clone` stops with "destination path 'portfolio' already exists", and `cd portfolio` then opens that other folder.
- **Use `git clone`, not Download ZIP.** GitHub's ZIP download leaves out the theme, so every page comes out blank. If you cloned without `--recurse-submodules`, the theme folder is also empty. Run `git submodule update --init` and try again.
- **Check your Hugo version** with `hugo version`. It must be 0.158 or newer.
- On a Mac, `brew install hugo` installs a suitable version.
- `hugo --minify` builds the finished site into a `public/` folder instead of serving it.

This site is not published on GitHub Pages. The deploy workflow in `.github/workflows/hugo.yml` only runs when started by hand, so running it locally is the way to see it.

## Reading it without running it

The pages are Markdown files in `content/competencies/`:

- `required/`: the twelve required competencies
- `advanced/`: my advanced competencies (Security, Accessible Design, Testing Technologies, and Quality, which is a team competency)
- `content/grade-requirements.md`: the grading tiers from the syllabus

GitHub shows these files as plain text. The settings block at the top of each file (between the `+++` lines) is not part of the writing. Lines like `{{< pdf-preview … >}}` or `{{< image-card … >}}` are image and PDF placeholders that only turn into pictures when the site is built. The images and PDFs themselves are in `static/`.

## The status icons

Each competency has an icon showing where it stands: ❌ not done, ⏭️ next up, ⏰ ongoing all semester, 🧑‍🧑‍🧒‍🧒 team, 🟡 pending approval, ✅ approved, ‼️ needs revision. The key is on the home page, and the definitions live in `data/statuses.toml`. The count next to "Required" and "Advanced" in the sidebar only counts ✅ pages.

## Links to the project code

The pages link to our group project repository, `grinnell-csc324-fall-2026/room-reserve`, at specific commits. That repository is private to the course organization, so those links only open for people with access to it.

---

This README was written by Claude Code on my behalf.
