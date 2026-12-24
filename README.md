![Profile image](https://res.cloudinary.com/dgihigbo4/image/upload/v1772409696/about-us-co-founder-main_jfaxjt.webp)

# Chris McGimpsey-Jones (cipheranarchist)

╭∩╮( •̀_•́ )╭∩╮ Anarchist, Futurist & Freedom Publishers Union™ 
Co-Founder / QANONSEC™ / Cicada 3301® / Software Architect & 
Engineer, Entrepreneur in AI & quantum computing observer / 🇨🇳 
China Interdependence Advocate

---

<a href="https://orcid.org/0009-0002-5149-5907"><img src="https://img.shields.io/badge/ORCID-green" alt="ORCID badge"></a>
&nbsp;
<a href="https://www.researchgate.net/profile/Chris-Mcgimpsey-Jones"><img src="https://img.shields.io/badge/ResearchGate-00CCBB" alt="ResearchGate badge"></a>
&nbsp;
<a href="https://independent.academia.edu/ChrisMcGimpseyJones"><img src="https://img.shields.io/badge/Academia-gray" alt="Academia badge"></a>
&nbsp;
<a href="https://scholar.google.com/citations?user=f0M8HakAAAAJ&hl"><img src="https://img.shields.io/badge/Google_Scholar-blue" alt="Google Scholar badge"></a>
&nbsp;
<a href="https://www.x.com/cipheranarchist"><img src="https://img.shields.io/badge/X @cipheranarchist-black" alt="X badge"></a>

---

- 🔨 `Hash/Sh`, `C/C++`, `Rust`, `COBOL`, `Python`, `Perl5/Perl6`, `Ruby`, `Node.js`, `JavaScript`, `HTML/CSS`

- 🏗️ `sh2c`, `GCC/G++`, `Clang`, `Fil-C`, `Safe-C`, `Nuitka`, `PAR`, `Raku++`

- 🌍 Active with **Freedom Publishers Union™**, **Creative Commons** and **The Tor Project**.

- 💻 Active on GitHub and GitFlic with:
  - [H Navigator](https://www.github.com/fpucore/h-navigator), also on [GitFlic](https://www.gitflic.ru/project/fpucore/h-navigator)
  - [TrueCrypt](https://www.github.com/fpucore/truecrypt), also on [GitFlic](https://www.gitflic.ru/project/fpucore/truecrypt)
  - [Openbox](https://www.github.com/fpucore/openbox) (_See timeline below for more information_)
  - [systemd](https://www.github.com/fpucore/systemd)
  - [XLibre2](https://www.github.com/fpucore/xlibre2)
  - [mplayer3](https://www.github.com/fpucore/mplayer3)
  - [FFmpeg-next](https://www.github.com/fpucore/ffmpeg-next)
  - [GStreamer2](https://www.github.com/fpucore/gstreamer2)

---
title: Openbox — Origins -> Continuation
config:
  theme: base
  flowchart:
    padding: 20
  themeVariables:
    background: "#0D1117"
    mainBkg: "#161B22"
    lineColor: "#8B949E"
    textColor: "#E6EDF3"
    fontFamily: "Arial"
---
flowchart TD
    %% Styling definitions
    classDef upstream fill:#CFE2F3,stroke:#6FA8DC,stroke-width:2px,color:#0B2545,text-align:left;
    classDef hiatus fill:#161B22,stroke:#30363D,stroke-width:2px,stroke-dasharray:5 5,color:#8B949E,text-align:center;
    classDef continuation fill:#12261E,stroke:#238636,stroke-width:2px,color:#E6EDF3,text-align:left;
    classDef prerelease fill:#12261E,stroke:#3FB950,stroke-width:2px,stroke-dasharray:4 2,color:#FFFFFF,text-align:left;

    %% Nodes
    v361["<div style='width:500px; text-align:left'><b>2015: July 1 — Openbox 3.6.1</b><br/>- Last official upstream release<br/>- Original development lineage</div>"]:::upstream

    gap["<div style='width:500px; text-align:center'><b>2016–2025</b><br/>No development</div>"]:::hiatus

    v372["<div style='width:500px; text-align:left'><b>2026: May 24 — Openbox 3.7.2</b><br/>- GLib 2.70+ modernization<br/>- Memory-safety and const-correctness<br/>- Unnamed Window bug resolved<br/>- XLibre optimization<br/>- Zero-warning compilation</div>"]:::continuation

    v380["<div style='width:500px; text-align:left'><b>2026: July 17 — Openbox 3.8.0</b><br/>- Introduced Rust-supervised, Perl 6-transpiled session manager<br/>- Three-tier graceful degradation pipeline<br/>- Memory-safe process supervision<br/>- Unified session logging<br/>- Runtime and build-time toolchain detection</div>"]:::continuation

    v381["<div style='width:500px; text-align:left'><b>2026: October 25 — Openbox 3.8.1</b><br/>- Ported upstream memory-leak fixes<br/>- GLib requirement updated</div>"]:::continuation

    v382["<div style='width:500px; text-align:left'><b>2026: October 27 — Openbox 3.8.2</b><br/>- Memory-leak fix corrections<br/>- Omni-patch installer improvements</div>"]:::continuation

    v383["<div style='width:500px; text-align:left'><b>2026: December 1 — Openbox 3.8.3</b><br/>- Introduced bb-slit integration<br/>- Default slitrc installation</div>"]:::continuation

    v390["<div style='width:500px; text-align:left'><b>2026: December 24 — Openbox 3.9.0 (Pre-release)</b><br/>- Renderer modernization<br/>- Restored rectangle, elliptic and pipe-cross gradients<br/>- Improved gradient interpolation<br/>- 64-bit image scaling arithmetic<br/>- Image and memory-management improvements<br/>- Bevel rendering refinements<br/>- Introduced the BBPixel* identity convention</div>"]:::prerelease

    %% Connections
    v361 -.-> gap -.-> v372 --> v380 --> v381 --> v382 --> v383 --> v390

---

- 💬 `ping` me about...  **anything**

---

### Heads up!

If you're looking for my **AfterACE** and 🫛 **EasyPEA** programs they are available over on my [GitLab](https://www.gitlab.com/fpucore).

---

![Cute Arch logo](https://www.qanonsec.com/images/upload/2026/12/23/20261223064851-86ff2e81.png) Yes, I am _that dude_ who first introduced parallel package processing to the Arch Linux pacman framework!
