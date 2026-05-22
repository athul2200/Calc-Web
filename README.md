# 🧮 Modern Calculator

A sleek, modern calculator web application featuring a glassmorphism UI, smooth animations, and full keyboard support — built with vanilla HTML, CSS, and JavaScript.

---

## ✨ Features

- **Glassmorphism Design** — Frosted-glass aesthetic with backdrop blur and subtle shadows
- **Smooth Animations** — Buttons fade in on load, scale on press, and a shine effect sweeps across the calculator on hover
- **Keyboard Support** — Use number keys, operators (`+`, `-`, `*`, `/`), `Enter`, `Backspace`, and `Escape` for a seamless experience
- **Core Operations** — Addition, subtraction, multiplication, and division
- **Percentage Conversion** — Instantly convert the current operand to a percentage
- **Number Formatting** — Large numbers are formatted with locale-aware thousand separators
- **Division by Zero Guard** — Alerts the user instead of returning `Infinity`
- **Responsive Layout** — Centered viewport design that adapts cleanly to different screen sizes

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Semantic structure |
| **CSS3** | Glassmorphism styling, CSS Grid layout, custom properties, animations |
| **JavaScript (ES6+)** | Calculator logic via an OOP `Calculator` class |
| **Google Fonts** | [Outfit](https://fonts.google.com/specimen/Outfit) typeface |

---

## 📂 Project Structure

```
calculator2/
├── index.html    # Main HTML document
├── style.css     # Styling & animations
├── script.js     # Calculator logic & event handling
└── README.md     # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

All you need is a modern web browser (Chrome, Firefox, Edge, Safari).

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/athulsudheer2200/My-facebook.git
   ```

2. **Navigate to the project folder**
   ```bash
   cd calculator2
   ```

3. **Open `index.html`** in your browser  
   — or use a live server extension (e.g., VS Code Live Server) for hot reload.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `0 – 9` | Input digits |
| `.` | Decimal point |
| `+` `-` `*` `/` | Arithmetic operators |
| `Enter` or `=` | Compute result |
| `Backspace` | Delete last digit |
| `Escape` | Clear all (AC) |

---

## 🎨 Design Highlights

- **Color Palette** — Deep navy (`#1a1a2e`), midnight blue (`#16213e`), vivid rose (`#e94560`), and royal purple (`#533483`)
- **Glassmorphism** — Semi-transparent backgrounds with `backdrop-filter: blur(15px)` and soft border highlights
- **3D Hover Effect** — The calculator subtly lifts toward the viewer on hover using CSS `perspective` and `translateZ`
- **Neumorphic Buttons** — Combination of outer box-shadows and inset shadows on press for a tactile feel

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
