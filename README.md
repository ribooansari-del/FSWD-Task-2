# Task 2 Authentication System : Interactive UI & Frontend Development
This project is created as part of Task 2 (Interactive UI & Frontend Development) of my Full Stack Development Internship at **ApexPlanet Software Pvt Ltd**.
A fully responsive, professional authentication system featuring Login and Registration pages with real-time validation, AJAX simulation, password management tools, and smooth animations — all built with a clean, modern SaaS aesthetic.

## 🛠️ Tools Used:

- VS Code — Code editor
- HTML5 — Semantic page structure
- CSS3 — Custom styling with CSS variables, animations, gradients
- JavaScript — Form validation, AJAX simulation, DOM manipulation
- Bootstrap 5.3 — Grid system, components, responsive utilities
- Bootstrap Icons 1.11 — Consistent iconography
- Google Fonts — Plus Jakarta Sans font family
- Git & GitHub — Version control and repository hosting


## 📁 Project Structure

### Task2/
- index.html : Home page — Features showcase & implementation steps
- login.html : Login page — With validation & success modal
- register.html : Registration page — AJAX, password tools & success modal
- README.md : This file

## 🌟 Features:

### 🎨 Frontend Features
- Semantic HTML5 — Proper use of `<nav>`, `<main>`, `<section>`, `<footer>`, `<form>` tags
- CSS3 Custom Properties — Organized color palette with CSS variables for consistent theming
- CSS Animations — Slide-up forms, scale-in modals, hover lift effects, gradient transitions
- Responsive Design — Mobile-first approach with Bootstrap 5 breakpoints (sm, md, lg, xl)
- Custom Branding — Fresh teal-coral color scheme with Plus Jakarta Sans typography
- Glassmorphism Navbar — Blurred backdrop with sticky positioning
- Smooth Scrolling — Enabled globally for all anchor links

### 💻 JavaScript Features
- Form Validation — Real-time validation for login (email format, password length) and registration (all fields)
- Password Strength Meter — Visual bar with Weak/Medium/Strong indicators based on 6 criteria
- Password Match Check — Real-time comparison with green success message
- Show/Hide Password Toggle — Eye icon with smooth icon transition on all password fields
- AJAX Simulation — Username availability check using `setTimeout` with debounced input (450ms delay)
- Success Modals — Bootstrap 5 modals for login and registration confirmation
- Console Logging — Full AJAX workflow visible in browser console for demonstration
- Event Handling — Submit, input, click, and scroll events across all pages
- DOM Manipulation — Dynamic validation states, strength meter updates, feedback messages

### 📱 Pages Included

#### 🏠 Home Page (`index.html`)
- Hero Section — Brand introduction with gradient background and CTA buttons
- Feature Cards (6) — Covering all task requirements with hover animations
- Implementation Steps — Timeline-style breakdown of development process
- Stats Bar — Project statistics (3 pages, 12+ rules, 100% responsive, 6 animations)
- CTA Banner — Teal gradient section with navigation buttons
- Reusable Navbar — Present on all pages with active state indicators
- Reusable Footer — Consistent across all pages with navigation links

#### 🔐 Login Page (`login.html`)
- Email Field — With envelope icon and format validation
- Password Field — With lock icon, show/hide toggle, and length validation
- Remember Me Checkbox — Styled form check
- Forgot Password Link — Styled inline link
- Social Login Buttons — Google & GitHub (decorative)
- Success Modal — Green checkmark animation with user email display
- Dashboard Redirect — "Go to Dashboard" button navigates to Home page

#### 📝 Registration Page (`register.html`)
- Full Name Field — With person icon and minimum length validation
- Username Field — With @ prefix and AJAX availability check
- Email Field — With envelope icon and format validation
- Password Field — With key icon, show/hide toggle, and strength meter
- Confirm Password Field — With real-time match indicator
- Terms Checkbox — Required agreement with styled links
- Success Modal — Green checkmark animation with dashboard redirect

### 🔧 Bootstrap 5 Components Used
- Grid System — `container`, `row`, `col-*` with responsive breakpoints
- Navbar — Responsive with `navbar-toggler` and collapse
- Cards — Feature cards, auth cards with custom styling
- Modals — Success confirmation dialogs with animations
- Forms — Input groups, validation states (`is-valid`, `is-invalid`), form checks
- Buttons — Multiple variants with gradient backgrounds and hover effects
- Responsive Utilities — `d-none`, `d-md-block`, responsive spacing
- Spinners — Loading state on submit buttons