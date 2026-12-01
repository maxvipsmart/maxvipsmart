# GitHub Photo Code Art

Turn a public GitHub profile photo into a colorful SVG made from text characters. The default example is **[@maxvipsmart](https://github.com/maxvipsmart)**, and you can enter another public GitHub username to make a new one.

## Try it

- Open [`index.html`](index.html) for the profile-photo-to-code-art generator.
- Open [`morse.html`](morse.html) to turn letters and numbers into a downloadable Morse code image. Type a message and choose **Make image**.

Open either file in a modern browser. No install, build step, or third-party libraries are needed. The Morse tool generates its SVG image in your browser and includes a link to the [Morse code chart](https://justmorsecodetranslator.com/wp-content/uploads/2026/05/Complete-Morse-Code-Chart-1024x576.webp) for reference.

## Publish with GitHub Pages

This repository contains ready-to-host static pages. To make them available as a website, open **Settings → Pages** in the repository, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub will show the published site URL in the Pages settings. The Morse tool will be available at `/morse.html`.

## Privacy

The photo-art page requests public GitHub profile information and the profile avatar for the username you enter. Image processing and SVG generation happen locally in your browser. The Morse tool also processes text locally. No image or message is uploaded by this project.

## License

MIT. See [LICENSE](LICENSE).
