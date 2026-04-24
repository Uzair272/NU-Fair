# 🌌 University Job Fair Portal

A breathtaking, competition-winning Job Fair Portal built with React. This application provides a premium, startup-tier experience for university students, registering companies, and event administrators. 

Designed with a deep-space dark theme, animated aurora backgrounds, and glassy UI elements, it stands out from traditional academic assignments to look indistinguishable from a funded tech product.

## ✨ Features

- **Interactive Job Board**: Real-time search and category filtering over available company positions.
- **Student Registration**: Controlled forms for students to register with live validation (Name, Email, Student ID, CGPA).
- **Company Applications**: Dedicated workflow for companies to submit their interest to recruit at the fair.
- **Event Feedback System**: Interactive 5-star rating system with dynamic hover and active states.
- **Admin Dashboard**: Live statistics overview summarizing registrations, job applications, and average ratings in an easy-to-read data table.
- **Mobile-First Responsive Design**: Flawless layouts from 360px up to 1440px+, featuring a custom slide-down mobile hamburger menu.

## 🎨 Visual Identity

- **Theme**: Deep space black (`#050508`) with layered glassmorphism.
- **Color Palette**: Electric Violet (`#7c3aed`), Neon Cyan (`#06b6d4`), and Soft White (`#f8fafc`).
- **Aurora Background**: Three multi-colored radiating orbs powered purely by CSS `@keyframes` that drift endlessly in the background.
- **Typography**: Display headings set in **Space Grotesk** with UI copy in **Inter**.

## 🚀 Getting Started

If you want to run this application locally, you can easily spin it up using Vite or Create React App.

### Option 1: Quick Start (Create React App)
1. Clone this repository.
2. Navigate to the project directory:
   ```bash
   cd portal-app
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm start
   ```
5. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## 🛠️ Developer Write-up

### What Was Built
Replaced static, rigid HTML layouts with a state-driven, dynamic React architectural layout:
1. **Dynamic State-driven Job Board**: No page reloads; instantaneous feedback on search filters.
2. **Robust Form Handlers**: Fully controlled React forms with live inline validation and automated error catching without data loss. 
3. **Immersive UX**: Glassmorphism UI, detailed micro-interactions, CSS pulse-glow button wrappers, and visual data hierarchy.
4. **Intuitive Navigation**: Instant context switching using React `useState` component routing, bolstered by active UI indicators.
5. **Modular Architecture**: The single-file deliverable is cleanly broken internally into reusable components (`Navbar`, `Hero`, `JobList`, `JobCard`, `FormPage`, `Dashboard`) scaling beautifully for production use.

---

*Built with ❤️ utilizing React, modern CSS, and unyielding attention to detail.*