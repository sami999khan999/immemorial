<div align="center">

# Immemorial

**An animated, scroll-driven tribute to the 1990s.**

Telephones, cassette players, arcades, boomboxes and vinyl, as an exercise in motion: text uncovered by sliding shutters, photos that drop in and float as you scroll, all over Lenis smooth scrolling.

![React](https://img.shields.io/badge/React-18-1a1b26?style=for-the-badge&logo=react&logoColor=7dcfff&labelColor=292e42) ![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-1a1b26?style=for-the-badge&logo=greensock&logoColor=9ece6a&labelColor=292e42) ![Lenis](https://img.shields.io/badge/Lenis-smooth_scroll-1a1b26?style=for-the-badge&labelColor=292e42) ![React Router](https://img.shields.io/badge/React_Router-6-1a1b26?style=for-the-badge&logo=reactrouter&logoColor=f7768e&labelColor=292e42)

[**Live demo**](https://immemorial.vercel.app/) &nbsp;·&nbsp; [**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Every section moves.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Hero</b><br><sub>A headline uncovered by two shutters, and five photos that drop in and levitate on scroll.</sub></td>
    <td width="33%" align="center" valign="top"><b>Featured</b><br><sub>A 90s telephone and a cassette player, revealed from the left and right.</sub></td>
    <td width="33%" align="center" valign="top"><b>Gallery</b><br><sub>Arcade, TV, boombox and vinyl, whose titles slide in as they reach the middle.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Navbar</b><br><sub>Links that fall into place one after another on load.</sub></td>
    <td align="center" valign="top"><b>Smooth scrolling</b><br><sub>Lenis with a custom easing, driving GSAP's ScrollTrigger.</sub></td>
    <td align="center" valign="top"><b>Routes</b><br><sub>Each section on its own page as well, and a Not Found page.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">No environment variables needed.</p>

> [!NOTE]
> The photos are hot-linked from Pexels, so they need an internet connection. The Blog page is only a heading so far.

```sh
git clone https://github.com/sami999khan999/immemorial.git
cd immemorial
npm install
npm start            # http://localhost:3000
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm start          # dev server
npm run build      # production build into build/
```

```
src/App.js         the routes
src/components/    hero, navbar, featured, about, gallery, footer
src/hooks/         the GSAP animations, and Lenis smooth scrolling
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Immemorial</h3>
<p align="center"><a href="#immemorial">Back to top</a> &nbsp;·&nbsp; <a href="https://immemorial.vercel.app/">Live demo</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>
