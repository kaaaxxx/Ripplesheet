#  P5 – Immersive Shader Image Gallery

A little creative playground where Three.js meets custom GLSL shaders. Hover over the links on the right and watch the images melt, distort, and transition into each other like liquid. Built with Vite, Tailwind CSS v4, and a whole lot of fbm noise.

## What's going on here?

It's a split-screen thing — images on the left, navigation links on the right. But those aren't regular `<img>` tags you're seeing. Every image is drawn on a 3D plane through a custom WebGL shader. The real magic happens when you hover a link: the shader kicks off a noise-driven morphing effect that blends from one image to the next. No cuts, no fades — just organic, wobbly transitions.

## Tech

- **Three.js** – renders images on shader materials in a 3D scene
- **GLSL (fragment/vertex shaders)** – custom `fbm` noise for that gooey distortion effect
- **GSAP** – smooths out the uniform animation timeline
- **Tailwind CSS v4** – layout and styling
- **Vite** – fast dev server and build tool

## Getting started

```bash
npm install
npm run dev
```

Open whatever URL Vite spits out (usually `http://localhost:5173`) and start hovering over the links.

## Build

```bash
npm run build
npm run preview
```

## Project structure

```
src/
├── main.js          # Three.js scene setup, image handling, hover logic
├── style.css        # Tailwind import
├── shaders/
│   ├── vertex.glsl   # passthrough vertex shader
│   └── fragment.glsl # the juicy stuff — fbm noise, image blending, distortion
└── images/          # 4 source images
```

## Notes

- The images are referenced from `public/images/` but live in `src/images/`. You might want to tweak the paths if you're adding your own.
- The shader uses 4 textures (`uImage1`–`uImage4`) mapped to the 4 links. If you want more, you'll need to extend `sampleColor()` in the fragment shader and update the uniforms in `main.js`.
- Built as a personal experiment — feel free to remix it or break it.
