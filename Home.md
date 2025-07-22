# 💡 Core Features

## 1. Animated Circuit Patterns

The header includes an SVG-based circuit pattern that animates continuously, creating a dynamic cyberpunk aesthetic. The animation uses several techniques:

- SVG paths with `stroke-dasharray` and `stroke-dashoffset` for line animations  
- CSS keyframe animations for pulsing nodes  
- Data flow animations that simulate information transfer  

## 2. Interactive UI Elements

- **Custom cursor**: Follows mouse movement with scaling effects on interactive elements  
- **Hover effects**: All interactive elements have custom hover states  
- **Modals**: Tech stack and GitHub stats displayed in modal dialogs  
- **Social media links**: Animated contact buttons with hover effects  

## 3. Responsive Design

The portfolio is fully responsive with specific optimizations for:
- Desktop (1200px+)
- Tablet (768px – 1199px)
- Mobile (767px and below)

A mobile menu appears on smaller screens with a hamburger toggle.

## 4. GitHub Stats Integration

Live GitHub statistics are displayed through the GitHub Stats API, showing:
- Contribution metrics  
- Language usage breakdown  
- Repository information  

---

# 🔧 Technical Implementation

## HTML Structure

The HTML is organized semantically with:
- `<header>` for the navigation and site header  
- `<section>` for main content areas  
- `<div>` with appropriate class names for component structure  
- Modal dialogs for expandable content  

## CSS Architecture

The CSS follows a component-based approach with:
- CSS variables for consistent theming  
- Responsive breakpoints using media queries  
- Animation definitions through `@keyframes`  
- BEM-inspired naming conventions  

## JavaScript Functionality

JavaScript handles:
- Interactive animations using GSAP  
- Modal dialog functionality  
- Custom cursor behavior  
- Mobile menu toggle  
- Parallax effects  
- Window resize handling  

---

# 🎨 Customization Guide

## Changing the Color Scheme

The site uses CSS variables for easy color customization:

```css
:root {
  --cyber-green: #00E15C;          /* Primary accent color */
  --cyber-green-dark: #02863a;     /* Darker shade for depth */
  --cyber-green-light: #72F9A1;    /* Lighter shade for highlights */
  --cyber-green-glow: rgba(0, 225, 92, 0.7); /* Glow effect color */
}
```

To switch to a red cyberpunk scheme:

```css
:root {
  --cyber-green: #E10036;          
  --cyber-green-dark: #86022A;     
  --cyber-green-light: #F97289;    
  --cyber-green-glow: rgba(225, 0, 54, 0.7); 
}
```

## Adding New Tech Stack Items

To add new technologies to your stack:

1. Locate the `tech-grid` section in `index.html`  
2. Add a new `.cyber-chip` inside the appropriate category panel:

```html
<div class="cyber-panel">
  <h3>LANGUAGES</h3>
  <div class="tech-items">
    <!-- Existing chips -->
    <span class="cyber-chip">New Language</span>
  </div>
</div>
```

## Updating Profile Information

- Edit text in the `.controller-box-content` section  
- Replace profile images in `.banner-main-img`  
- Update links in `.controller-icons-main`  

---

# ✨ Animation System

## Circuit Animation

The system consists of:

- **Base Grid**: Hexagonal SVG pattern  
- **Lines**: Animated with `stroke-dasharray`  
- **Nodes**: Pulse using CSS animations  
- **Data Pulses**: Simulated with traveling elements  

### Key CSS Animations

```css
@keyframes line-dash {
  from { stroke-dashoffset: 0; }
  to { stroke-dashoffset: 500; }
}

@keyframes node-pulse {
  0%, 100% { opacity: 0.3; r: 6; }
  50% { opacity: 0.7; r: 8; }
}

@keyframes data-travel {
  0% { opacity: 0; r: 2; }
  20% { opacity: 1; r: 4; }
  80% { opacity: 1; r: 4; }
  100% { opacity: 0; r: 2; transform: translateX(800px); }
}
```

---

# 📱 Responsive Design

## Breakpoints

- **1600px+**: Full desktop experience  
- **1200px – 1599px**: Large screens  
- **992px – 1199px**: Small desktop / tablets  
- **768px – 991px**: Portrait tablets  
- **480px – 767px**: Landscape mobile  
- **<480px**: Portrait mobile  

## Mobile Menu

For screens under 768px:

- Hamburger toggle  
- Fullscreen overlay menu  
- Animated transitions  
- Touch-optimized tap targets  

---

# ⚡ Performance Optimization

## Image Optimization

- Use compressed modern formats (WebP)
- Properly size images
- Lazy load off-screen images

## CSS Optimization

- Group media queries  
- Use shorthand properties  
- Use GPU-accelerated animations  
- Limit selector nesting  

## JavaScript Optimization

- Debounce `resize` handlers  
- Use `passive` listeners for scroll  
- Minimize DOM manipulations  
- Use `requestAnimationFrame` for animations  

---

# 🔍 Troubleshooting

## Common Issues & Fixes

### ❌ SVG Animations Not Working
- Ensure browser supports CSS animations  
- Look for CSS conflicts  

### ❌ Mobile Menu Missing
- Confirm JavaScript is loading  
- Check browser console  

### ❌ GitHub Stats Not Loading
- GitHub API might be rate-limited  
- Ensure proper network and username  

## Debugging Tips

- Use browser developer tools  
- Inspect console logs  
- Enable rendering visualizations  

---

# 🌐 Browser Compatibility

Tested on:

- Chrome 80+  
- Firefox 75+  
- Safari 13+  
- Edge 80+  
- Opera 67+  

Mobile:

- Chrome for Android  
- Safari for iOS 13+  

---

<p align="center"><b>Cyberpunk Portfolio</b><br><i>Documentation maintained by <a href="https://github.com/ai-tanzil811">ai-tanzil811</a></i></p>