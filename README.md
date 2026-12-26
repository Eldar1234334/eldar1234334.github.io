# eldar1234334.github.io

This repository holds three things:

| Path | What it is |
|---|---|
| `eldar-dadon/` | Eldar Dadon's academic website, at https://eldar1234334.github.io/eldar-dadon/ |
| `index.html` | Sends visitors of the main address to the courses site |
| `.well-known/assetlinks.json` | Lets the SpellQuest: AlphaBet Android app open full screen |

**Never add a custom domain to this repo**: it would move every project page (the game included) to that domain and players would lose their saved heroes.

## Add a paper

All papers are in one file, `eldar-dadon/research.html`.

1. Open the file on GitHub and click the pencil icon.
2. Copy one whole block, from `<article>` to `</article>`.
3. Paste it under the right heading (Publications or Working papers), newest first.
4. Change the title, coauthors, status, abstract and links. Delete any line you do not need.
5. Commit. The site updates by itself within a few minutes.

A full block looks like this:

```html
<article>
  <h3>Title of the paper</h3>
  <p class="authors">with First Coauthor and Second Coauthor</p>
  <p class="status"><cite>Journal Name</cite>, volume, year</p>
  <details>
    <summary>Abstract</summary>
    <p>Text of the abstract.</p>
  </details>
  <p class="links">
    <a href="https://doi.org/...">Journal page</a>
    <a href="files/paper.pdf">PDF</a>
  </p>
</article>
```

When a paper is accepted, move its block to Publications and change the status line. Put PDFs in `eldar-dadon/files/`, after checking that the journal allows posting them.

## Google and Google Scholar

- `eldar-dadon/sitemap.xml` lists the pages for Google Search Console. Add a line if you add a page.
- `google4f9bc2f8637d114f.html` proves to Search Console that you own the site. Do not delete it.
- Google Scholar finds a paper through a direct link to its PDF on `research.html`. The PDF must be under 5 MB, with the title in large type and the author names below it on the first page.

## Other changes

- Text on the other pages is in `index.html`, `teaching.html` and `cv.html` inside `eldar-dadon/`.
- Yellow notes (`class="gap"`) mark information that is still missing. Delete each one once it is filled in.
