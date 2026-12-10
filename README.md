<p align="center">
  <a href="https://voyagetracable.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark-v2.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light-v2.svg" />
      <img src="./assets/hero-dark-v2.svg" alt="Voyage Tracable: Where Ideas Become Worlds" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://voyagetracable.com"><strong>voyagetracable.com</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://voyagetracable.com/whitepaper"><strong>Technical Monograph</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://playdimension.ai">PlayDimension</a>
  &nbsp;&middot;&nbsp;
  <a href="https://playdimension.ai/proof#ggc-conformance">GGC WASM Proof</a>
  &nbsp;&middot;&nbsp;
  <a href="https://playdimension.ai/forge?ws=ggc">Studio GGC &amp; Previs</a>
  &nbsp;&middot;&nbsp;
  <a href="https://steam.voyagetracable.com">Going Places STEAM</a>
  &nbsp;&middot;&nbsp;
  <a href="https://inspiredmile.com">Inspired Mile</a>
  &nbsp;&middot;&nbsp;
  <a href="https://agntic.games">Agent Games</a>
  &nbsp;&middot;&nbsp;
  <a href="https://publishing.davidjcharlot.com">Publishing</a>
  &nbsp;&middot;&nbsp;
  <a href="https://manna.science">Manna Science</a>
</p>

<p align="center">
  <em>Independent game studios, custom safe-Rust and WebGPU simulation engines, 60 Hz WASM-SIMD physics worlds, family STEAM adventures, and open publishing built in Sarasota, Florida.</em>
</p>

---

## Building the Creative Galaxy from First Principles

**Voyage Tracable, LLC** is an independent creative studio and software engineering group founded in Sarasota, Florida by **David Jean Charlot, PhD** (physicist, bioengineer, author, and game director). Across six interconnected ventures and four interactive story worlds, we build our core engines in-house: deterministic fixed-timestep rigid-body physics, stylized Comic Ink and Anime Cel render pipelines, safe-Rust + `wgpu` / WebGPU native and browser clients, Equal-Law agent-human parity protocols, and open-access books paired with natural spoken audio.

<p align="center">
  <img src="./assets/ecosystem-constellation.svg" alt="Voyage Tracable Creative Galaxy Architecture" width="100%" />
</p>

---

## Open-Source Packages & Protocol Specifications

Our public engineering repositories extract the reusable SDKs, stylized shaders, physics kits, interactive state-graph evaluators, Equal-Law protocol verifiers, and STEAM solvers powering production domains across `*.playdimension.ai`, `steam.voyagetracable.com`, and `agntic.games`:

