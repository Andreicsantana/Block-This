# Block This

Browser extension to block addictive features on social media.

## Purpose

Block This blocks high-compulsion content — such as YouTube Shorts, Instagram Reels, and TikTok — directly in the browser. Settings can be locked with an implicit password (uninstalling the extension is the only way to remove the rules), making the block resistant to impulsive disabling.

## Tech Stack

- React 19
- Vite 8
- Chrome Extensions API (Manifest V3)
- JavaScript (ES Modules)

## Download

Go to the repository's [Releases](https://github.com/Andreicsantana/Block-This/releases) page and download the `.zip` file for the desired version.

The `.zip` file contains the `dist` folder ready for installation, with no build step required.

## Installation

1. Download the `.zip` file for the desired version from the [Releases page](https://github.com/Andreicsantana/Block-This/releases).
2. Extract the `.zip` file.
3. Open your browser's extension manager (`chrome://extensions` or equivalent).
4. Enable **Developer mode**.
5. Click **Load unpacked**.
6. Select the extracted `dist` folder.

> Select the **`dist` folder**, not the `.zip` file.

## Development

Install dependencies:

```bash
npm install
```

Run in development mode:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

The build outputs the `dist` folder, which is ready to be loaded into the browser as an extension.

## Project Structure

```
block-this/
├── public/
│   ├── manifest.json     # Extension manifest (MV3)
│   ├── background.js     # Extension service worker
│   ├── content.js        # Content script injected into pages to apply rules
│   └── icons/            # Extension icons
├── src/
│   ├── App.jsx           # Extension popup UI
│   └── main.jsx          # React entry point
├── dist/                 # Vite production build (used for installation)
└── vite.config.js
```

## Releases

User-facing versions are published via [GitHub Releases](https://github.com/Andreicsantana/Block-This/releases). Each release provides a `.zip` file containing the `dist` folder ready for manual browser installation.
