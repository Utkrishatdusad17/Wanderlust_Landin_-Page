# Wanderlust — Responsive Travel Landing Page

A one-page travel and tourism website built with HTML, CSS and vanilla JavaScript. The layout adapts to mobile phones, tablets and desktop screens.

## Features
- Responsive mobile and desktop layouts
- Mobile navigation menu
- Real travel destination descriptions
- Destination photos with responsive sizing
- About, destinations and contact sections
- Email and phone contact links
- Designed to avoid horizontal overflow at a 375px viewport

## Technologies
HTML5, CSS3 (Grid, Flexbox and media queries), Vanilla JavaScript.

## Project files
- `index.html` — page structure and content
- `style.css` — design and responsive breakpoints
- `script.js` — mobile menu and footer year

## How to run
1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the Live Server extension.

## Responsive testing
In Chrome, open Developer Tools, enable the device toolbar, and set the viewport width to `375px`. Check all sections for overflow. You can also run this in the browser console:

```js
document.documentElement.scrollWidth <= document.documentElement.clientWidth
```

The result should be `true`.

## External assets
Photos are loaded from Unsplash and fonts from Google Fonts, so an internet connection is required for those assets.

## Contact
Email: utkrishatdusad@gmail.com  
Phone: +91 92948 52862

## Project note
This is a front-end student project. It does not include a booking system, payment flow, database or backend.
