# CateringHub

A web app prototype where people can find and book caterers for weddings, corporate events, birthdays and other functions in the Durban area.

**Author:** Aziwe

## Features
- Sign up and log in as a **client** (hiring a caterer) or a **caterer**
- Browse caterers with search, event-type filter, minimum-rating filter and sorting (top rated / lowest price)
- 5-star ratings and written reviews, with averages that update when a new review is added
- Clients send booking requests (event type, date, guests, notes) and track them under **My bookings**
- Caterers create a listing and accept or decline booking requests from their **Dashboard**
- Responsive layout with a working hamburger menu on screens under 720px

## Tech used
- HTML, CSS and vanilla JavaScript in a single file (`index.html`)
- Browser `localStorage` for data (users, listings, bookings, reviews)
- Passwords are hashed with SHA-256 (Web Crypto API) before being stored
- A hash-based router (`#home`, `#login`, `#bookings` ...) so it works as a single page

## How to run
1. Download `index.html`
2. Double-click it, or open the folder in VS Code and use the **Live Server** extension

## How it was built
I designed the system (users, caterers, bookings, reviews and the pages needed), then built it in stages: the layout and caterer browsing first, then sign-up/login, bookings, the caterer dashboard, and finally the hamburger menu and star ratings. I used Claude (an AI assistant) to help write and debug the code, and I tested each feature in the browser.

## Limitations
This is a front-end prototype. All data is saved in the browser on one computer, so accounts and bookings are not shared between users, and the login is not real security.

## Planned next steps
- Back end with Java (Servlets/JSP) on Tomcat and a MySQL database, using BCrypt password hashing, so data is shared between users
- Caterer photos, menus and packages
