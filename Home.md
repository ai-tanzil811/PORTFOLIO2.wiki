
## 💡 Core Features

### 1. Animated Circuit Patterns

The header includes an SVG-based circuit pattern that animates continuously, creating a dynamic cyberpunk aesthetic. The animation uses several techniques:

- SVG paths with `stroke-dasharray` and `stroke-dashoffset` for line animations
- CSS keyframe animations for pulsing nodes
- Data flow animations that simulate information transfer

### 2. Interactive UI Elements

- **Custom cursor**: Follows mouse movement with scaling effects on interactive elements
- **Hover effects**: All interactive elements have custom hover states
- **Modals**: Tech stack and GitHub stats displayed in modal dialogs
- **Social media links**: Animated contact buttons with hover effects

### 3. Responsive Design

The portfolio is fully responsive with specific optimizations for:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (767px and below)

A mobile menu appears on smaller screens with a hamburger toggle.

### 4. GitHub Stats Integration

Live GitHub statistics are displayed through the GitHub Stats API, showing:
- Contribution metrics
- Language usage breakdown
- Repository information

## 🔧 Technical Implementation

### HTML Structure

The HTML is organized semantically with:
- `<header>` for the navigation and site header
- `<section>` for main content areas
- `<div>` with appropriate class names for component structure
- Modal dialogs for expandable content

### CSS Architecture

The CSS follows a component-based approach with:
- CSS variables for consistent theming
- Responsive breakpoints using media queries
- Animation definitions through `@keyframes`
- BEM-inspired naming conventions

### JavaScript Functionality

JavaScript handles:
- Interactive animations using GSAP
- Modal dialog functionality
- Custom cursor behavior
- Mobile menu toggle
- Parallax effects
- Window resize handling

## 🎨 Customization Guide

### Changing the Color Scheme

The site uses CSS variables for easy color customization:

```css
:root { 
  --cyber-green: #00E15C;          /* Primary accent color */
  --cyber-green-dark: #02863a;     /* Darker shade for depth */
  --cyber-green-light: #72F9A1;    /* Lighter shade for highlights */
  --cyber-green-glow: rgba(0, 225, 92, 0.7); /* Glow effect color */
}

To change to a different color scheme (e.g., cyberpunk red), modify these variables:

:root { 
  --cyber-green: #E10036;          /* Red accent */
  --cyber-green-dark: #86022A;     /* Darker red */
  --cyber-green-light: #F97289;    /* Light red */
  --cyber-green-glow: rgba(225, 0, 54, 0.7); /* Red glow */
}
Adding New Tech Stack Items
To add new technologies to your stack:

Locate the tech-grid section in index.html
Add a new cyber-chip span within the appropriate category:
<div class="cyber-panel">
  <h3>LANGUAGES</h3>
  <div class="tech-items">
    <!-- Existing chips -->
    <span class="cyber-chip">New Language</span>
  </div>
</div>

<div class="cyber-panel">
  <h3>LANGUAGES</h3>
  <div class="tech-items">
    <!-- Existing chips -->
    <span class="cyber-chip">New Language</span>
  </div>

Updating Profile Information
To update your personal info:

Edit the text in the controller-box-content section
Replace profile images in the banner-main-img section
Update social media links in the controller-icons-main section
✨ Animation System
Circuit Animation
The circuit animation system consists of:

Base Grid: Hexagonal pattern using SVG <pattern>
Lines: SVG paths with stroke-dasharray that animate using CSS
Nodes: Circular elements that pulse using CSS animations
Data Pulses: Elements that travel along paths to simulate data flow
Key Animation Definitions

</div>@keyframes line-dash {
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

📱 Responsive Design
Breakpoints
The site uses the following breakpoints:

1600px+: Full desktop experience
1200px - 1599px: Large screens with minor adjustments
992px - 1199px: Small desktop and tablet (landscape)
768px - 991px: Tablet (portrait)
480px - 767px: Mobile (landscape)
Under 480px: Mobile (portrait)
Mobile Menu
On screens smaller than 768px, the navigation transforms into a mobile menu with:

Hamburger toggle button
Full-screen overlay menu
Animated open/close transitions
Touch-friendly tap targets
⚡ Performance Optimization
Image Optimization
Use compressed images in modern formats (WebP when possible)
Properly size images for their display dimensions
Use lazy loading for off-screen images
CSS Optimization
Group media queries
Use shorthand properties
Optimize animation performance with GPU acceleration
Minimize nesting of selectors
JavaScript Optimization
Debounce resize event handlers
Use passive event listeners for scroll events
Minimize DOM manipulations
Leverage requestAnimationFrame for animations
🔍 Troubleshooting
Common Issues
SVG animations not working

Ensure your browser supports CSS animations
Check for CSS conflicts in custom implementations
Mobile menu not appearing

Verify the JavaScript is loading correctly
Check for console errors
GitHub stats not loading

GitHub API may have rate limits
Check network connectivity
Verify username is correct
Debugging Tips
Use browser developer tools to inspect elements
Check the console for JavaScript errors
Test with browser rendering visualizations enabled
🌐 Browser Compatibility
The portfolio has been tested and works on:

Chrome 80+
Firefox 75+
Safari 13+
Edge 80+
Opera 67+
Mobile browsers:

Chrome for Android
Safari for iOS 13+
<p align="center"> <b>Cyberpunk Portfolio</b><br> <i>Documentation maintained by <a href="https://github.com/ai-tanzil811">ai-tanzil811</a></i> </p> ```
This WIKI.md file provides comprehensive documentation for your cyberpunk portfolio website. It covers all aspects of the project from structure to implementation details, with helpful code examples and troubleshooting tips. The wiki maintains the cyberpunk aesthetic with appropriate emoji headers and formatting while providing valuable technical information for anyone who wants to understand or modify the codebase.