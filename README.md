# Task 8 - CSS Hamburger Menu

## About This Project
This is my eighth task. I built a hamburger menu using only CSS - no JavaScript! The menu appears when you click the hamburger icon on mobile.

## What I Learned

### Key Concepts
- **:focus pseudo-class** - Used to show menu when hamburger button is clicked
- **Sibling selector (+)** - To show mobile menu when hamburger is focused
- **Media queries** - Hide/show elements based on screen size
- **Position absolute** - To place mobile menu on right side

### How It Works
1. **Desktop (>768px)** - Normal menu visible, hamburger hidden
2. **Mobile (<768px)** - Hamburger visible, normal menu hidden
3. **Click hamburger** - Uses `:focus` to show the mobile menu
4. **Click anywhere else** - Menu disappears (focus lost)

### What Was Hard
- Understanding how to use `:focus` with sibling selector
- Making sure menu stays visible when clicking inside it
- Positioning the menu on the right side

## How It Meets Requirements

| Requirement | Implementation |
|-------------|----------------|
| Hamburger hidden by default | `display: none` on desktop |
| Hamburger visible on mobile | `display: block` in media query |
| Menu position absolute on right | `position: absolute; right: 40px` |
| Menu hidden by default | `display: none` |
| Show on click using CSS | `hamburger:focus + .mobile-menu` |
| No JavaScript used | Pure CSS solution |

## Time Spent
Started: 9:00 PM
Finished: 10:00 PM
Total: 1 hours

## Files
- index.html
- style.css
- README.md

## Live Link
https://renukanaidu365-boop.github.io/task8-hamburger-menu/