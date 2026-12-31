# oasis-mbzuai.github.io

Website for **OASIS @ MBZUAI**: Oracles, Assurance, and Safety for Intelligent Systems.

Plain Jekyll with no custom plugins, so GitHub Pages builds it as-is.

## Local preview

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

## What to edit

| File | Holds |
|---|---|
| `_config.yml` | Lab name, tagline, contact details |
| `_data/nav.yml` | Top navigation |
| `_data/research.yml` | Research themes and their representative papers |
| `_data/people.yml` | Faculty, PhD students, MSc students, alumni |
| `_data/publications.yml` | Selected publications, hand-maintained |
| `assets/css/main.css` | All styling; light and dark palettes at the top |

## The AnyProof page

`anyproof/` holds finished pages, copied in from the AnyProof project. Do not edit them here.

## Deploying

Create the `oasis-mbzuai` GitHub organisation (or user), push this repository as
`oasis-mbzuai.github.io`, and enable Pages with source *Deploy from a branch →
main → /*. The site is then live at <https://oasis-mbzuai.github.io>.

## Social card

`assets/img/og-card-v3.png` is the Open Graph image, referenced from
`_layouts/default.html`. Slack and other unfurlers cache images by URL and
ignore query strings, so **give the file a new name whenever you change it**
(`-v4`, `-v5`, …) or shares will keep showing the old card indefinitely.
