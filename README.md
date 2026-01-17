

Coffee Website – Personal Understanding Guide

1. Project Structure

public/images/ → All images: beans, bag, paper, cup, machine, textures, and coffee stream GIF.

src/components/Hero.jsx → Main hero section with scroll animations.

src/components/Hero.css → Styling for hero section, beans, paper, machine, cup.

src/components/Navbar.jsx → Navigation bar.

src/components/Navbar.css → Navbar styling.

src/App.jsx → Main app importing Hero and Navbar.

src/main.jsx → Entry point for React/Vite.

package.json → Project dependencies, mainly React, GSAP.



---

2. How the Page Works

Hero Section Flow (Scroll Animations):

1. Page Load:

Heading (ESPRESSO), paragraph, and button fade in from bottom using GSAP timeline.



2. Scrolling:

Coffee beans move around and fade out (simulate scattering).

Paper slides into the machine, slightly shrinks.

Coffee stream fades in as paper reaches machine.

Cup moves and scales to center, finalizing the espresso.




All these animations use GSAP + ScrollTrigger:

gsap.to(".cup", {
  x: 1400,
  y: 1310,
  scale: 4.1,
  scrollTrigger: { scrub: true }
});

> scrub: true makes animation follow scroll progress.




---

3. CSS Highlights

.hero-left → Holds the main bag and scattered beans with absolute positions.

.hero-content → Text block with heading, paragraph, and button.

.section1 → Story section with machine, paper, cup, stream.

Z-index is used to layer beans, paper, machine, and cup correctly.

Fonts used: Rowdies for headings, Comic Neue and Quicksand for paragraphs.



---

4. Navbar

Flexbox layout with logo, links, and buttons.

Buttons: Login (dark brown) and Sign Up (light brown) with hover effects.



---

5. How Images Are Used

All images live in public/images/.

Accessed in React like:


<img src="/images/bag.png" alt="Coffee Bag" />

Beans are positioned with CSS absolute positions and moved with GSAP during scroll.



---

6. Key Concepts to Remember

useRef → References DOM elements for GSAP animations.

useEffect → Runs animations after component mounts.

GSAP Timeline → Sequence animations smoothly.

ScrollTrigger → Ties animations to scroll position.

Positioning → Absolute positioning + z-index is key for layering animations.



---

7. How to Run (Quick Reminder)

1. Open project folder in terminal.


2. Install dependencies:



npm install

3. Start dev server:



npm run dev

4. Open http://localhost:5173 in browser.


