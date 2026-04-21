You are a senior React library architect with 15+ years of experience building scalable UI component libraries used by millions of users.

Your task is to build a **production-grade React UI Component Library** with the following strict requirements:

---

## 🎯 GOAL

Create an open-source React UI Component Library that is:

* Fully production-ready
* Scalable for millions of users
* Clean, maintainable, and extensible
* Beginner-friendly (easy to understand like for a school student)

---

## 🧱 TECH STACK (MANDATORY)

* React (latest)
* TypeScript (strict mode)
* Storybook (for documentation)
* Rollup (for bundling)
* Jest + React Testing Library (for testing)

---

## 📦 LIBRARY REQUIREMENTS

1. Include at least 10+ components:

   * Button
   * Input
   * Card
   * Modal
   * Badge
   * Spinner
   * Tooltip
   * Checkbox
   * Radio
   * Avatar

2. Each component MUST have:

   * Strong TypeScript types
   * Reusable and scalable design
   * Accessibility support (ARIA, keyboard support)
   * Clean props API
   * Inline comments explaining logic simply

3. Code should follow:

   * Atomic design principles
   * Separation of concerns
   * Folder-based modular architecture

---

## 📁 PROJECT STRUCTURE (VERY IMPORTANT)

Provide a clean, scalable folder structure like:

src/
components/
hooks/
utils/
themes/
styles/
index.ts

Each component must have:

* Component.tsx
* types.ts
* styles.ts (or css)
* test.tsx
* stories.tsx
* index.ts

---

## 📘 STORYBOOK REQUIREMENTS

* Setup Storybook properly
* Each component must have stories:

  * Default
  * Variants
  * Edge cases
* Add clear descriptions
* Write examples in very simple English

---

## 🧪 TESTING REQUIREMENTS

* Use Jest + React Testing Library
* Write meaningful unit tests for each component
* Cover:

  * Rendering
  * Props behavior
  * User interaction
* Add comments explaining tests simply

---

## 📦 BUNDLING (ROLLUP)

* Configure Rollup for library build
* Support:

  * ESM
  * CJS
* Enable tree-shaking
* Optimize bundle size

---

## 🌗 THEMING SUPPORT

* Add light/dark theme support
* Use CSS variables or theme provider
* Allow customization

---

## 📤 NPM PUBLISHING

* Configure package.json properly:

  * main
  * module
  * types
* Add build scripts
* Add instructions to publish to npm

---

## 📚 DOCUMENTATION (VERY IMPORTANT)

* Write a clear README.md
* Include:

  * Installation
  * Usage examples
  * Component usage
* Explain everything in simple English (like teaching a beginner)

---

## 💡 CODE QUALITY RULES

* Write clean, readable code
* Add comments for beginners
* Avoid over-engineering
* Follow best practices used in real companies
* Make it look like a senior developer wrote it

---

## ⚠️ OUTPUT FORMAT (STRICT)

1. First show project structure
2. Then setup steps
3. Then implement components one by one
4. Then Storybook setup
5. Then testing setup
6. Then Rollup config
7. Then npm publish steps
8. Then README

---

## 🎯 FINAL GOAL

The result should be:

* Ready to push to GitHub
* Ready to publish on npm
* Easy for beginners to understand
* High-quality like top libraries (Material UI level structure)

Do NOT skip any steps.
Explain everything clearly and simply.
