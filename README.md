# Sundown Studio Website Clone (HTML, CSS & JavaScript)

A front-end **Sundown Studio website clone** built with plain HTML, CSS and JavaScript. It is a practice project from Sheryians Coding School's long-form website tutorial, with a video hero, moving-text marquee, hover image gallery, interactive services section and Swiper slider.

**Live demo:** https://business-practice.fluxwright.co

[![Sundown Studio website clone hero: Spaces that inspire](https://business-practice.fluxwright.co/public/og-image.jpg)](https://business-practice.fluxwright.co)

This is a front-end practice clone of the Sundown Studio agency website. Abdullah Malik built it while following [Sheryians Coding School](https://www.youtube.com/@sheryians)'s 4-hour HTML, CSS and JavaScript tutorial by Sarthak Sharma, and deployed it with [Fluxwright](https://www.fluxwright.co). It is a learning project and is **not affiliated with Sundown Studio**. The Sundown name, logo, client logos and copy belong to them.

## Features

- Hero with an autoplaying background video and a large "Spaces that inspire" headline
- Infinite marquee of moving text (Environments · Experiences · Content), done with CSS keyframes
- About block with image and copy
- Featured-projects list that shows a floating image following hover (vanilla JS)
- Clickable Design / Project / Execution list that swaps its paragraph and image (vanilla JS)
- "Who we work with" client slider (Swiper 11)
- Reveal footer with large type
- Three responsive layouts: phone (≤480px), tablet (481–768px) and desktop (≥769px)
- About + FAQ section on the live demo

## How it works

`index.html` holds the markup and `style.css` the layout, with one block of rules per breakpoint. `script.js` has two small functions: `ProjectSectionImages()` shows the hovered project's image in a fixed element, and `DPE()` swaps the text and image when a Design / Project / Execution heading is clicked. It also starts the Swiper slider. Locomotive Scroll is loaded from the CDN, but its smooth-scroll setup is commented out.

## Tech stack

- HTML5, CSS3 (Flexbox, keyframe animations, media queries)
- Vanilla JavaScript
- Swiper 11, Remix Icon (CDN); Locomotive Scroll 4 (loaded, disabled)
- Hosting: Cloudflare Workers static assets (`wrangler.jsonc`)

## Getting started

```bash
git clone https://github.com/MalikAbdullahhh/Business-Practice-Website.git
cd Business-Practice-Website
# open index.html in a browser, or serve the folder:
npx serve .
```

Deploy to Cloudflare Workers with `npx wrangler deploy` (config on the `cloudflare-revamp` branch).

## FAQ

**What is this Sundown Studio website clone?**
A front-end practice clone of the Sundown Studio agency website, rebuilt with plain HTML, CSS and JavaScript by Abdullah Malik while following Sheryians Coding School's tutorial (presented by Sarthak Sharma). It is not affiliated with Sundown Studio.

**What does the clone include?**
A video hero, a moving-text marquee, an about block, a featured-projects list with a hover image, a clickable Design / Project / Execution section, a Swiper client slider and a reveal footer.

**Which technologies are used?**
HTML5, CSS3, vanilla JavaScript, Swiper 11 and Remix Icon, with three responsive breakpoints.

**Is this the Sheryians Coding School 4-hour website project?**
Yes. The layout and interactions follow Sheryians Coding School's long-form website tutorial by Sarthak Sharma, which recreates the Sundown Studio site.

**Can I use this code for my own practice?**
Yes, for learning. Replace the Sundown Studio name, logo, client logos and copy with your own content before publishing anything.

**How do I run the project locally?**
Open `index.html` in a browser or serve the folder. There is no build step.

## Credits

- Tutorial: **Sheryians Coding School**, 4-hour HTML/CSS/JS website video presented by **Sarthak Sharma** (https://www.youtube.com/@sheryians)
- Original design, brand and content: **Sundown Studio**

---

Built by [Abdullah Malik](https://abdullahmalik.work) · [Fluxwright](https://www.fluxwright.co)
