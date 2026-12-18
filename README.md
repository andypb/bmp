# OpenClosed Solutions website

A simple static website for OpenClosed Solutions Ltd., a software consultancy. It is plain HTML and CSS, with no build step and no JavaScript.

**Note:** This is an alternate repository for the website, which is hosted on GitHub Pages, to andypb.github.io. main repo.

## Structure

```
docs/
  index.html      Home
  services.html   Services
  contact.html    Contact
  about.html      About
  404.html        Not-found page (GitHub Pages serves it automatically)
  styles.css      Shared stylesheet
  favicon.ico
  robots.txt
  .nojekyll       Tells GitHub Pages to serve the files as they are, without Jekyll
```

Every page repeats the same header, nav and footer. If you add a page, copy an existing one and add a link to the `<nav>` of every page.

## Preview locally

```sh
python3 -m http.server --directory docs 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the `docs/` folder of the `master` branch
(Settings → Pages → Build and deployment → Deploy from a branch → `master` / `/docs`).
Each push to `master` publishes the site.
