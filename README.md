# LocalZip — Offline File and Folder ZIP Tool

LocalZip creates ZIP archives entirely in your browser, even offline. Your files stay on your device. On macOS, Finder’s built-in Compress command can include hidden files such as `.DS_Store`. LocalZip excludes dotfiles and hidden folders by default and lets you review exactly what goes into the archive.

## Features

- **Offline processing.** All assets are bundled locally. The browser reads and compresses files without uploading them.
- **Import files or folders.** Choose one or more files with the file picker, use the folder picker to include subfolders, or drag files and folders onto the page.
- **Preview and filter files.** Search by name or path, select or deselect matching files in bulk, or toggle each file individually. The interface shows the selected file count and total size.
- **Exclude hidden files.** The default filter skips paths with dot-prefixed names, such as `.DS_Store` and anything under `.git`. Turn off the filter if you want to include them.
- **Choose ZIP settings.** Set the archive filename, keep or omit the top-level folder when importing one folder, and choose from four compression levels: store (0), fast (1), standard (6), or maximum (9).
- **See progress and results.** Follow the current file and compression progress. The archive downloads automatically when ready, and LocalZip shows the original and compressed sizes.

## Project layout

```text
local-zip-tool/
├── index.html   # Interface and application logic
├── vendor/      # Bundled CSS, JSZip, and third-party licenses
├── README.md
└── .gitignore
```

## Quick start

### Open locally

Download or clone this repository. Keep the `vendor/` folder next to `index.html`, then open `index.html` in a modern browser. This requires no build step or internet connection. Choose files or a folder, review the selection, then create the ZIP archive.

### Use a local server (optional)

From the repository directory, run one of the following:

```sh
python3 -m http.server 8080
# Or, if you use Node.js:
npx serve . -l 8080
```

Open [localhost:8080](http://localhost:8080).

### Deploy to GitHub Pages

Push the files to a GitHub repository. In **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/ (root)**, then save. GitHub shows the URL when deployment finishes.

## Browser compatibility

Use a current version of Chrome, Edge, Safari, or Firefox. The folder picker uses `webkitdirectory`. Drag-and-drop folder import uses `DataTransferItem.webkitGetAsEntry()`. Use the picker if folder drag and drop is unavailable in your browser.

ZIP generation runs in browser memory. Very large folders may exceed the tab’s memory limit, depending on the browser and device.

## Technology

- Browser File and Directory APIs for imports
- Locally bundled, precompiled Tailwind CSS
- Locally bundled JSZip 3.10.1 for archive generation

## License

The project is distributed under the [MIT License](https://opensource.org/licenses/MIT). Third-party licenses are included in `vendor/`.
