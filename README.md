# VNGD.PR // Public Relations & Brand Strategy Infrastructure

A high-performance, minimalist, and experiential digital presence engineered for a modern Public Relations (PR) and Brand Strategy studio. This repository showcases a production-ready frontend pipeline, combining immersive storytelling layouts with a dynamic client onboarding system.

---

## 🛠️ Architecture & Tech Stack

- **Frontend Core:** HTML5, CSS3, JavaScript (ES6+)
- **Styling Framework:** Tailwind CSS (Utility-first configuration)
- **Animation Engine:** GSAP (GreenSock Animation Platform) v3+
- **Scroll Management:** GSAP ScrollTrigger Plugin

---

## 📐 Structural Blueprint & PR Narrative Architecture

The user experience is strategically mapped out to introduce the studio's positioning, transition into proof of market execution, and filter inbound client briefs. To prevent overlapping content bugs across horizontal pinning blocks and standard vertical blocks, the DOM markup strictly enforces specific utility classes.

### 1. Positioning & Case Studies (`#horizontal`)
A side-scrolling pinning viewport that acts as the initial PR hook. The wrapper container acts as a viewport mask to hide off-screen elements, while the inner tracking layer handles the sideways transform motion across case studies.
* **Layout Classes Required:**
  - `#horizontal`: `relative w-full overflow-hidden` (Hides document-level side scrollbars)
  - `.panels`: `flex flex-row flex-nowrap h-[100svh] flex-shrink-0`
  - **Width Synchronization:** Update the inner flex width utility to match your exact card count:
    - 3 Panels = `w-[300vw]`
    - 4 Panels = `w-[400vw]`
  - Individual `<article>` panels: `w-screen min-w-[100vw] max-w-[100vw] h-full flex-shrink-0`

### 2. Core Disciplines & Strategy (`#discipline`)
A standard vertical layout block that releases the user from the side-scroll engine to display the studio's PR frameworks, capabilities grids, and media positioning sectors normally.
* **Layout Classes Required:** `w-full relative z-10 block clear-both`

### 3. Journal & Studio Manifesto (`#journal`)
A secondary horizontal pinning track scaled across 3 narrative panels. This section functions as the editorial backbone of the site, breaking down the studio's radical perspective on market perception and narrative control.
* **Layout Classes Required:**
  - `#journal`: `relative w-full h-screen overflow-hidden bg-[#0D0D0D]`
  - `.journal-panels`: `flex flex-row flex-nowrap w-[300vw] h-full flex-shrink-0`
  - Individual `<article>` panels: `w-screen min-w-[100vw] max-w-[100vw] h-full flex-shrink-0`

---

## ⚡ JavaScript Core Mechanics

The primary script runner coordinates three isolated core subsystems inside a unified window load listener to protect execution positioning math:

1. **Horizontal Matrix Engine:** Tracks mousewheel depth to calculate precise CSS transform distances (`scrollWidth - window.innerWidth`), anchoring the visual timeline.
2. **Progress Runner Overlay:** Updates the width percentage of the `#journal-progress` node automatically as the user traverses the editorial journal segment.
3. **Chameleon Onboarding Pipeline:** Listens across all `.trigger-briefing` utility classes. The controller checks the text values of the clicked button to instantly morph headers on the fly:
   - Elements containing the word `"slot"` adapt the overlay text to a high-scarcity **Reservation Protocol** configuration for exclusive PR partnerships.
   - Core buttons configure the overlay framework to **Project Initiation** briefing states for general narrative assessments.

---

## 🛠️ Maintenance & Troubleshooting Checkpoints

### Panel Scale Adjustment
When modifying the slide count in either horizontal track (e.g., adding a new PR case study or journal piece), the outer wrapper panel size must immediately sync in the HTML:
- `w-[300vw]` for 3 active slides, `w-[400vw]` for 4 active slides, etc.

### Core Layout Breaks or Vertical Stacking
If pinned areas lose their frame locks or drop into a vertical block list:
- Double-check that `#horizontal` or `#journal` contains `h-screen` (or `h-[100svh]`) alongside `overflow-hidden`.
- If a global smooth-scrolling engine (like Lenis) is integrated into your framework, append `pinType: "transform"` directly to the GSAP ScrollTrigger config blocks to prevent layout calculation dropouts.

---

## 📄 License & Usage

This project is open-source and available under the **MIT License**. 

Feel free to fork this repository, adapt the horizontal GSAP scrolling architecture, or use the dynamic chameleon modal pipeline for your own personal or commercial portfolios. If you find the structural pinning fixes helpful, a credit link back to this repository is always appreciated.

---

## 🔮 Portfolio & Support Contact

As this is a production-ready showcase of my frontend engineering, interactive motion design, and digital brand implementation pipeline, feel free to explore the code to see how the systems interact.

* **Collaboration:** Like the minimalist, motion-driven aesthetic? If you want to build a high-performance web experience or need custom animation frameworks integrated into your product, let's connect through the contact link on the live site!

---

⚡ *Engineered for high-impact performance and seamless user experiences.*