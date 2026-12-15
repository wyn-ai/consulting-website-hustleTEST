# Consulting website

A single-page static landing site for an independent consulting business. There is no build step: `index.html` is the whole site.

## Edit the content

Open `index.html` and replace the bracketed placeholders:

- `[Your Name] Consulting` (nav, page title, footer)
- Service names, descriptions and durations
- The testimonial, client name and job title
- `you@yourfirm.com`, `[+00 0000 0000]`, `[City, Country]`

## Light and dark theme

The nav has a toggle button. The first visit follows the visitor's system setting, and their choice is remembered on that device. All colours for both themes are CSS variables at the top of the `<style>` block in `index.html` (`:root` for light, `[data-theme="dark"]` for dark), including the accent colour `--accent`.

## Deploy on Vercel

1. Push this repo to GitHub.
2. In Vercel, choose **Add New > Project** and import the repo.
3. Leave the framework preset as **Other**, with no build command and no output directory. Deploy.

Or from the command line: `npx vercel --prod`.

## Preview locally

```
npx serve .
```
