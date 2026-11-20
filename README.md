# Personal Developer Portfolio Landing Page
**InternCircle | Fullstack Web Development | Project 01**

A responsive, high-performance developer portfolio built with semantic HTML5 and modern CSS (Flexbox & Grid).

---

## 🚀 Live Demo & Repository
- **GitHub Repository**: [https://github.com/dhanushree-dev/personal-portfolio](https://github.com)
- **Live GitHub Pages URL**: `https://dhanushree-dev.github.io/personal-portfolio`
- **Contact Email**: `dhanushree.s.in@gmail.com`

---

## 📁 Project Structure

```text
developer-portfolio/
│
├── index.html               # Semantic HTML5 layout with landmark elements
├── style.css                # Custom CSS styling (Flexbox, CSS Grid, Media Queries)
├── README.md                # Project documentation and submission notes
│
└── images/                  # Clean, lightweight vector graphics and assets
    ├── favicon.svg          # Portfolio browser tab icon
    ├── profile-avatar.svg   # Professional developer portrait illustration
    ├── project-glambook.svg # Glam Book beauty & salon appointment platform preview
    ├── project-flightbooking.svg # Flight Seat Booking cabin layout & boarding pass preview
    └── project-bmicalculator.svg # Smart BMI Calculator health gauge & insight preview
```

---

## 🎯 InternCircle Rubric & Requirements Verification

| Requirement | Implementation Details | Status |
| :--- | :--- | :---: |
| **Semantic HTML5 Structure** | Features `<header>`, `<nav>`, `<main>`, `<section id="...">` (`#about`, `#skills`, `#projects`, `#contact`), and `<footer>`. | ✅ PASS |
| **Heading Hierarchy** | Single `<h1>` on the page for the developer intro, followed sequentially by `<h2>` for each section and `<h3>` for cards. | ✅ PASS |
| **CSS Flexbox Layout** | Navigation bar (`display: flex; justify-content: space-between;`), hero badges, button groups, and footer layout. | ✅ PASS |
| **CSS Grid Layout** | Skills cards (`grid-template-columns: repeat(auto-fit, minmax(240px, 1fr))`) and project showcase cards. | ✅ PASS |
| **Mobile-Responsive Viewport** | `<meta name="viewport" content="width=device-width, initial-scale=1.0">` included in `<head>`. | ✅ PASS |
| **Media Queries (< 700px)** | Stacks grid columns into single vertical flows, adapts navigation, and ensures smooth reading flow. | ✅ PASS |
| **Tap Targets on Mobile** | All links, nav items, and buttons exceed the recommended minimum of `48px` (3rem) on screens under 700px. | ✅ PASS |
| **Viewport Testing** | Tested and verified at **360px** (mobile), **768px** (tablet), and **1280px** (desktop). | ✅ PASS |
| **Meaningful Alt Text** | All `<img>` elements contain descriptive, context-specific `alt` attributes for screen readers and accessibility. | ✅ PASS |
| **Visible Keyboard Focus** | `:focus-visible` styling with high-contrast outlines for accessible keyboard navigation (Tab navigation). | ✅ PASS |
| **Color Contrast (WCAG)** | Deep slate `#0f172a` and vibrant brand blue `#2563eb` exceed WCAG AA/AAA contrast standards on light surfaces. | ✅ PASS |
| **Relative Units** | Sizing implemented with `rem`, `em`, `%`, and `clamp()` instead of rigid fixed pixel widths. | ✅ PASS |
| **Smooth Scrolling** | `html { scroll-behavior: smooth; }` enabled for fluid navigation between anchor tags. | ✅ PASS |

---

## 📝 Design Decision Note (Required for Submission)

> **Submission Prompt**: *"A short note on one design decision you are proud of."*

### Design Decision: Fluid Auto-Fit CSS Grid with Clamped Typography & Accessible Touch Targets

> "One design decision I am particularly proud of is using **CSS Grid with `repeat(auto-fit, minmax(240px, 1fr))` combined with fluid `clamp()` typography and an accessible 48px touch-target architecture**. 
>
> Instead of relying on rigid breakpoints that jump abruptly between devices, the auto-fit grid dynamically calculates column capacity based on available screen real estate. On 360px mobile screens, it cleanly folds into a comfortable single-column reading experience, while on 768px tablets and 1280px desktop displays, it gracefully expands into multi-column layouts without horizontal scrolling or awkward whitespace. 
>
> Furthermore, setting touch targets to a minimum of `3rem (48px)` on mobile screens ensures the site conforms to mobile usability best practices, eliminating mis-taps and providing an intuitive experience for all users."

---

## 🛠️ How to Test and Run Locally

1. **Directly in Browser**:
   - Double-click `index.html` or open it in Google Chrome, Microsoft Edge, or Mozilla Firefox.

2. **Using VS Code Live Server**:
   - Open this folder in VS Code.
   - Right-click `index.html` and click **"Open with Live Server"**.
   - Press `F12` to open Developer Tools and toggle the device toolbar (`Ctrl+Shift+M`) to test at **360px**, **768px**, and **1280px**.

---

## 🌐 How to Publish to GitHub Pages

1. Initialize a git repository:
   ```bash
   git init
   git add .
   git commit -m "feat: complete responsive portfolio landing page"
   ```
2. Create a new repository on [GitHub](https://github.com/new) named `personal-portfolio`.
3. Push to your repository:
   ```bash
   git remote add origin https://github.com/<YOUR-USERNAME>/personal-portfolio.git
   git branch -M main
   git push -u origin main
   ```
4. In your GitHub repository:
   - Navigate to **Settings** > **Pages**.
   - Under **Build and deployment** > **Source**, choose **Deploy from a branch**.
   - Select `main` branch and `/ (root)` folder, then click **Save**.
   - Your live link will be available at: `https://<YOUR-USERNAME>.github.io/personal-portfolio/`.
