# FlowApp - Landing Page

A modern, animated landing page for FlowApp—an AI-powered workflow automation platform. Built with HTML, Tailwind CSS (CDN), and vanilla JavaScript.

## 📁 Project Structure

```
FlowApp/
├── index.html       # Main HTML file with all sections
├── style.css        # Custom animations and styling
├── script.js        # JavaScript for interactivity
└── README.md        # This file
```

## 🚀 Features

### Navigation Section
- **Glassmorphism Navbar**: Fixed navigation with backdrop blur effect
- **Logo & Branding**: Gradient icon and text
- **Responsive Menu**: Desktop navigation + mobile hamburger menu
- **Glowing CTA Button**: "Get Started" button with hover effects

### Hero Section
- **Animated Background**: Floating gradient orbs with staggered animations
- **Dynamic Headline**: Slide-up animation with gradient text
- **Supporting Text**: Descriptive paragraph with animation delays
- **CTA Buttons**: Gradient buttons with hover and scale effects
- **Dashboard Preview**: Glass-effect card with floating stat cards
- **Scroll Indicator**: Animated bounce arrow at bottom

### Features Section
- **Bento Grid Layout**: Responsive 3-column grid layout
- **Feature Cards**: 
  - 1 Large card (AI-Powered Automation)
  - 5 Smaller cards with emojis and descriptions
- **Hover Effects**: Border color changes and interactive transitions
- **Gradient Backgrounds**: Subtle gradient styling on each card

### Testimonials Section
- **Section Heading**: Clear title and subtitle
- **Glassmorphism Cards**: 3 testimonial cards with backdrop blur
- **Star Ratings**: 5-star display for each review
- **User Info**: Avatar circles, names, and designations
- **Visual Depth**: Middle card offset for layered appearance
- **Hover Animation**: Scale effect on card hover

### CTA Section
- **Animated Gradient Background**: Gradient overlay with floating orbs
- **Compelling Heading**: "Ready to transform your workflow?"
- **Supporting Text**: Brief call-to-action message
- **Action Buttons**: Two CTA buttons for different user intents
- **Support Text**: "No credit card required" trust builder

### Footer
- **Multi-Column Layout**: Product, Company, Legal sections
- **Brand Section**: Logo and company description
- **Social Links**: Placeholder social media icons
- **Copyright**: © 2026 FlowApp footer text
- **Dark Theme**: Subtle borders and hover transitions

## 🎨 Custom Animations

### CSS Animations
- **`slide-up`**: Text/elements fade in and slide up
- **`scale-in`**: Elements fade and scale from center
- **`float`**: Smooth floating motion (6s duration)
- **`glow`**: Pulsing glow effect on elements
- **`gradient-shift`**: Animated gradient background shift

### Animation Classes
```css
.animate-slide-up    /* Slide and fade in animation */
.animate-scale-in    /* Scale in from center */
.animate-float       /* Floating motion */
.animate-glow        /* Pulsing glow effect */
```

### Staggered Animation Delays
Animations use inline `style="animation-delay: Xs;"` to create staggered effects:
- 0s - First element
- 0.1s - Second element
- 0.2s - Third element
- And so on...

## 📱 Responsive Design

- **Mobile First**: Optimized for small screens
- **Breakpoint**: Tailwind's `md:` breakpoint (768px) for tablet/desktop
- **Mobile Menu**: Hamburger icon on mobile, full nav on desktop
- **Flexible Grid**: Bento grid adapts from 1 column (mobile) to 3 columns (desktop)
- **Scaled Typography**: Responsive text sizes with Tailwind

## 🛠️ How to Use

### 1. Open in Browser
Simply open `index.html` in any modern web browser:
```
Double-click index.html
```
Or open via VS Code Live Server extension.

### 2. Tailwind CSS
The project uses Tailwind CSS via CDN—no build process needed!
```html
<script src="https://cdn.tailwindcss.com"></script>
```

### 3. Customization

**Change Colors**:
- Replace color names in HTML (e.g., `from-blue-500` → `from-green-500`)

**Modify Text**:
- Edit headings, paragraphs, and button labels in `index.html`

**Adjust Animations**:
- Edit keyframes in `style.css`
- Modify animation delays in HTML inline styles

**Add More Sections**:
- Copy a section block and modify the content
- Add new IDs for navigation links

## 🔧 JavaScript Functions

### `toggleMobileMenu()`
Toggles the mobile menu visibility on hamburger click.

### Event Listeners
- **Mobile Menu Links**: Auto-closes menu when a link is clicked
- **Smooth Scroll**: Navbar offset for fixed navbar
- **Navbar Scroll Effect**: Adds shadow on scroll
- **Button Hover**: Scale animation on all buttons
- **Intersection Observer**: Triggers animations when elements come into view

## 💡 Learning Notes

This project demonstrates:
1. **Glassmorphism Design**: Modern UI with backdrop blur effects
2. **CSS Animations**: Custom keyframes and animation properties
3. **Responsive Grid**: Tailwind's responsive utilities
4. **Vanilla JavaScript**: DOM manipulation without frameworks
5. **Gradient Effects**: Tailwind gradient utilities
6. **Z-index Layering**: Proper stacking context for overlays
7. **Mobile Menu Pattern**: Common responsive navigation pattern

## 🚀 Performance Tips

1. **CSS Animations**: GPU-accelerated using `transform` and `opacity`
2. **Backdrop Blur**: Use sparingly on lower-end devices
3. **Intersection Observer**: Lazy triggers animations only when visible
4. **CDN**: Tailwind CSS loads from CDN (no build needed)

## 🎯 Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid and Flexbox support required
- Backdrop blur: Chrome 76+, Safari 9+, Firefox 103+

## 📝 Learner Tips

1. **Understand the Flow**: Read through `index.html` section by section
2. **Tweak Animations**: Change animation durations and delays in `style.css`
3. **Experiment with Colors**: Try different Tailwind color utilities
4. **Check Responsive**: Resize browser window or use DevTools device emulation
5. **Inspect Elements**: Use browser DevTools to understand the structure

## 📚 Resources

- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [CSS Animations MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations)
- [Glassmorphism Design](https://glassmorphism.com/)

---

**Built as an educational project to demonstrate modern web design techniques.**
# Supreethraj_Task25
