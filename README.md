---

# Movie Ticket Booking System

This is a complete, single-file web application that simulates a modern movie ticket booking experience. It's built with plain HTML, Tailwind CSS, and vanilla JavaScript, focusing on a clean UI and interactive functionality.

The application provides a multi-page feel, allowing users to browse a list of movies, select a movie, choose a showtime, and book specific seats from an interactive seat map.

---

## ✨ Features

* **Multi-Page Simulation:** A single HTML file that dynamically shows and hides "pages" for movie selection and seat booking.
* **Dynamic Movie Grid:** The homepage fetches movie data (posters, titles, prices) from a JavaScript object and renders a responsive grid of movie cards.
* **Showtime Selection:** Users can select from multiple available showtimes for each movie.
* **Interactive Seat Map:**
    * A visually appealing, 3D-perspective seat map with a "screen" at the front.
    * Seats are color-coded for **Available**, **Selected**, and **Occupied** states.
    * Users can click available seats to select or deselect them.
    * Occupied seats are non-interactive.
* **Real-Time Price Calculation:** The UI instantly updates the total number of selected seats and the total price.
* **Custom Modals:** Replaces browser alerts with custom-animated modals for:
    * Booking Confirmation
    * Sold-Out Showtimes (prevents booking if all seats are occupied)
    * Error handling (e.g., booking with no seats selected)
* **Session Persistence:** Uses `localStorage` to remember a user's selected seats for a specific showtime, even if they refresh the page (before booking).
* **Booking Logic:** When a booking is confirmed, the selected seats are marked as occupied for the current session, and the user's local selection is cleared.
* **Image Fallbacks:** Includes an `onerror` handler to display a clean placeholder if a movie poster fails to load.

---
## 🚀 Live Demo

This project is deployed using GitHub Pages. You can view the live site here:

**[https://Raghav-s-Projects.github.io/CineBook/](https://Raghav-s-Projects.github.io/CineBook/)**

*(**Important:** Replace `YourUsername` and `YourRepoName` with your actual GitHub username and the name of this repository!)*

---

## 🛠 Tech Stack

* **HTML5:** For the core structure and content.
* **Tailwind CSS:** Used via the CDN for all styling, layout, and responsiveness.
* **Vanilla JavaScript (ES6+):** For all application logic, including:
    * DOM manipulation
    * Event handling
    * Page navigation (showing/hiding divs)
    * Dynamic content rendering
    * State management (in-memory data and `localStorage`)

---

## ⚙️ How to Use

1.  **Open the file:** Simply open the `index.html` file in any modern web browser.
2.  **Browse Movies:** You will see the main "Now Showing" page with a grid of movies.
3.  **Select a Movie:** Click the "See Showtimes" button on any movie card to go to the booking page.
4.  **Choose a Showtime:** On the booking page, click on a desired showtime. The seat map will update automatically.
5.  **Select Seats:** Click on any of the available (gray) seats. They will turn blue to indicate selection. The total price will update at the bottom.
6.  **Book Now:** Once you are happy with your selection, click the "Book Now" button.
7.  **Confirmation:** A modal will appear confirming your booking. The seats you booked will now appear as "occupied" (light gray).

---

## 📂 Code Structure

All code is contained within the single `index.html` file.

* **`<head>`:** Includes the Tailwind CSS CDN, Google Fonts, and a `<style>` tag for custom CSS (primarily for the seat map and modal animations).
* **`<body>`:**
    * `<div id="app">`: The main container for the two "pages".
    * `<div id="page-movies">`: The movie selection grid.
    * `<div id="page-booking">`: The seat booking UI.
    * `<div id="modal">`: The HTML structure for the pop-up modal.
* **`<script>`:**
    * **`movieData (const)`:** An array of objects that acts as the database for movies, showtimes, and occupied seats.
    * **DOM Elements:** All necessary DOM elements are selected and stored in constants.
    * **App State:** Variables like `currentMovieIndex` and `currentShowtimeIndex` track the user's selections.
    * **Functions:**
        * `openModal()` / `closeModal()`: Control the visibility and animation of the custom modal.
        * `showPage()`: Handles the logic for switching between the movie and booking pages.
        * `updateSelectedCount()`: Calculates and displays the seat count and total price.
        * `saveSelectedSeats()`: Saves the current selection to `localStorage`.
        * `drawSeatMap()`: Dynamically generates the seat map HTML based on the selected showtime's occupied and locally selected seats.
        * `populateBookingPage()`: Populates the booking page with the correct movie title, price, and showtime buttons.
        * `populateMoviesPage()`: Renders the movie cards on the homepage.
    * **Event Listeners:** A set of event listeners at the bottom manage all user interactions (clicking movies, showtimes, seats, and buttons).
    * **Initialization:** The script finishes by populating the movies page and showing it by default.
