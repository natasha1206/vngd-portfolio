# VNGD.PR // Interactive Landing Infrastructure

A high-performance, minimalist, and experiential studio landing page built with custom layout architectures, tailored animations, and a dynamic lead acquisition pipeline.

---

## 🛠️ Architecture & Tech Stack

- **Frontend Core:** HTML5, CSS3, JavaScript (ES6+)
- **Styling Framework:** Tailwind CSS (Utility-first configuration)
- **Animation Engine:** GSAP (GreenSock Animation Platform) v3+
- **Scroll Management:** GSAP ScrollTrigger Plugin

---

## 📐 Structural Blueprint & Layout Engineering

The layout switches between horizontal pinned blocks and standard vertical sections. To keep scrolling fluid and prevent overlapping content bugs, the DOM markup must strictly enforce specific utility classes.

### 1. Hero / Case Studies (`#horizontal`)
A side-scrolling pinning viewport. The wrapper container acts as a mask to hide off-screen panels, while the inner tracking layer handles the sideways transform motion.
* **Layout Classes Required:**
  - `#horizontal`: `relative w-full overflow-hidden` (Hides document-level side scrollbars)
  - `.panels`: `flex flex-row flex-nowrap h-[100svh] flex-shrink-0`
  - **Width Synchronization:** Update the inner flex width utility to exactly match your card count:
    - 3 Panels = `w-[300vw]`
    - 4 Panels = `w-[400vw]`
  - Individual `<article>` panels: `w-screen min-w-[100vw] max-w-[100vw] h-full flex-shrink-0`

### 2. Discipline / Capabilities (`#discipline`)
A standard vertical layout block that releases the user from the side-scroll engine to display text grids normally.
* **Layout Classes Required:** `w-full relative z-10 block clear-both`

### 3. Journal Manifesto (`#journal`)
A secondary horizontal pinning track scaled across 3 narrative panels. It mirrors the structural masking setup of the first section using separate element identifiers.
* **Layout Classes Required:**
  - `#journal`: `relative w-full h-screen overflow-hidden bg-[#0D0D0D]`
  - `.journal-panels`: `flex flex-row flex-nowrap w-[300vw] h-full flex-shrink-0`
  - Individual `<article>` panels: `w-screen min-w-[100vw] max-w-[100vw] h-full flex-shrink-0`

---

## ⚡ JavaScript Core Mechanics

The primary script runner bundle coordinates three isolated core systems inside a unified window load listener to protect execution positioning math:

1. **Horizontal Matrix Engine:** Tracks mousewheel depth to calculate precise CSS transform distances (`scrollWidth - window.innerWidth`).
2. **Progress Runner Overlay:** Updates the width percentage of the `#journal-progress` node automatically as the user traverses the journal segment.
3. **Chameleon Modal Pipeline:** Listens across all `.trigger-briefing` utility classes. The controller checks the text values of the clicked button to instantly morph headers on the fly:
   - Elements containing the word `"slot"` adapt the overlay text to **Reservation Protocol** configurations.
   - Core buttons configure the overlay framework to **Project Initiation** briefing states.

---

## 🛠️ Maintenance & Maintenance Checkpoints

### Panel Scale Adjustment
When modifying the slide count in either horizontal track, the outer wrapper panel size must immediately sync in the HTML:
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

As this is a production-ready showcase of my frontend engineering and animation pipeline, feel free to explore the code to see how the systems interact. 

* **Bug Reports & Issues:** If you spot a layout calculation glitch or want to suggest a structural enhancement to the GSAP sync engine, feel free to open an Issue or submit a Pull Request.
* **Collaboration:** Like the minimalist, motion-driven aesthetic? If you want to build a high-performance web experience or need custom automation systems integrated into your product, let's connect through the contact link on the live site!

---