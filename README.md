# Tech News

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-news-frontend/)

## About

A technology news homepage presents a lead story, secondary headlines, and sections grouped by topic. The articles and thumbnails are part of the static page.

## Screenshots across devices

![Tech News · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Tech News · Tablet](./docs/screenshots/tablet.jpg) | ![Tech News · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | Semantic sections organize the editorial hierarchy and associate headlines with images. |
| [`styles/sections.css`](./styles/sections.css) | CSS Grid defines the placement and proportions of story cards. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-news-frontend/blob/864c0d372fc204e04f8ef20c2f53a2aeecf07480/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Compare the main headline, secondary stories, and topic sections against the three viewport captures above.
