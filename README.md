# Frontend Mentor - Social links profile solution

This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).

## Table of contents

- [Overview](#overview)
- [My process](#my-process)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Links

- Solution URL: [GitHub repository](https://github.com/sojib-hasan04/social-links-profile)
- Live Site URL: [Netlify](https://zesty-cheesecake-d5c524.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- BEM-style class names
- Self-hosted Inter font (`@font-face`)

### What I learned

**1. Planning the HTML before writing CSS.**
I used `<main>` from the start (this fixed the accessibility warnings I got on my last project), an `<h1>` for the name, and a `<ul>` with `<a>` elements for the five links, because they are a real list of links. I chose `<a>` instead of `<button>` because the links take you to another page.

**2. Naming classes by purpose.**
I used BEM-style names like `card__avatar`, `card__heading`, `card__location`, `card__bio` and `card__link`, so each name says what the element does, not how it looks.

**3. Stating colors once.**
I put every color from the style guide, including the footer link color, into CSS variables in `:root` from the beginning.

**4. Hover and focus states.**
The links turn green on `:hover` and `:focus-visible`, so mouse and keyboard users both see which link is active. I first wrote the `:focus-visible` rule inside the `:hover` rule by mistake. It only worked after I wrote them side by side, separated by a comma.

**5. Why my card looked too narrow.**
Using the browser's Inspector, I found that `<main>` was shrinking to its content inside the Flexbox `body`, so the card's `width: 100%` was only 100% of a small box. Giving `main` its own `width: 100%` and `max-width` fixed it.

**6. Checking the design at the right size.**
I compared my page with the mobile design at exactly 375px using the browser's Responsive Design Mode. Comparing at other sizes made everything look different.

**7. Image size attributes.**
I found the avatar's natural size with `naturalWidth` and `naturalHeight` in the console and added `width` and `height` to the `<img>` to prevent layout shift. The size on screen is controlled by CSS.

**8. Making a link look like a button.**
An `<a>` is inline by default, so I used `display: block` and padding to make the whole button clickable.

**9. Self-hosting the font.**
I replaced the Google Fonts link with an `@font-face` rule that uses the font file from the `assets/fonts` folder.

**10. Git workflow.**
I created a new repository, added only the files I needed (not the `.idea` folder), committed, pushed to GitHub, and deployed with Netlify.

### Continued development

- Using `clamp()` for responsive font sizes
- Converting the font to `woff2` for faster loading
- Building and testing the desktop design (1440px) and screens down to 320px
- Learning to use the browser DevTools with more confidence

### AI Collaboration

I used Claude as a mentor. It gave me hints, explained why things behave the way they do, and helped me find mistakes, such as the nested hover rule and the `<main>` width problem. I wrote most of the HTML and CSS myself, but I also received some short code snippets (like the `@font-face` rule and the hover and focus rule) and I checked each one in the browser.

## Author

- GitHub - [@sojib-hasan04](https://github.com/sojib-hasan04)
- Frontend Mentor - [@sojib-hasan04](https://www.frontendmentor.io/profile/sojib-hasan04)