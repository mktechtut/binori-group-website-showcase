# Binori Group: Real Estate Website Designs

Two complete design directions for the website of Binori Group, a property developer in Ahmedabad. This repo is a showcase. The sites' source is private client work.

- [Design 2: "What makes a building a home?"](#design-2-what-makes-a-building-a-home): a warm, editorial site with GSAP-driven interactions
- [Design 1: "An Entrance To Better Life"](#design-1-an-entrance-to-better-life): a dark, cinematic single page

---

## Design 2: "What makes a building a home?"

**Tech:** HTML · CSS · vanilla JavaScript · GSAP + ScrollTrigger · Lenis

![Design 2 hero](screenshots/design-2/hero.jpg)

### The idea

The whole site answers a question Binori asks on its own Aarna page: *what makes a building a home?* The hero film descends a sandstone tower at dusk while its windows warm up. Further down, visitors press and hold to light the windows themselves, one for each of the 3,000 homes handed over. The page closes with the logo assembling: an orange sun rising behind a skyline of lines.

![Design 2 entrance](screenshots/design-2/entrance.jpg)

### Highlights

- **Scroll-driven hero film** in four timed caption bands, with a skyline of 30 lines that light up in order as the progress bar
- **Logo as a system**: the skyline of 30 vertical lines from Binori's logo was rebuilt as a vector. It drives the loader, the hero progress bar, the journey timeline and the closing scene, and appears nowhere else
- **Legacy in numbers**: a staircase of figures (30+ years, 45 projects, 3,000 homes, 4,497 clients) that count up as they come into view
- **Pinned horizontal project showcase** for Aristella, Aarna and B Square, each opening a full project view with a clip-path transition
- **"Hold to bring it home"**: an interactive press-and-hold moment
- **Journey timeline**: a pinned skyline that grows from one line to forty-five projects
- **Works without the extras**: with no video, no JavaScript libraries or reduced motion turned on, the page is still a complete vertical site, with a static hero on phones
- **Content honesty**: no invented testimonials, dates or projects. Missing content was listed for the client rather than made up

![Legacy numbers](screenshots/design-2/numbers.jpg)

![Aarna project panel](screenshots/design-2/project-aarna.jpg)

![Journey timeline](screenshots/design-2/journey.jpg)

### Type and colour

Archivo, a variable grotesk set wide for architectural headings, with Newsreader for editorial sentences. The palette is ivory, sandstone and charcoal with Binori's brand orange as the single accent, and every text and background pair was checked against WCAG contrast.

---

## Design 1: "An Entrance To Better Life"

**Tech:** HTML · CSS · vanilla JavaScript (no framework)

![Design 1 hero](screenshots/hero.jpg)

### The idea

Binori's newest tower is called "An Entrance To Better Life", so the page is built as a descent. The hero is a film of the tower that plays as you scroll, from the crown in a golden sky down to its lit front door. The rest of the page answers what a buyer asks before visiting: who built this, what have they built, can I trust them, and how do I see it? There is one call to action throughout: **Book a site visit**.

![Design 1 entrance](screenshots/entrance.jpg)

### Highlights

- **Scroll-driven hero film**: video playback follows scroll position with `requestAnimationFrame`. Captions appear in timed bands, and an elevation readout counts down as you descend
- **Project showcases**: large cards for each development with a launch badge
- **Fast to load**: WebP images, a poster frame before the video loads, and a static portrait image on small screens
- **Accessible palette**: the client's brand colours, adapted for a dark theme, with every text colour checked against WCAG contrast
- **Typography**: Marcellus for headings, with a carved-stone feel, plus Instrument Sans and IBM Plex Mono

![Design 1 projects](screenshots/projects.jpg)

---

## Process

Each design started from a written design package: brand premise, palette, type, a map of the hero's scroll bands and the copy. Both then went through rounds of review.

---

*Built by [Mihir Kanani](https://github.com/mktechtut). Available for freelance work.*
