# Hoodie Hub

Hoodie Hub is a front-end prototype of an online hoodie store, implemented with standard web technologies (HTML, CSS, and JavaScript). It demonstrates product presentation, branding, and basic client-side user interactions suitable for a portfolio project or a UI prototype.

## Abstract

Hoodie Hub is a front-end prototype of an online hoodie store, created using standard web technologies (HTML, CSS, and JavaScript) to showcase product presentation, branding, and basic user interaction. The site features a prominent hero section, a structured product catalog with visually-rich product cards (name, price, image, and an "Add to Cart" button), and a consistent navigation/header and footer. User onboarding is provided through `signup` and `login` pages — the sign-up flow persists credentials into `localStorage` as a lightweight demonstration of account creation, and the login flow validates those credentials and navigates back to the storefront. Styling emphasizes a modern, accessible look with flexible layouts for different viewports. Hoodie Hub is suitable as a portfolio piece demonstrating UI design, client-side interactivity, and simple authentication flows; it provides a solid base for adding real cart logic, backend integration, and secure user management later.

---

## Table of Contents

- CHAPTER 1 INTRODUCTION
- CHAPTER 2 SOFTWARE REQUIREMENT SPECIFICATION
- CHAPTER 3 FEASIBILITY STUDY
- CHAPTER 4 SYSTEM DESIGN
- CHAPTER 5 TESTING
- CHAPTER 6 SNAPSHOTS
- CHAPTER 7 CONCLUSION
- REFERENCES

---

CHAPTER 1 INTRODUCTION

This project, Hoodie Hub, is a simple front-end e-commerce prototype built to demonstrate core web development skills: responsive layout, UI design, and client-side interactivity. The primary goal is to present a curated hoodie collection attractively while providing basic user flows such as sign-up and login. The project is intended as a portfolio piece and teaching example rather than a production-ready store.


CHAPTER 2 SOFTWARE REQUIREMENT SPECIFICATION

- System type: Static front-end web project.
- Client environment: Modern web browser (Chrome, Edge, Firefox, Safari) with JavaScript enabled.
- Development tools: Any code editor (VS Code recommended), Git (optional), Node.js/npm (optional for serving), Python (optional for `http.server`).
- Dependencies: None required. Optional dev utilities: `http-server` (Node), `python -m http.server`.

Functional requirements:
- Display a homepage with hero section, product catalog, and navigation.
- Allow users to sign up and log in (client-side demo using `localStorage`).
- Present product cards with images, names, prices, and an "Add to Cart" button (UI only).

Non-functional requirements:
- Responsive layout that adapts to different viewport widths.
- Clean and consistent visual styling.
- Fast load times for static assets.


CHAPTER 3 FEASIBILITY STUDY

Technical feasibility:
- The project uses basic web technologies and runs entirely in the browser; no server is required for the current feature set.
- All required features can be implemented with HTML, CSS, and vanilla JavaScript.

Operational feasibility:
- Easy to run locally for demos and interviews.
- Simple onboarding for users to try the sign-up/login flows.

Economic feasibility:
- Minimal cost to develop and host (static hosting on GitHub Pages or Netlify is sufficient).


CHAPTER 4 SYSTEM DESIGN

Overview:
- The app is a static website composed of three main pages: `index.html` (storefront), `signup.html`, and `login.html`.

Front-end architecture:
- Presentation: `style.css` provides global styles; `login.css` and `signup.css` provide form-specific styles.
- Behavior: `signup.js` and `login.js` implement client-side flows; further JS for cart and dynamic product rendering can be added.

Data model (client-side demo):
- Product entries are currently hard-coded in `index.html`.
- User credentials are stored in `localStorage` under `userEmail` and `userPassword` for demonstration only.

Suggested improvements:
- Move product data to a `products.json` and render product cards dynamically.
- Implement a client-side cart persisted in `localStorage` with add/remove/count operations.
- Replace `localStorage` credential demo with a mock API or backend that stores hashed passwords and issues tokens.


CHAPTER 5 TESTING

Testing strategy:
- Manual UI testing across responsive breakpoints (desktop, tablet, mobile).
- Manual form validation testing for sign-up and login paths.

Suggested test cases:
- Sign-up with valid inputs → expect redirect to `login.html` and `localStorage` keys set.
- Sign-up with invalid input (short password or missing email) → expect validation alert.
- Login with matching credentials → expect redirect to `index.html`.
- Login with incorrect credentials → expect an "invalid" alert.
- Product layout on narrow screens → verify cards stack and buttons remain accessible.

Optional: Add automated tests (Jest + jsdom for DOM tests or Cypress for end-to-end UI tests) when more JavaScript logic is added.


CHAPTER 6 SNAPSHOTS

Include screenshots showing key pages and flows. Recommended images to add to the repo (create a `snapshots/` folder):

- `snapshots/home-desktop.png` — homepage shown on desktop width.
- `snapshots/home-mobile.png` — homepage shown on mobile width.
- `snapshots/signup.png` — sign-up page.
- `snapshots/login.png` — login page.

To add snapshots: open the app in a browser, take screenshots, and place them in `snapshots/`. Reference them in this README using standard Markdown image syntax.


CHAPTER 7 CONCLUSION

Hoodie Hub demonstrates clean UI design, basic client-side interactivity, and simple user flows suitable for a portfolio demonstration. It is intentionally lightweight and easy to extend: adding a dynamic product API, a persistent cart, and secure authentication are natural next steps to move the project toward production-readiness.


REFERENCES

- MDN Web Docs — HTML, CSS, and JavaScript guidance: https://developer.mozilla.org/
- CSS-Tricks — patterns and layout techniques: https://css-tricks.com/
- Stack Overflow — community Q&A for implementation questions: https://stackoverflow.com/
- W3Schools — examples and simple tutorials: https://www.w3schools.com/

---

If you want, I can now:

- Add example screenshots in `snapshots/` (I can generate placeholder images or you can provide screenshots).  
- Convert `index.html` to use a `products.json` and dynamic rendering.  
- Implement a persistent client-side cart.

Tell me which change to make next and I will implement it.