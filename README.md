# Airport 4 Season Transit Hotel — website

Static site. Nothing to build, nothing to install.

## Files

```
index.html        the whole website (all content and styling)
support.js        runtime the page needs — do not edit
image-slot.js     image component — do not edit
images/           hotel photos used on the page
.nojekyll         tells GitHub Pages to serve files as-is
```

## Upload to GitHub Pages

1. Create a repository (public).
2. Upload everything in this folder to the repository root — keep the `images/` folder as a folder.
3. Repository → Settings → Pages → Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)`, Save.
4. The site appears at `https://<your-username>.github.io/<repository-name>/` in a minute or two.

## Changing content

Open `index.html` in a text editor. All the text is plain HTML — search for the sentence you want to change and edit it.

To replace a photo, put your new file in `images/` with the same filename, or change the filename inside `index.html`.

## Notes

- The page loads three things from the internet: the fonts, the icon set, and the destination photos in the "Explore Sri Lanka" section (from Wikimedia Commons). Keep the "Photo via Wikimedia Commons" credit link — those photos are Creative Commons licensed.
- To host the destination photos yourself instead, download each one, put it in `images/`, and replace the `commons.wikimedia.org` URL in `index.html` with `./images/your-file.jpg`.
- Booking buttons point to the Booking.com listing. Search for `booking.com` in `index.html` to change the link.
