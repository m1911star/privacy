# Privacy Policy — Image downloader - caimage

Last updated: December 8, 2026

Image downloader - caimage ("Caimage") is a local-first browser extension designed to help you extract, filter, download, and batch edit images from webpages you visit.

## Data Collection

Caimage does **not** collect, store, sell, or transmit any personal information, browsing history, user activity, or webpage content to any external server or third party.

## Local Processing

All extension features operate entirely within your browser:
- **Page scanning & Scroll Watch:** Runs only when you actively use the extension on a tab.
- **Downloads & ZIP export:** Images and ZIP archives are processed locally and saved directly to your device.
- **Caimage Studio (Batch Canvas Editor):** Image editing, resizing, watermarking, and stitching run 100% locally using HTML5 Canvas.
- **Local storage (`chrome.storage.local`):** Used solely to pass selected image URLs from the Side Panel to the extension's local editor page.

## Permissions

- **`sidePanel`**: Displays the Caimage workspace alongside the active webpage.
- **`scripting`**: Injects the image extraction script into the active HTTP/HTTPS tab when requested.
- **`downloads`**: Saves selected images, ZIP archives, and exported images to your device.
- **`storage`**: Passes selected image URLs locally between the Side Panel and the built-in Canvas editor.
- **Host permissions (`http://*/*`, `https://*/*`)**: Allows extracting and fetching webpage images across sites for previewing, HD URL resolution, local ZIP packaging, and Canvas editing.

## Contact

If you have any questions about this Privacy Policy, please open an issue at https://github.com/m1911star/privacy
