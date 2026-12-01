# GitHub Photo Code Art

Turn a public GitHub profile photo into a colorful SVG made from text characters. The default example is **[@maxvipsmart](https://github.com/maxvipsmart)**, and you can enter another public GitHub username to make a new one.

## Try it

Open [`index.html`](index.html) in a modern browser, enter a GitHub username, and select **Make art**. Download the result as an SVG or copy the SVG markup.

No install, build step, or third-party libraries are needed. The page gets public profile and avatar information from GitHub and generates the artwork in your browser. The photo is not stored in this repository; it is loaded from GitHub when you use the page.

## Publish with GitHub Pages

This repository contains a ready-to-host static site. To make it available as a website, open **Settings → Pages** in the repository, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub will show the published site URL in the Pages settings.

## Privacy

The page requests public GitHub profile information and the profile avatar for the username you enter. Image processing and SVG generation happen locally in your browser. No image is uploaded by this project.

## License

MIT. See [LICENSE](LICENSE).