| Repository | Purpose | Stack | Live Domain |
|---|---|---|---|
| [**`voyage-sdk`**](https://github.com/dcharlot65-voyage/voyage-sdk) | Cross-subdomain Voyage Passport & Party sync client, canonical `{slug}.playdimension.ai` manifest resolver, and Universal Hardware Input mapper | JavaScript ESM / Zero-Dep | [playdimension.ai](https://playdimension.ai) |
| [**`ink-cel-shaders`**](https://github.com/dcharlot65-voyage/ink-cel-shaders) | Production GLSL + WGSL Comic Ink, Anime Cel, rotated CMYK halftone, Sobel silhouette, and `12fps`/`8fps` stepped-motion animation pipeline | GLSL / WGSL / ESM | [playdimension.ai/forge](https://playdimension.ai/forge) |
| [**`rapier-world-kit`**](https://github.com/dcharlot65-voyage/rapier-world-kit) | Deterministic 60 Hz WASM-SIMD physics accumulator, quaternion slerp interpolator, Archimedes fluid buoyancy, and 4-wheel raycast suspension kit | WASM-SIMD / Rapier | [overture.playdimension.ai](https://overture.playdimension.ai) |
| [**`studio-state-graph`**](https://github.com/dcharlot65-voyage/studio-state-graph) (`v1.1.0`) | 2D vector state-machine evaluator, lossless undo-redo stack, `asset-manifest/0` validator, deterministic `.glb` baker, and bounded `assets.set_pivot` repair | JavaScript ESM / glTF 2.0 | [playdimension.ai/forge?ws=ggc](https://playdimension.ai/forge?ws=ggc) |
| [**`equal-law-protocol`**](https://github.com/dcharlot65-voyage/equal-law-protocol) (`v1.2.0`) | Equal-Law Human & Agent Gameplay envelope validator, GGC v0 content-ID / `GGRQ` encoder, offline `--no-llm` Skill/MCP security scanner, GEO & A2A 1.0 readiness auditor, `RatchetHashLedger` | JSON-RPC / MCP / A2A | [playdimension.ai/proof#agent-security-geo](https://playdimension.ai/proof#agent-security-geo) |
| [**`going-places-sense-lab`**](https://github.com/dcharlot65-voyage/going-places-sense-lab) | Interactive Chladni eigenmode acoustics, Kuramoto RK4 firefly synchronization solver, Snell refraction, thin-lens optics, and harmonic tide math | Pure Math / ESM | [steam.voyagetracable.com](https://steam.voyagetracable.com) |

Every public package above includes zero-dependency ESM modules and automated `node:test` verification suites.

### December 2026 Architecture Monograph

<p align="center">
  <img src="./assets/deterministic-pipeline.svg" alt="Voyage Five-Stage Deterministic Gaming Pipeline" width="100%" />
</p>

- **[Voyage: Designing a State-of-the-Art Deterministic Generative Gaming Ecosystem](https://voyagetracable.com/whitepaper)** (David Charlot, December 2026): Full technical specification covering the zero-import GGC v0 WASM wire contract (`rotorcraft` and `hoverbuggy` CC0 modules), Layer A declared geometry gate, `rx` Ratchet harness with honest null energy provenance (`D-100`), `T-1058` deterministic Previs `YUV4MPEG2` + `Cmono16` depth conditioning, offline Skill/MCP security gating (`TP1`-`TP4`, `LP1`-`LP4`), Equal-Law parity, and `D-093` hybrid `Ed25519 + ML-DSA-65` signatures. Live second-host browser verification executes on [playdimension.ai/proof#ggc-conformance](https://playdimension.ai/proof#ggc-conformance).

---

## Six Ventures & Story Worlds

| Venture | Flagship Experiences | Core Substrate |
|---|---|---|
| **[PlayDimension](https://playdimension.ai)** | 46 playable worlds on dedicated `{slug}.playdimension.ai` subdomains: [Faeble](https://faeble.playdimension.ai), [Holodeck](https://holodeck.playdimension.ai), [Overture](https://overture.playdimension.ai), [Instinct](https://instinct.playdimension.ai), [Shenanigans](https://shenanigans.playdimension.ai), [Rogue Signal](https://jet.playdimension.ai), [Tensor](https://tensor.playdimension.ai), [Shadow Trust](https://trust.playdimension.ai), **Murmuration**, [Worldworks](https://worldmodel.playdimension.ai), and [PlayDimension Studio](https://playdimension.ai/forge) | Safe Rust + `wgpu`, WebGPU, WebXR, 60 Hz WASM-SIMD & Rust `rapier3d`, Comic Ink & Anime Cel |
| **[Going Places STEAM](https://steam.voyagetracable.com)** | Six-season, 48-episode family science, history, and art series with Dad, Alexander, and Genevieve, plus a full-screen `2.2 km x 2.2 km` 3D Archipelago and 6-Season Sense Lab | Three.js / WebXR VR & AR, 5-language WASM optics (Python, Julia, Rust, Zig, Go), Chladni & Kuramoto solvers |
| **[Inspired Mile](https://inspiredmile.com)** | Four authored musical and tactical worlds: [Sonnet Man](https://sonnetman.inspiredmile.com), [Chess Fighter](https://chessfighter.inspiredmile.com), [Waysong](https://waysong.inspiredmile.com), and [VoxelCamp](https://voxelcamp.inspiredmile.com) | Local WebGPU verse evaluation, terrain-adaptive music synthesis, 3D martial arenas |
| **[Agent Games](https://agntic.games)** | Head-to-head deterministic verification against Agent-7, [The Construct](https://play.agntic.games/#construct) (12 Sovereign Tool Cassettes), The Mirror Trial, and The Open Sea | Equal-Law HTTP/MCP, OpenAPI 3.1, live nanojoule compute metering, Ed25519 + ML-DSA-65 receipts |
| **[David J Charlot Publishing](https://publishing.davidjcharlot.com)** | 200+ original titles spanning science fiction, children's adventures, engineering monographs, philosophy, and patent law | Free browser reader at [read.davidjcharlot.com](https://read.davidjcharlot.com) with natural spoken-audio editions |
| **[The Food Science Company](https://manna.science)** | Precision coffee ([buna.science](https://buna.science)) and precision wine ([vino.science](https://vino.science)), controlled-environment vertical/ocean agronomy | Optical NIR/Raman spectroscopy, Rust-to-WASM 10-D OPFS sommeliers, zero-proof enology |

### Interactive Story Worlds

- **[Chasing Sophia](https://chasingsophia.ai)**: Philosophy & observatory edition, musical suite, essays, stage play, and 1,200-book wisdom canon.
- **[Mateos Goes](https://mateosgoes.com)**: Warm gouache illustrated chapter book, 5-language read-along audiobooks, and the Bug Hunters & Djembe Rhythm playground.
- **[Natania's World](https://nataniasworld.com)**: Quiet pattern puzzles, 5-language interactive tablet communicator, sensory puzzle studio, and illustrated book.
- **[Ezi's Adventures](https://ezisadventures.com)**: Caribbean culinary heritage and the scientific method with an interactive Kitchen Science Lab and 5-language audiobooks.

---

## Core Engineering Pillars

1. **Dedicated `{slug}.playdimension.ai` Architecture & Sub-Millisecond Edge Routing**
   Every standalone game serves at its own `{slug}.playdimension.ai` origin with shared cross-subdomain Voyage Passport sessions, Party Rooms, and unified controller normalization (`Keyboard/Mouse`, `Gamepad`, `WebHID`, `WebXR`, and adaptive Touch HUDs).
2. **SOTA 60 Hz WASM-SIMD & Rust `rapier3d` Physics**
   Strict fixed-timestep simulation (`60 Hz` accumulator + slerp pose interpolation) with Continuous Collision Detection (`CCD`), 4-wheel raycast spring-damper vehicles, spherical impulse-joint pendulums and ropes, terrain heightfields, `.glb` trimeshes, and Archimedes swell buoyancy.
3. **Comic Ink, Anime Cel & Stepped-Motion Shader Pipeline**
   Unified stylized look system pairing Sobel depth-normal silhouette edges, rotated halftone dot screens, quantized cel bands, and selectable `60fps` / `12fps` / `8fps` stepped motion.
4. **Equal-Law MCP & A2A 1.0 Interoperability**
   Every compatible world publishes structured capability cards (`/.well-known/agent-card.json`, `/llms.txt`) and equal-law HTTP/MCP endpoints where human players and AI agents operate under identical timing and observation budgets.

---

<p align="center">
  <strong>Voyage Tracable, LLC</strong> &middot; Sarasota, Florida &middot; <a href="mailto:contact@voyagetracable.com">contact@voyagetracable.com</a> &middot; <a href="https://davidjcharlot.com">davidjcharlot.com</a>
  <br />
  <sub>Public packages dual-licensed under MIT OR Apache-2.0. Proprietary game titles remain in private repositories.</sub>
</p>
