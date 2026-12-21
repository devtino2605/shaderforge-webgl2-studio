# ShaderForge WebGL2 Studio

Zero-dependency browser live editor for **WebGL2 GLSL ES 3.00** (`#version 300 es`) fragment shaders, procedural game textures, and real-time VFX prototyping.

- **Live Studio (GitHub Pages):** https://devtino2605.github.io/shaderforge-webgl2-studio/

## Features

- **Zero-Build Single-File Runtime:** Runs entirely client-side on native WebGL2 without npm, bundlers, or external CDNs.
- **Interactive Uniform Controls:** Built-in `u_time`, `u_resolution`, `u_mouse`, plus real-time sliders for speed, scale, intensity, and palette parameters.
- **Inline Compiler Diagnostics:** Parses WebGL2 shader info logs and surfaces exact GLSL line errors without dropping the active render loop.
- **Instant Export:** Download raw `.glsl` fragment source or a self-contained `.html` WebGL2 canvas snippet for embedding in websites and game prototypes.

## Local Usage

Open `index.html` directly in any modern Chromium, Firefox, or Safari browser, or serve locally:

```bash
python -m http.server 8080
```

## Optional Pro Shader & SFX Packs

Extended Three.js ES module wrappers, Godot 4 `.gdshader` ports, and companion procedural WebAudio WAV packs are hosted at https://indieforge-store.hoaicoder0503.workers.dev.

## License

MIT
