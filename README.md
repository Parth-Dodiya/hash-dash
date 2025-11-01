# Hash Dash 🚀

A simple, fast-paced typing game that is played entirely in your browser's URL address bar!

**Play it live here:** [https://parth-dodiya.github.io/hash-dash/](https://parth-dodiya.github.io/hash-dash/)

---

### How to Play

1.  Press the **Start Game** button to begin.
2.  Look at your browser's URL bar. A "conveyer belt" of letters will start scrolling from right to left (after the `#`).
3.  Your goal is to type the **left-most letter** on the belt before it scrolls off the screen.
4.  Each letter you destroy earns you 10 points.
5.  If a letter reaches the far-left end... **GAME OVER!**

---

### ⚠️ Browser History Warning

This game works by rapidly updating the URL hash (`location.hash`) many times per second. This will **flood your browser's history**.

It is **highly recommended** to play this game in an **Incognito** or **Private** window to avoid spoiling your history.

---

### About This Project

This game is a fun experiment built with vanilla HTML, CSS, and JavaScript—no libraries or frameworks! It's based on the concept of [animating URLs with JavaScript and emojis](https://matthew.rayfield.world/articles/animating-urls-with-javascript-and-emojis) and idea of [Chicken Invaders
Emoji Edition](https://arnaud.at/emoji).

* **Game State:** The "conveyer belt" is a simple JavaScript array.
* **Animation:** A `setTimeout` loop updates the array and `location.hash` on a set interval.
* **Scoring:** Your personal high score is saved in your browser's `localStorage`.