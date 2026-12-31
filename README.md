# Chocolate Pastry · New Year 2027

A romantic, full-screen, slide-by-slide New Year greeting website for Sucheta.

## Preview locally
Open `index.html` in a modern browser. For best results, use Firefox or Chrome.

## Add your photographs
Copy exactly three images into `assets/photos/` and name them:
- memory-01.jpg (large collage image)
- memory-02.jpg (top-right image)
- memory-03.jpg (bottom-right image)

The gallery is an asymmetrical three-photo collage, not a row of equal cards. If you use `.png` or `.webp`, update the matching `src` in `index.html`.

## Add background music
1. Put your MP3 in `assets/music/` (for example `our-song.mp3`).
2. The audio element near the bottom of `index.html` already points to `assets/music/our-song.mp3`.
3. Music begins after the visitor clicks the opening button. Browsers generally block autoplay with sound until a user interacts.

## Personalise the letter
Open `index.html` and edit the letter inside the section marked `data-title="A letter"`.

## Publish with GitHub Pages
1. Create a new GitHub repository (Public is simplest for free GitHub Pages).
2. Upload the contents of this folder (make sure `index.html` is at the repository root).
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL to appear. Share that URL with Sucheta.

## Notes
- The site is responsive and designed so each slide fits the viewport without page scrolling.
- The envelope now opens into a large animated letter sheet sized to show the complete letter and button at once, without scrolling.
- The gallery uses exactly three images in an asymmetrical collage (one large image and two stacked images), with hover motion and a cinematic lightbox.
- Navigation buttons are at the bottom; use Back / Next or keyboard arrow keys.
- Google Fonts are loaded online. The site still works without them, using fallback fonts.
- Replace the placeholder photos and music before sharing.
