Here is a ready-to-use `README.md` for your **Dynamically Generated Content with JavaScript (Random Number Generator)** project. You can copy and paste this directly into your GitHub repository.

```markdown
# Dynamically Generated Content with JavaScript (Random Number Generator)

A lightweight, interactive web page built with **HTML5**, **CSS3**, and **vanilla JavaScript** that demonstrates **Document Object Model (DOM)** manipulation. Users can generate random numbers between 1 and 100 and dynamically add or remove list items on the page without reloading.

---

## Features

- **Random Number Generator (`generateRandomNumber`)**: Clicking **Generate Random Number** computes a random integer from `1` to `100` using `Math.random()` and `Math.floor()`, clears the previous output, creates a new `<p>` element, and displays it inside `#numberDisplay`.
- **Add List Item (`addItem`)**: Dynamically creates a new `<li>` element labeled sequentially (`Item 1`, `Item 2`, ...) and appends it to `#itemList`.
- **Remove Last Item (`removeItem`)**: Checks whether `#itemList` has any child elements and removes the last item (`lastElementChild`) using `removeChild()`.
- **Clean, Centered UI**: Styled with custom CSS featuring a coral header, rounded action buttons with hover transitions, and bold display typography for the generated number.
- **Zero-Build Setup**: Pure front-end project with no external libraries or build tools required.

---

## Tech Stack

- **HTML5** – Semantic layout (`<header>`, `<main>`, `<footer>`, `<button>`, `<ul>`)
- **CSS3** – Layout, spacing, colors, and button hover styling (`styles.css`)
- **JavaScript (DOM API)** – Element creation, content updates, and removal (`script.js`)

---

## Project Structure

```text
random-number-generator/
├── index.html   # Main webpage structure and button controls
├── styles.css   # Page, button, and display styling
├── script.js    # DOM manipulation logic for numbers and list items
└── README.md    # Project documentation

```

---

## How It Works

1. **Generate Random Number**:
* Computes `Math.floor(Math.random() * 100) + 1`.
* Clears `#numberDisplay.innerHTML`, creates a `<p>` element with the result, and appends it.


2. **Add Item**:
* Counts existing items via `itemList.children.length`, creates a new `<li>`, and appends it to `#itemList`.


3. **Remove Last Item**:
* If `itemList.children.length > 0`, removes `itemList.lastElementChild` from `#itemList`.



---

## Getting Started

1. **Clone the repository**
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>

```


2. **Ensure consistent filenames**
* Make sure the files are saved in lowercase as `index.html`, `styles.css`, and `script.js` so links resolve properly on case-sensitive systems like GitHub Pages.


3. **Open in browser**
* Double-click `index.html`, or
* Use the **Live Server** extension in VS Code to preview changes live.



---

## Notes on Current Implementation

* **CSS Reset**: In `styles.css`, change the `- {` selector at the top to `* {` so the universal reset applies across all elements.
* **Footer Link Scope**: The `a, footer` rule applies a dark background to all anchor tags. If you add links elsewhere later, scope it to `footer, footer a`.
* **List Styling**: Adding spacing between buttons and removing default bullet alignment or styling `#itemList li` as centered cards will make the list cleaner visually.

---

## License

This project is open for educational and personal use.

© 2026 [Tuts Raja](https://www.tutsraja.com/) Random Number Generator

```

*(Remember to replace `<your-username>` and `<your-repo-name>` with your actual GitHub repository details.)*

<FollowUp label="Want me to clean up the CSS reset and add modern styling to the dynamically generated list items?" query="Update my Random Number Generator HTML, CSS, and JavaScript to fix the CSS reset, scope the footer link styles, and style the buttons and dynamic list items cleanly."/>

```
