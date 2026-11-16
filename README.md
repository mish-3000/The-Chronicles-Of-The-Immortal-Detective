# The Chronicles of the Immortal Detective

A Sherlock Holmes reading experience designed as a detective's evidence board. Ten classic cases are pinned to the board and linked by red thread. Open one and it becomes a book you can flip through page by page.

**Live demo:** https://the-chronicles-of-the-immortal-detective.vercel.app

Built with plain HTML, CSS and JavaScript. No framework and no build step.

## Features

- **Evidence board:** ten case cards pinned to a board, linked by SVG threads that draw themselves in after the intro.
- **Page-flip reader:** each story opens as a book with hard covers and soft pages, using [StPageFlip](https://github.com/Nodlik/StPageFlip).
- **Pull-cord lamp:** pull the cord to switch between light and dark.
- **Animated intro:** a title sequence that fades into the board.
- **Lazy loading:** a story's text is fetched only when you first open its case.

## How pagination works

The stories are plain text files, so the text has to be split into pages that fit the book exactly at whatever size the browser is.

For each page, `addPages()` binary-searches for the largest number of words that fits. It puts a candidate slice into a hidden page element, measures its rendered height against the space available, and narrows the range until it finds the most words that fit. Then it starts the next page from there. Because the page is measured in the browser, the fit is correct for the actual font, page size and padding.

## Run locally

The asset paths start at the site root (`/assets/...`), and stories are loaded with `fetch()`, so open the site through a local server rather than by double-clicking `index.html`:

```bash
git clone https://github.com/mish-3000/The-Chronicles-Of-The-Immortal-Detective.git
cd The-Chronicles-Of-The-Immortal-Detective
python -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

```
├── index.html        # board, intro, lamp and SVG layers
├── style.css         # board layout, animations, book styling
├── script.js         # threads, intro, lamp, book building and pagination
└── assets/
    ├── covers/       # case card images and book covers
    ├── stories/      # story text, one file per case
    └── misc/         # pins, ribbon, pull cord, display font
```

## The cases

A Scandal in Bohemia · A Study in Scarlet · The Sign of the Four · The Red-Headed League · The Speckled Band · The Hound of the Baskervilles · The Final Problem · The Empty House · The Six Napoleons · The Valley of Fear

## Credits

- Stories by Arthur Conan Doyle (public domain).
- Page flipping: [StPageFlip](https://github.com/Nodlik/StPageFlip) (`page-flip`), loaded from jsDelivr.
- Fonts: Cinzel and IM Fell English from Google Fonts, plus Victorian Parlor Vintage Alternate.