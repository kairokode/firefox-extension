# 🦊 Firefox Extension

My first Firefox extension built with vanilla JavaScript and HTML.

## Features
- Opens a popup with a greeting and a short description.
- A button that updates a message inside the popup when clicked, instead of showing a native alert, so the text always fits the popup window.

## Project Structure
```
kairokode-extension/
├── manifest.json   # Extension metadata (Manifest V2)
├── popup.html      # Popup layout and styling
├── popup.js        # Button click behavior
└── icons/
    └── icon.svg    # Toolbar icon (scalable)
```

## Installation
1. Open Firefox and go to `about:debugging`
2. Click "This Firefox" → "Load Temporary Add-on"
3. Select the `manifest.json` file from this repository

Temporary add-ons are removed when Firefox restarts, so you'll need to load them again after closing the browser.

## Technologies Used
- HTML
- CSS (inlined)
- JavaScript

---

Built with ❤️ by [kairokode](https://github.com/kairokode)

## Version
1.0
