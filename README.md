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
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot](./screenshot.jpeg)

### Links

- Solution URL: [Add solution URL here](https://www.frontendmentor.io/solutions/social-links-profile-hnXPuq8XHU)
- Live Site URL: [Add live site URL here](https://findmakram.github.io/social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

One of the most important concepts i've learned during this challenge is the proper use and application of Semantic HTML. Another concept I was able to get more practice at is applying the css box model and using flexbox best practices.

Code snippets, see below:

```html
   <main>
      <section class="card">
        <article class="profile">
          <img src="./assets/images/avatar-makram.JPG" alt="Makram Ibrahim" class="avatar">
          <h1 class="name">Makram Ibrahim</h1>
          <p class="location">Salt Lake City, Utah, United States</p>
          <p class="bio">"Front-end developer and avid learner."</p>
        </article>
        <article class="social-links">
          <a class="social-link" href="https://github.com/findmakram" target="_blank">GitHub</a>
          <a class="social-link" href="https://www.frontendmentor.io/profile/pharaohmak" target="_blank">Frontend Mentor</a>
          <a class="social-link" href="https://www.linkedin.com/in/mak-ibrahim" target="_blank">LinkedIn</a>
          <a class="social-link" href="https://findmak.com" target="_blank">Portfolio</a>
          <a class="social-link" href="https://www.instagram.com/findmakram" target="_blank">Instagram</a>
        </article>
      </section>
    </main>
```

```css
  div {
    height: 100%;
    display: flex;  
    flex-direction: column;
    justify-content: center;
    align-items: center;
  }

```

```css
  body {
    background-color: hsl(0, 0%, 8%);
    font-family: 'Inter', sans-serif;
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    height: 100vh;
  }
```

### Continued development

For my continued education after completing this project is plan on continuing my mastery in css best practices, writing better documentations with markdown, and building websites using semantic HTML elements.

## Author

- Website - [Portfolio](https://www.findmak.com)
- Frontend Mentor - [@pharaohmak](https://www.frontendmentor.io/profile/pharaohmak)
- LinkedIn - [@Makram Ibrahim](www.linkedin.com/in/mak-ibrahim)
