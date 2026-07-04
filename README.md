# 🎵 Music Instrument Filter

A simple JavaScript application that allows users to filter musical instruments by category using a dropdown menu. The project dynamically updates the displayed instrument cards based on the selected instrument family.

## 📌 Features

- Display musical instrument cards dynamically
- Filter instruments by category:
  - All
  - Woodwinds
  - Brass
  - Percussion
- Update the page instantly when a new category is selected
- Built using vanilla JavaScript with no external libraries

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

## 📂 Project Structure

```
music-instrument-filter/
│── index.html
│── styles.css
│── script.js
└── README.md
```

## 🚀 How It Works

1. Instrument data is stored in an array of objects.
2. The user selects a category from the dropdown menu.
3. A `change` event listener detects the selected option.
4. The `instrumentCards()` function filters the array based on the selected category.
5. The filtered instruments are converted into HTML using the `map()` method.
6. The HTML strings are combined using `join("")`.
7. The resulting HTML is inserted into the page using `innerHTML`.

## 📖 JavaScript Concepts Practiced

- Arrays
- Objects
- Arrow Functions
- Conditional (Ternary) Operator
- Destructuring
- `filter()`
- `map()`
- `join()`
- DOM Manipulation
- Event Listeners
- Template Literals
- `innerHTML`

## 💻 Example Instrument Object

```javascript
{
  category: "woodwinds",
  instrument: "Flute",
  price: 500
}
```

## ▶️ Running the Project

1. Clone this repository.

```bash
git clone https://github.com/your-username/music-instrument-filter.git
```

2. Open the project folder.

3. Launch `index.html` in your browser.

4. Select a category from the dropdown menu to filter the instruments.

## 📚 What I Learned

Through this project, I learned how to:

- Store related data using arrays of objects.
- Filter data with the `filter()` method.
- Generate HTML dynamically using `map()`.
- Convert arrays into HTML strings with `join("")`.
- Listen for user interactions using the `change` event.
- Update webpage content dynamically with `innerHTML`.
- Build interactive user interfaces using JavaScript.

## 🎯 Future Improvements

- Add a search bar for instrument names.
- Sort instruments by price.
- Add instrument images.
- Add animations when filtering.
- Display the total number of filtered instruments.

## 👨‍💻 Author

**Collins Mwangi**

Software Engineering Graduate passionate about building web applications and continuously improving JavaScript skills.

---

This project was completed as part of the **freeCodeCamp JavaScript Algorithms and Data Structures Certification**.