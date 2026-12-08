# Window Shopping

An interactive portfolio built as a street of six shopfronts — a place you move through, rather than a page you scroll.

**[View it live →](https://juniornemadandila8-design.github.io/window-shopping/)**

---

## The idea

A portfolio is usually a list. I wanted a street.

Six shopfronts line the road, each holding a different part of my work. You walk along it, look through the windows, and go into whichever one interests you. The layout does the introducing, so nothing has to be explained in a paragraph above the fold.

The first version was closer to a game than a site. After early feedback I cut it back to a street you move along — shopfronts in code, hand-drawn art only where it had to be drawn. That single decision is the reason the project shipped.

## The street

| Shopfront | What's behind the window |
|---|---|
| **Showroom** | Cars and objects, drawn and rendered in tonal pairs |
| **Boutique** | Fashion and sneaker illustration work |
| **Agency** | My property work |
| **Gallery** | Drawing — including a short animated comic and an infographic |
| **Workshop** | The tools and process behind the build |
| **Desk** | Getting in touch |

## Built with

No frameworks, no build step, no dependencies. One `index.html` containing roughly 97 KB of hand-written CSS and 91 KB of vanilla JavaScript.

- CSS custom properties for the whole colour and easing system
- Scroll-driven movement along the street, with custom cursor states
- Audio cues built in JS and triggered per shopfront — footsteps, doors, engines, ambience
- Self-hosted fonts and a procedural SVG grain overlay, so the page pulls nothing from a CDN

Everything you see and hear ships in the repo.

## Running it locally

Audio and fonts need to be served over HTTP, so opening the file directly won't behave correctly.

```bash
git clone https://github.com/juniornemadandila8-design/window-shopping.git
cd window-shopping
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

Best with sound on, on a desktop browser.

## What I'd change next

- **Compress the images and audio.** The site is around 80 MB, which is fine on a laptop and slow on a phone — and a phone is how most people would open it.
- **Finish the remaining character stats** in the gallery infographic.
- **Keep adding small signs of life.** Those turned out to be what made people stay and look around, far more than any new feature did.

## What building it taught me

The feedback that mattered was about usability, not looks. I'd never noticed people fighting the scrolling, because I already knew how it worked. Rebuilding the navigation made the site feel finished in a way no new feature did.

The sharpest lesson was the walking character. I'd used a photo of the back of my own head, and on screen it read as a figure with no face. I was too close to my own work to see what everyone else saw immediately. I've tested things like a stranger ever since.

## Credits

Typefaces — Anton, Karla, Playfair Display and Mansalva — are from Google Fonts, used under the SIL Open Font License.

All artwork, illustration, animation and code are my own.

---

Built for VIO 202 (Visual Design) at the University of Pretoria, 2026.

© Junior Nemadandila. The code and artwork here are shared so you can look at them, not reuse them.
