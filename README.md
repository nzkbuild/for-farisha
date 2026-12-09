# for-farisha — a just-because surprise for Nur Farisha Idayu

Two static pages, no build step. Free hosting on GitHub Pages.

- **Live site:** https://nzkbuild.github.io/for-farisha/
- **Source:** https://github.com/nzkbuild/for-farisha
- **Getaway plan:** https://nzkbuild.github.io/for-farisha/trip.html

## 1. Put it on GitHub (2 mins)
1. Create a new public repo on GitHub, e.g. `for-farisha`
2. Upload `index.html`, `trip.html` and the photos to the root (drag & drop on github.com, or `git push`)
3. Go to **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` → Save
4. Wait ~1 min. Your link will be:
   `https://YOUR-USERNAME.github.io/for-farisha/`
   Send her that link ♡

## 2. Make it yours (no coding needed)
Open `index.html`, search for `EDIT-ME`:

- **Photos:** find `<div class="ph" ...>` blocks. Replace with:
  ```html
  <img src="farisha1.jpg" alt="Farisha">
  ```
  Then upload `farisha1.jpg`, `farisha2.jpg` etc. next to `index.html`.
- **Reasons:** edit the 6 cards under `id="reasonGrid"`
- **Timeline:** edit the 4 `.t-item` blocks under `id="story"`
- **Letter signature:** search `someone who thinks you’re wonderful` → put your name
- **Names/counts:** top of `<script>`, the `CONFIG` object
- **Getaway plan:** edit `trip.html`; the hero button and the “next stop” section on `index.html` link to it

That's it. Commit → Pages redeploys automatically.

## 3. What’s inside
- Hero with floating hearts + cursor heart trail
- Marquee, 6 tappable reason cards
- Scroll-drawn timeline story
- Polaroid gallery (drag sideways)
- Tap-to-open love-letter envelope
- Separate getaway plan page: day-by-day plan, budget, contributions
- Finale heart-masher + confetti, magnetic buttons
- Mobile responsive, `prefers-reduced-motion` respected
- GSAP via CDN, Poppins + Caveat fonts

Made softly. Host forever. Edit freely.
