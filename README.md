# gsklei.github.io

My portfolio site. It's plain HTML and CSS, so there's nothing to install or build.

- `index.html`: all the text and links
- `styles.css`: colors, fonts, and layout
- `assets/`: images and the site icon

To see it on your computer, open `index.html` in a browser.

## Add a project

1. Put a compressed image in `assets/` (WebP, ideally under 150 KB).
2. In `index.html`, copy this into the `bento` section, just above Experience:

   ```html
   <article class="tile">
     <img src="assets/my-project.webp" width="800" height="450" loading="lazy" style="max-width: 100%; height: auto" alt="Describe the picture">
     <h3>Project name</h3>
     <p>What it does, in one sentence.</p>
     <p class="role"><strong>My role:</strong> What I built.</p>
     <p class="tech">Language, tools, team size, date</p>
     <a href="https://github.com/gsklei/my-project">View code</a>
   </article>
   ```

3. If the code is private, replace the link with `<p class="private">Code available on request</p>`.
4. On wide screens, tile positions come from `grid-template-areas` in `styles.css`. New tiles go at the bottom unless you add them there.

## Add Grocery Rush gameplay

- **GIF:** save it as `assets/grocery-rush.gif`. In the Grocery Rush tile, change the image's `src` to that file and delete its `srcset` and `sizes` lines. Update the `alt` text too.
- **Play button:** find the "Play in browser" comment in the same tile, add the real link, and remove the comment marks.

## Add the resume

Save a copy **without a phone number** as `assets/resume.pdf`. Then remove the comment marks around the Resume button near the top of `index.html`.

## Use a custom domain later

Buy the domain, then add it on GitHub under Settings > Pages > Custom domain and follow the DNS steps there. Afterward, replace `gsklei.github.io` in the `<head>` of `index.html`.
