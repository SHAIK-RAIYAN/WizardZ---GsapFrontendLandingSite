# WizardZ

A landing page built with **React 19** and **Vite**. This project focuses on performance-first animations using **GSAP (GreenSock)**, featuring complex timelines, scroll-scrubbing effects.

## 🚀 Tech Stack

| Category       | Technology           | Version |
| -------------- | -------------------- | ------- |
| **Core**       | React                | ^19.2.0 |
| **Build Tool** | Vite                 | ^7.2.0  |
| **Styling**    | Tailwind CSS         | ^4.0.0  |
| **Animation**  | GSAP + ScrollTrigger | ^3.12.0 |
| **Icons**      | RemixIcon            | ^4.7.0  |

## ✨ Key Features

- **Orchestrated Entry Animations:** Complex `gsap.timeline()` sequences for hero elements with staggered delays.
- **Scroll-Driven Interactions:** Utilizes `ScrollTrigger` with `scrub` properties to sync animations directly with the user's scroll position.
- **Performance Optimization:** Implements the `@gsap/react` hook (`useGSAP`) for proper React lifecycle management, ensuring animations are context-safe and cleaned up on unmount.
- **Modern Layout Architecture:** Features a CSS Grid/Flexbox "Bento" style services section and a responsive case study slider.

## 🛠️ Installation & Setup

1.  **Clone the repository**

    ```bash
    git clone [https://github.com/SHAIK-RAIYAN/WizardZ---GsapFrontendLandingSite.git](https://github.com/SHAIK-RAIYAN/WizardZ---GsapFrontendLandingSite.git)
    cd WizardZ---GsapFrontendLandingSite
    ```

2.  **Install dependencies**

    ```bash
    npm install
    ```

3.  **Start the development server**

    ```bash
    npm run dev
    ```

4.  **Build for production**
    ```bash
    npm run build
    ```

## 📂 Project Structure

```text
GsapFrontendSite
├── public/              # Static assets (Brand logos, illustrations)
├── src/
│   ├── assets/          # Custom fonts and internal assets
│   ├── App.jsx          # Main component containing GSAP logic
│   ├── main.jsx         # React entry point
│   └── index.css        # Tailwind directives and global styles
├── eslint.config.js     # Linter configuration
├── tailwind.config.js   # Tailwind configuration
└── vite.config.js       # Vite configuration



## 🧩 Animation Architecture

This project moves away from standard CSS transitions in favor of imperative JavaScript animations for granular control.

### Core Implementation Details:

  * **Scoped Selectors:** Using `useRef` for container scoping ensures GSAP only targets elements within the specific component instance.
  * **Timeline Management:**
      * `tl` (Main): Handles the initial load sequence (Navigation -\> Hero Text -\> Hero Images).
      * `tl2` (Services): A scrub-linked timeline that animates cards in from alternating X-axes (`x: -300` / `x: 300`) as the user scrolls.
      * `tl6` (Case Studies): Applies a sequential blur and opacity reveal effect (`stagger: 0.15`) for a cinematic feel.

## 🤝 Contributing

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'feat: add some amazing feature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 👤 Author

**Shaik Raiyan**

  * [Portfolio](https://shaikraiyan.me/)
  * [LinkedIn](https://www.linkedin.com/in/shaik-raiyan/)
  * [GitHub](https://github.com/SHAIK-RAIYAN/)

-----

*Built with ❤️ by Shaik Raiyan.*

```
