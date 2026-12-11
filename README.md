# sagalovitch.github.io

Personal site of Jacob Sagalovitch, in the old-school "Prof. Dr." home page
style: plain HTML, Times, blue links, horizontal rules. One small CSS file,
no build step, no frameworks, no JavaScript.

## Files

```
index.html                     Home page: intro, projects, experience, education, skills
projects/                      One page per project
  _template.html               Copy this to start a new project page (not published)
  risc-cpu.html
  autonomous-uav.html
  rocketry-avionics.html
  adaptive-noise-cancellation.html
assets/
  style.css                    All styling, including colours for light and dark mode
  favicon.svg
  Jacob_Sagalovitch_Resume.pdf
  img/                         Put project photos here (create the folder)
```

## Add a project

1. **Home page entry.** In `index.html`, find the `PROJECTS` section, copy one
   `<li> ... </li>` block, paste it where it belongs (newest first), and edit
   the title, date, description and tools.
2. **Full page (optional).** Copy `projects/_template.html` to
   `projects/your-project-name.html`, fill in the `[bracketed]` parts, and
   point the title link in step 1 at it.
3. **Images (optional).** Put them in `assets/img/` and use the commented-out
   image block in the template. Always write `alt` text that describes what
   the image shows.

To mark something as ongoing, add `<span class="wip">[in progress]</span>`
after the date.

## Other common edits

- **Add a photo of yourself:** save it as `assets/photo.jpg`, then follow the
  comment above the intro in `index.html`.
- **Update the resume:** replace `assets/Jacob_Sagalovitch_Resume.pdf` with
  the new PDF, keeping the same file name.
- **Grey 1990s background:** in `assets/style.css`, change the `background`
  line to `#c0c0c0`.
- **Footer date:** update "Last modified" at the bottom of each page you edit.

## Publish

1. Delete the old template files from the `sagalovitch.github.io` repository
   (or start the repository fresh).
2. Copy these files into the repository root and push to `main`.
3. In the repository's **Settings → Pages**, make sure the source is
   "Deploy from a branch", `main`, `/ (root)`.

The site updates at https://sagalovitch.github.io/ about a minute after each
push.

## Preview locally

```
python3 -m http.server 8000
```

then open http://localhost:8000.
