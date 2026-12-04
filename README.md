# Portfolio

A lightweight static portfolio: plain HTML, CSS and a little JavaScript. No build step, no dependencies.

## Run locally

```bash
python3 -m http.server 3000
```

Then open http://localhost:3000.

## Deploy

- **Vercel:** import the repo, framework preset "Other", leave build settings empty.
- **Netlify:** drag the folder into Netlify Drop, or connect the repo with no build command and `.` as the publish directory.

## Edit

- Content: `index.html` (each product is one `<article class="card product">`)
- Colours: variables at the top of `assets/style.css`
- To add a live link to a product, add another `<a class="icon-link">` inside its `.links` div.
