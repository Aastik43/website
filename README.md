# Aastik Lamichhane | Engineering portfolio

Extract the ZIP and open `index.html` to preview the site. All three pages use plain HTML, one shared stylesheet, and local photos and fonts. No installation or build is needed.

## Publish on GitHub Pages

1. Place all three HTML files, `styles.css`, `assets/`, and `.nojekyll` at the root of the website repository on the `main` branch. Keep the HTML files together so their relative links work.
2. Under **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/(root)**. Select **Save**.
3. Use the URL shown in Pages. Relative paths work for both an account site and a project site.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Edit the site

- In `index.html`, search for `PROJECT:` to edit the previews and links. The project pages are `smart-battery-monitoring-station.html` and `mini-engineering-projects.html`. Edit the explanations and measurement tables in those files.
- The portrait is `assets/aastik-lamichhane.png`. The `.portrait img` rule in `styles.css` hides the screenshot border. When changing a project photo, update `src`, `alt`, `width`, and `height` on both the homepage and its project page.
- The first photo is the [original ESP32 photo](https://github.com/Aastik43/smart-battery-monitoring-station/blob/main/Images%26Videos/OLED_ESP32.jpeg) with location and camera metadata removed. The second is the opening frame of the [tester demonstration](https://github.com/Aastik43/mini-engineering-projects/blob/main/resistance-continuity-tester/demo.mp4). Search for `[MINI_PROJECT_PHOTO]` to replace it.
- For `[PUBLIC_RESUME_PDF]`, remove the phone number, home address, and private metadata from a separate copy and check it before enabling the commented link in `index.html`. Keep the original outside the repository.
- Add verified details at `[UF_GPA]`, `[COURSEWORK]`, and `[HONORS_AND_AWARDS]` when available. Change dates in both the introduction and Education.
- In `styles.css`, the `:root` block sets the palette and page width. Geist and Geist Mono are bundled with their licenses in `assets/fonts/`.
