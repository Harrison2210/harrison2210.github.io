# Xintong Jiang · 蒋昕桐 · v4

This academic homepage runs locally with HTML, CSS, JavaScript and images in the `assets` folder. No build step or external services are required to display the page.

## Preview and edit

Extract the archive and open `index.html` in a browser, or open the project folder in VS Code and use **Open with Live Server**.

- Edit the introduction in `index.html` under `hero-intro`. Look for `profile-links` to change the links below the portrait. If the email changes, update both mail links and the visible email address.
- Search for `id="research"`, `id="projects"`, `id="news"`, or `id="hobbies"` to update a section.
- Edit typography, spacing and responsive layouts in `styles.css`. The menu and footer year use `script.js`.
- The portrait is `assets/profile.webp`. Keep the image paths and capitalization consistent with the files in the folder.

## GitHub Pages

Publishing makes the portrait, email, and site files public. Review these details and the image permissions first.

1. Use the repository `Harrison2210/harrison2210.github.io`.
2. Place `index.html`, `styles.css`, `script.js`, and the full `assets` folder at the root of the publishing branch. Keep this README with the image source information.
3. Under **Settings → Pages**, choose **Deploy from a branch** and select **main** and **/ (root)**, then save.
4. After deployment, check the page at [harrison2210.github.io](https://harrison2210.github.io/).

## Image sources

The site owner supplied the portrait. The following pages are the sources of the five reference images included for local preview. The images belong to their respective rights holders. Public reuse permissions have not been verified. Before publishing, confirm that you may use each image or replace it with an authorized one.

| File in assets | Image | Source |
| --- | --- | --- |
| frost-children.jpg | Frost Children | [Them](https://www.them.us/story/frost-children-hyperpop-speed-run-album-interview) |
| wang-wen.jpg | Wang Wen (惘闻) | [Unite Asia](https://uniteasia.org/post-rock-giants-wang-wen-release-11th-album-china/) |
| vaundy.jpg | Vaundy | [Unis Son](https://unis-son.com/2024/01/06/review-replica-vaundy-en/) |
| violet-evergarden.jpg | Violet Evergarden, episode 10 | [Apple TV](https://tv.apple.com/us/episode/a-loved-one-will-always-watch-over-you/umc.cmc.4ioec0gslua6s7e9ubxtf1coi?showId=umc.cmc.6bdplgvm5joh2yzm9w6ujooqe) |
| orb.jpg | Orb: On the Movements of the Earth | [ABEMA TIMES](https://times.abema.tv/articles/photo/10153173) |

## Release history

- v4 — Added Nanjing, Jiangsu Province and Nanjing No. 1 High School to the introduction. The browser title and footer now show the version.

For each new release, increment the version number and keep older releases intact. Name the ZIP and its top-level folder `Xintong-Homepage-vN` and the standalone preview `Xintong-Homepage-vN-Preview.html`, replacing N with the new number. Update the browser title, footer and asset query strings together. Keep `index.html` as the entry file.
