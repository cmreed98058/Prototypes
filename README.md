# Website prototypes

Client website prototypes, published with GitHub Pages.

Live site: https://cmreed98058.github.io/Prototypes/

## How this repository is organized

```
index.html          List of all client projects
hub.css             Styles for the list pages
<client-project>/
  index.html        List of versions for that project
  v1/               One folder per version, never overwritten
  v2/
```

## Adding a new version

1. Add a new folder (for example `renton-5k/v2/`) with that version's files.
2. Add a link to it at the top of the list in the project's `index.html`.

## Adding a new client project

1. Add a new folder at the top level, with a `v1/` folder inside.
2. Copy `renton-5k/index.html` into it and change the text and links.
3. Add the project to the list in the top-level `index.html`.

Every page includes `<meta name="robots" content="noindex, nofollow">` so search engines skip it. The site is still public to anyone with the link.
