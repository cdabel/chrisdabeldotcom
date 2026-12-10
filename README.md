# chrisdabel.com

Source for [chrisdabel.com](https://chrisdabel.com), the personal site of
Chris Dabel, data engineer and architect.

## Stack

- [Astro](https://astro.build) static site, content collections for the CV.
- Hosted on GitHub Pages. `.github/workflows/deploy.yml` builds and deploys
  on every push to `main`.
- DNS in Route 53, managed by Terraform in `terraform/`.
- Fonts: Young Serif for headings and the CV's figures, IBM Plex Sans for
  text, self-hosted from the fontsource packages and preloaded.

## Pages

| Path | What |
|---|---|
| `/` | Who, what, and the Elsewhere block |
| `/cv/` | Accomplishments in compact or detailed view, and a timeline |
| `/work/` | Index of case studies |
| `/finally/`, `/jane/`, `/critpages/` | Case studies |

The CV entries are markdown files in `src/content/cv/`, one per
accomplishment, with a one-sentence `summary` for the compact view and the
body for the detailed view. The timeline in `src/data/roles.ts` attaches
entries to roles by matching `org`.

## Development

```sh
npm install
npm run dev      # local server
npm run build    # static output in dist/
```

Inline tags (`<a>`, `<em>`) stay on the same line as the word before them;
Astro drops the whitespace otherwise.

## DNS

`terraform/` owns the hosted zone and the records that point the apex and
`www` at GitHub Pages. Plan to a file, read it, then apply the file.

## Content notes

The CV and the case studies were compiled and written with Claude Code from
private records and reviewed by Chris; each of those pages says so at the
top. Built with Claude Code throughout; the commit history shows the work.
