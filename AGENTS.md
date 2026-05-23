# AGENTS.md

## Cursor Cloud specific instructions

This repository is a collection of standalone HTML/JS/CSS files for learning JavaScript and DOM manipulation. There is no build system, package manager, or backend service.

### Running the development server

Serve static files with Python's built-in HTTP server:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/` in Chrome to browse and interact with the HTML demos.

### Key notes

- No `npm install`, `pip install`, or other dependency installation is needed.
- Each `.html` file is a self-contained demo that can be opened directly via the file server.
- File/directory names are in Chinese — use URL-encoded paths or navigate via the directory listing.
- Some HTML files reference external `.js` files in the same subdirectory (e.g., `实现伸缩菜单/js.js`).
- No linting, testing, or build tooling is configured in this repository.
