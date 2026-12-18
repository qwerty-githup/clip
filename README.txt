# ClipForge — hosted starter

This is a static web app. It uses FFmpeg WebAssembly from public CDNs, so the site must be served from an HTTPS origin (or localhost), not opened as a `file://` HTML file.

## Easiest hosting route: Netlify Drop

1. Open https://app.netlify.com/drop in a browser and sign in / create an account if asked.
2. Drag the `clipforge_hosted` folder (the folder containing `index.html`) onto the page.
3. Netlify will publish it and provide an HTTPS URL.
4. Open that URL in Chrome or Safari. Keep the tab open while processing.

## Alternative: GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` to the repository root.
3. In repository Settings → Pages, enable deployment from the main branch and root folder.
4. Open the HTTPS Pages URL.

## Current MVP limitations

- Upload and consecutive one-minute 9:16 MP4 cutting are implemented in the browser.
- The YouTube URL checker validates the URL shape only; it does not download YouTube streams.
- AI highlight selection is not implemented yet.
- Automatic speech transcription and burned-in subtitles are not implemented yet.
- Large source videos may exceed browser memory or device processing limits.
- Use only videos you own or are authorized to process, and follow the platform's terms.
