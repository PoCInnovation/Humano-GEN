# Humano-GEN

**Turn one sentence into a realistic, animated 3D human, with Claude and Blender.**

> 🚧 **Early stage.** The [architecture](./ARCHITECTURE.md) is written, the code is not. There is nothing to run yet, and the sections below say what is planned.

AI assistants can write Blender scripts, but a human body modelled from code rarely looks right, and each correction costs more time and tokens. Humano-GEN takes the modelling away from the AI: Claude describes the character, and a tested Python kit builds it from ready-made parts.

The goal is a complete pipeline, from text to animated character, that runs on your own computer with a regular Claude subscription and no paid 3D generation service.

## How does it work?

```mermaid
flowchart LR
    A["Your sentence"] --> B["Claude writes<br>a short spec"]
    B --> C["Python kit builds<br>the human in Blender"]
    C --> D{"Automatic<br>checks"}
    D -- fail --> B
    D -- pass --> E["Claude reviews<br>one preview image"]
    E -- fix --> B
    E -- good --> F["Final video,<br>.blend and .glb"]
```

1. **Claude writes a spec**, a short file that describes the body, face, skin, hair, outfit and motion.
2. **The kit builds the character** in Blender from a library of validated parts and real motion capture.
3. **Automatic checks** catch defects without using the AI: sliding feet, clothes clipping through the body, impossible joints.
4. **Claude reviews a single image** and adjusts the spec, 3 attempts at most.
5. **Blender renders** the final video and exports the files.

An extract from a spec:

```json
{
  "name": "martha",
  "body": { "sex": "female", "age": 60, "height_cm": 163, "weight": 0.3 },
  "hair": { "preset": "bun_02", "color": "grey" },
  "motion": { "preset": "tired_walk_01", "duration_s": 6 }
}
```

It builds on [MPFB](https://extensions.blender.org/add-ons/mpfb/) (the MakeHuman add-on for Blender) for bodies, motion capture for movement, and Cycles for the final render. The [architecture document](./ARCHITECTURE.md) covers the design, technical choices and risks.

### Roadmap

- [ ] **Step 0:** measure what Claude spends on a character without the kit
- [ ] **Step 1:** generate 3 different still humans from 3 specs
- [ ] **Step 2:** make them walk
- [ ] **Step 3:** make them realistic (skin, eyes, hair, lighting)
- [ ] **Step 4:** go from one sentence to a finished character
- [ ] **Step 5:** grow the library of faces, outfits and motions
- [ ] **Step 6:** extend the approach to animals, furniture and objects

## Getting Started

### Installation

The kit is not available yet. To prepare your machine for development:

1. Install [Blender](https://www.blender.org/download/). Development targets version 5.1.
2. In Blender, install **MPFB** from `Edit > Preferences > Get Extensions`.
3. Download the MakeHuman system assets pack, load it with MPFB's `Load pack from zip file`, then restart Blender.
4. Install [Claude Code](https://code.claude.com/docs) and sign in with your Claude subscription.
5. Clone this repository:

```sh
git clone https://github.com/PoCInnovation/Humano-GEN.git
```

### Quickstart

*Planned for step 4.* From Claude Code, in this repository:

```
/human 60-year-old woman, slim, grey hair, tired walk
```

### Usage

*Planned.* Each character will have its own folder in `characters/`, with its spec, preview, video and 3D files. To change a character, you will edit its spec or ask Claude to, then build it again.

## Get involved

You're invited to join this project ! Check out the [contributing guide](./CONTRIBUTING.md).

If you're interested in how the project is organized at a higher level, please contact the current project manager.

## Our PoC team ❤️

The team list is coming soon.

<h2 align=center>
Organization
</h2>

<p align='center'>
    <a href="https://www.linkedin.com/company/pocinnovation/mycompany/">
        <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn logo">
    </a>
    <a href="https://www.instagram.com/pocinnovation/">
        <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram logo"
>
    </a>
    <a href="https://twitter.com/PoCInnovation">
        <img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter logo">
    </a>
    <a href="https://discord.com/invite/Yqq2ADGDS7">
        <img src="https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white" alt="Discord logo">
    </a>
</p>
<p align=center>
    <a href="https://www.poc-innovation.fr/">
        <img src="https://img.shields.io/badge/WebSite-1a2b6d?style=for-the-badge&logo=GitHub Sponsors&logoColor=white" alt="Website logo">
    </a>
</p>

> 🚀 Don't hesitate to follow us on our different networks, and put a star 🌟 on `PoC's` repositories

> Made with ❤️ by PoC