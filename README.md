# alekpoyato.github.io

Plain HTML and CSS. No build step, no JavaScript, no frameworks.

## Layout

| Path | What it is |
| --- | --- |
| `index.html`, `style.css` | Homepage. The portrait links to the room. |
| `room/index.html`, `room/room.css` | The study: an illustrated scene with three linked objects. |
| `room/pages.css` | Shared look for the Journal, Videos and Pictures pages. |
| `room/journal/` | Journal list (`index.html`) and one HTML file per entry. |
| `room/videos/index.html` | Videos page. |
| `room/pictures/index.html` | Pictures page. Images go in `room/pictures/photos/`. |
| `writing/` | Essays. |

## Adding things

Each page has a comment near the top of its content with the exact snippet to copy.

**Journal entry**

1. Copy `room/journal/entry-template.html`, rename the copy (for example `2027-01-15-first-entry.html`), and write in it.
2. In `room/journal/index.html`, copy the `<li>…</li>` line, paste it at the top of the list, and change the date, link and title.

**Picture**

1. Upload the image to `room/pictures/photos/`.
2. In `room/pictures/index.html`, copy a `<figure class="photo">` block and swap the placeholder `<div>` for
   `<img src="photos/your-file.jpg" alt="What the picture shows" loading="lazy">`. Write the caption in `<figcaption>`.

**Video**

In `room/videos/index.html`, copy a `<figure class="video">` block and swap the placeholder `<div>` for a YouTube embed
or a `<video>` tag (both snippets are in the comment on that page). Write the title in `<h2>` and the caption in `<p>`.

Each section page has a small house icon at the top left that leads back to the room (on a journal entry, back to the journal list).

## Changing the room

The room is a stack of small inline SVG drawings ("pieces") inside `room/index.html`, each under a comment naming it
(window, photographs, desk, notebook, television, and so on).

- **Where a link goes:** change the `href` on `.photos`, `.notebook` or `.tv` in `room/index.html`.
- **A book title:** change the text inside the matching `<text>` line in the "books on the floor" piece.
- **A label:** change the text inside that object's `<span class="label">`.
- **Position or size of an object:** change its `left`, `top` and `width` in `room/room.css`. There are two sets: the wide layout, and the phone layout inside the `@media` block at the bottom.
- **Colours or shapes:** edit the SVG for that piece. Colours are plain hex values in `fill="…"`.
- **The hidden post horn:** a faint horn on the left wall is a button; clicking it plays the mail-car scene (the `crashsite` piece, the `.horn` button and the short script at the end of `room/index.html`). Delete those three things to remove it.
- **Remove a decoration:** delete its `<div class="piece …">…</div>` block.
- **Make another object a link:** change its `<div class="piece NAME">` to `<a class="piece NAME hot" href="…">`, close it with `</a>`, and add `<span class="label">Name</span>` before the closing tag.
