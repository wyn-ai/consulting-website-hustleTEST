# Consulting website

A single-page static landing site for an independent consulting business. There is no build step: `index.html` is the whole site.

## Edit the content

Open `index.html` and replace the bracketed placeholders:

- `[Your Name] Consulting` (nav, page title, footer)
- Service names, descriptions and durations
- The testimonial, client name and job title
- `you@yourfirm.com`, `[+00 0000 0000]`, `[City, Country]`

The accent colour is `#8F6228`; search for it in `index.html` to change it.

## Deploy on Vercel

1. Push this repo to GitHub.
2. In Vercel, choose **Add New > Project** and import the repo.
3. Leave the framework preset as **Other**, with no build command and no output directory. Deploy.

Or from the command line: `npx vercel --prod`.

## Preview locally

```
npx serve .
```
