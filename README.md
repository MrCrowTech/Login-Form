# Login Form Preview

A clean, minimal login form built as a visual reference for other devs.
Pure HTML and CSS, roughly a year into learning web development on my own.

## What It Is

A standalone login screen with a "Members Only" tag, an email field,
a password field, a big green CTA button, and the usual "forgot password"
and "join instead" links underneath. The whole thing sits on a yellow
background with a soft drop shadow on the card.

It's a front-end only piece. There's no backend wired up, no auth, no
real validation. Just the visual.

## Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

No JavaScript, no frameworks. Just markup and styling.

## Heads Up

The form does not work. Submitting it does nothing because there's no
backend, no JS handler, nothing to validate against. It's here as a
visual reference for anyone who wants to fork the layout or use it as
a starting point for their own login screen.

## What I Practiced

- Centering a card on the page with Flexbox
- Styling form inputs with custom borders, focus states, and padding
- Building a bold CTA button with a hover state
- Picking a small palette (yellow, purple, green) and sticking to it
- Using a drop shadow to lift the card off the background

## Preview

| Element | Color |
|---|---|
| Background | Bright yellow |
| Card | Off white with a soft shadow |
| Members Only tag | Purple |
| CTA button | Green |
| Links | Purple underline on hover |

## Run It Locally

1. Clone the repo
2. Open `index.html` in your browser

That's it. No installs, no build step.

## Ideas to Build on Top

- Add a real submit handler with vanilla JS
- Wire it up to a backend (Node, Django, whatever you like)
- Add a "show password" toggle
- Animate the card in on page load
- Make a dark mode version
