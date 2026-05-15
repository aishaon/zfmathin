# SPEC.md - Professional Civil Engineer & Architecture Portfolio Website

## 1. Project Overview

**Project Name:** ZF Mathin - Civil Engineer & Architectural Designer Portfolio
**Project Type:** Premium portfolio website
**Core Functionality:** Showcase architectural/engineering portfolio, generate client leads, display 2D/3D visualization capabilities
**Target Users:** Potential clients, architecture firms, construction companies, individuals seeking design services

---

## 2. UI/UX Specification

### Layout Structure

**Page Sections (Home):**
1. Navigation Header (fixed, transparent → solid on scroll)
2. Hero Section (full viewport)
3. About Preview Section
4. Services Section
5. Software Skills Section
6. Featured Projects Section
7. Why Choose Us Section
8. Testimonials Section
9. Contact CTA Section
10. Footer

**Responsive Breakpoints:**
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: 1024px - 1440px
- Large Desktop: > 1440px

### Visual Design

**Color Palette:**
- Primary: `#0A0A0A` (Deep Black)
- Secondary: `#1A1A1A` (Dark Gray)
- Accent: `#D4A853` (Premium Gold)
- Accent Secondary: `#E8B84A` (Light Gold)
- Text Primary: `#FFFFFF` (White)
- Text Secondary: `#A0A0A0` (Gray)
- Background: `#0A0A0A` (Black)
- Card Background: `#141414` (Dark Card)
- Border: `#2A2A2A` (Subtle Border)

**Typography:**
- Headings: Poppins (700, 600)
- Body: Poppins (400, 500)
- Bengali: Hind Siliguri
- Hero Heading: 72px (desktop), 42px (mobile)
- Section Title: 48px (desktop), 32px (mobile)
- Body: 16px
- Small: 14px

**Spacing System:**
- Section Padding: 120px vertical (desktop), 80px (mobile)
- Container Max Width: 1400px
- Grid Gap: 32px
- Card Padding: 32px

**Visual Effects:**
- Glassmorphism: `backdrop-filter: blur(20px); background: rgba(20,20,20,0.8)`
- Box Shadow: `0 20px 60px rgba(0,0,0,0.5)`
- Gold Glow: `0 0 40px rgba(212,168,83,0.3)`
- Border: 1px solid rgba(255,255,255,0.1)

### Components

**Navigation:**
- Logo (left)
- Menu items (center/right)
- CTA button (right)
- Mobile: Hamburger menu with slide-in drawer
- States: transparent (top), solid (scrolled)

**Hero Section:**
- Full viewport background image
- Dark gradient overlay (70% opacity)
- Animated text reveal
- Two CTA buttons with hover effects

**Service Cards:**
- Dark card with subtle border
- Icon (gold accent)
- Title
- Description
- Hover: lift + gold border glow

**Project Cards:**
- Large thumbnail
- Overlay on hover with project info
- Category badge
- Smooth zoom effect on hover

**Skill Bars:**
- Animated fill on scroll
- Percentage display
- Tool name

**Testimonial Cards:**
- Quote icon
- Client photo
- Review text
- Rating stars
- Client name & company

---

## 3. Functionality Specification

### Core Features

**Navigation:**
- Smooth scroll to sections
- Active state highlighting
- Mobile menu toggle
- Sticky header with blur effect

**Hero Animation:**
- Text fade-in from bottom
- Staggered delay for elements
- Button scale animation

**Project Filtering:**
- Category tabs (All, Residential, Commercial, Factory, Interior, Exterior, 3D)
- Animated filter transitions

**Testimonial Slider:**
- Auto-play with pause on hover
- Navigation dots
- Touch/swipe support

**Contact Form:**
- Client-side validation
- Success/error feedback
- WhatsApp click-to-chat integration

**Animations:**
- Intersection Observer for scroll animations
- Fade-up on element entry
- Parallax on hero background
- Counter animation for numbers

### User Interactions

- Hover effects on all interactive elements
- Smooth scrolling
- Lightbox for gallery images
- Form validation feedback

---

## 4. Pages Structure

### index.html (Home)
- Full homepage with all sections

### about.html
- Professional biography
- Education timeline
- Skills grid
- Software expertise

### services.html
- Detailed service cards
- Feature lists

### projects.html
- Filterable masonry grid
- Project detail modals

### gallery.html
- Image grid with lightbox
- Category filter

### blog.html
- Blog post grid
- Article layout

### contact.html
- Contact form
- Map placeholder
- Contact info cards

### consultation.html
- Detailed inquiry form
- Project specifications

---

## 5. Acceptance Criteria

1. ✅ Website loads without errors
2. ✅ All sections render correctly
3. ✅ Navigation works on all devices
4. ✅ Animations are smooth (60fps)
5. ✅ Forms have validation
6. ✅ All images load properly
7. ✅ Mobile responsive (no horizontal scroll)
8. ✅ Colors match specification exactly
9. ✅ Typography matches specification
10. ✅ All external resources (fonts, icons) load

---

## 6. Technical Implementation

**Files Structure:**
```
├── index.html
├── about.html
├── services.html
├── projects.html
├── gallery.html
├── blog.html
├── contact.html
├── consultation.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
└── images/
    └── (placeholder images)
```

**External Libraries (CDN):**
- Tailwind CSS 3.x
- GSAP 3.x (animations)
- Swiper (testimonials)
- Remix Icon
- Google Fonts (Poppins, Hind Siliguri)

**Images (Unsplash placeholders):**
- Architecture: modern buildings, interiors, 3D renders
- Use specific architectural categories