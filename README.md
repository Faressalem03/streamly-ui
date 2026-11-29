# Streamly — video platform UI

A responsive video platform interface built with plain HTML and CSS, as a layout exercise.

**Live demo:** https://streamly-ui.vercel.app

---

## Screenshots

**Desktop**

![Desktop view](./screenshots/desktop.png)

**Mobile**

![Mobile view](./screenshots/mobile.png)

---

## What it covers

- **Header:** flexbox layout with a logo, a centered search form that grows with the available width, and action icons
- **Sidebar:** scrollable navigation with sections, an active state, and a subscriptions list
- **Video feed:** CSS Grid with `repeat(auto-fill, minmax(280px, 1fr))`, so the column count adapts to the screen without breakpoints
- **Cards:** 16:9 thumbnails with `aspect-ratio` and `object-fit: cover`, a duration badge, and titles clamped to two lines
- **Responsive:** the sidebar collapses under 900px and the grid becomes a single column under 600px

---

## Built with

HTML5, CSS3 (Flexbox, Grid, media queries), Material Icons

No frameworks and no JavaScript — the point of the project was the layout.

---

## Notes

The logo, channel names and video titles are invented. Thumbnails and avatars come from [picsum.photos](https://picsum.photos) and [pravatar.cc](https://pravatar.cc), so the project has no local image files.

---

## Run locally

Open `index.html` in a browser, or use the Live Server extension in VS Code.
