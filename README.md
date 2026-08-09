# Marginalia

A markdown reader and editor that runs entirely in the browser — no build step, no server, no dependencies to install. Open the HTML file and start writing.

## Features

- **Edit, Split, and Preview modes** — switch between writing and reading, or see both side by side, the same way GitHub's own markdown editor works
- **Four reader themes** for the preview pane, each with its own typography and layout:
  - **GitHub** — clean sans-serif, familiar spacing
  - **Manuscript** — warm serif on a parchment background, wide margins
  - **Terminal** — monospace, high-contrast
  - **Newsprint** — narrow serif column with hairline rules
- **Dark and light mode**, applied to both the app interface and whichever reader theme is active
- **Open and save files** — load a `.md`/`.txt` file from disk or drag one onto the page, then download your edits
- **Live stats** — word count, character count, and line count as you type
- Renders GitHub-flavored markdown (tables, task lists, fenced code blocks) via [marked](https://marked.js.org/), sanitized with [DOMPurify](https://github.com/cure53/DOMPurify)

## Getting started

No installation required.

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)

That's it. All parsing and rendering happens client-side; nothing is uploaded anywhere.

### Optional: serve it locally

Some browsers restrict certain features (like drag-and-drop file reading) when a page is opened directly from disk via `file://`. If you run into issues, serve it over a local server instead:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000/index.html`.

## Usage

| Action | How |
|---|---|
| Switch modes | Click **Edit**, **Split**, or **Preview** in the toolbar |
| Change reader theme | Use the theme dropdown next to the mode switcher |
| Toggle dark mode | Click the sun/moon icon |
| Open a file | Click **Open**, or drag a `.md`/`.txt` file onto the page |
| Save your work | Click **Download** — saves as the filename shown in the top field |

## Project structure

```
.
├── index.html   # The entire app — markup, styles, and logic in one file
├── README.md
└── LICENSE
```

## Browser support

Works in any modern evergreen browser with support for ES6 and the File API. Not tested against Internet Explorer.

## Contributing

Issues and pull requests are welcome. Since everything lives in a single HTML file, most changes are a matter of editing `index.html` directly and testing in a browser.

## License

Released under the [MIT License](LICENSE).
