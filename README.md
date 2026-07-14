# 🟢 Glass Sidebar — Icon-only Collapsible Navigation

A dark glassmorphism sidebar with an icon-only collapsed state that expands into a full labeled nav on click. Built with pure HTML, CSS, and JavaScript — no frameworks, no libraries.

![Made with HTML CSS JS](https://img.shields.io/badge/Made%20with-HTML%20%7C%20CSS%20%7C%20JS-c8ff00?style=flat-square)

---

## ✨ Features

- Icon-only sidebar that expands to reveal labels on toggle click
- Smooth width + fade transitions (pure CSS, no JS animation libraries)
- Glassmorphism panel with backdrop blur, floating over a full-screen background image
- Active-state indicator with lime green highlight + accent bar
- Hover tooltips for nav items in the collapsed state
- Fully responsive layout

## 🛠️ Built With

- HTML5
- CSS3 (Flexbox, backdrop-filter, custom properties)
- Vanilla JavaScript (DOM events, classList toggling)

## 📁 File Structure

```
├── index.html    → markup
├── style.css     → styling + animations
└── script.js     → toggle + active state logic
```

## 🚀 Usage

1. Clone or download this repo
2. Open `index.html` in your browser — that's it, no build step needed
3. Swap the background image URL in `style.css` (`.scene` class) with your own

## 🎨 Customization

Change the accent color, sidebar width, or background image via the CSS custom properties at the top of `style.css`:

```css
:root{
  --lime: #c8ff00;
  --sidebar-w: 84px;
}
```

## 📸 Preview

Part of the **Storymint UI Series** — follow along for more component breakdowns.

---

### 🔗 Connect

**Instagram:** [@storymint.studio](https://instagram.com/storymint.studio)
**GitHub:** [@storymint-shivani](https://github.com/storymint-shivani)

*First draft generated with Claude AI, customized and crafted by Storymint Studio.*
