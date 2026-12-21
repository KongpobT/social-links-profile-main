# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Solution screenshot](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/KongpobT/social-links-profile-main)
- Live Site URL: [GitHub Pages](https://kongpobt.github.io/social-links-profile-main/)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- Relative CSS units (`rem`)
- Google Fonts ([Inter](https://fonts.google.com/specimen/Inter) - weights 400, 600, and 700)

### What I learned

In this challenge, I practiced transitioning from fixed pixel values to relative `rem` units for spacing, typography, and max-width constraints. I also practiced styling an unordered list (`<ul>`) into clean, full-width button-style links and using `margin-top: auto` / `margin-bottom: auto` inside a Flexbox `body` to keep the card centered while pushing the footer to the bottom.

```css
.links {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.links a {
  display: flex;
  justify-content: center;
  padding: 0.75rem 0.75rem;
  border-radius: 8px;
  background-color: hsl(0, 0%, 20%);
  text-decoration: none;
  color: hsl(0, 0%, 100%);
  font-size: 0.875rem;
  font-weight: 700;
}
