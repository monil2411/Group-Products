# Product Analytics & Filtering Dashboard

An interactive, responsive client-side web application designed to demonstrate advanced JavaScript array operations (filtering, grouping, and reducing) on product data.

This project implements **Challenge 1**, which filters, groups, and calculates metrics on a predefined product dataset.

## 🚀 Live Features

- **Product Dataset View**: Displays the complete dataset dynamically, showing names, categories, prices (in INR formatted currency), and stock availability status with color-coded badges.
- **Dynamic Filtering**:
  - **Show All Products**: Displays all 8 products in the database.
  - **Filtered for Challenge**: Dynamically filters products based on the challenge criteria (In stock & priced under ₹10,000).
- **Calculated Metric**: A hero metric card displays the calculated total value of all filtered products (in-stock items under ₹10,000).
- **Categorized Group Output**: Displays the filtered products grouped dynamically by their categories (`accessories`, `clothing`, `electronics`, etc.) with item counts.
- **Interactive JSON Viewer**: Shows the live JSON output of the grouped products. Includes a **Copy JSON** button to easily copy the generated schema.
- **Console Log Output**: Outputs the exact result of the dataset operations directly to the browser's developer console on load.

## 🛠️ Technical Implementation

The project is built entirely using standard web technologies:
- **HTML5**: Structured semantic layout with proper styling wrapper divs.
- **Vanilla CSS**: Clean, responsive layout utilizing modern grid/flexbox, custom variables, hover micro-animations, glassmorphism-inspired cards, and custom scrollbars.
- **JavaScript (ES6+)**:
  - `Array.prototype.filter()` to extract products satisfying `inStock && price < 10000`.
  - `Array.prototype.reduce()` to group elements by category into a dictionary.
  - `Array.prototype.reduce()` to sum the price of all filtered products.
  - Dynamic DOM manipulation to keep the view in sync with interactive filter states.

## 📁 Project Structure

```text
task2/
├── index.html     # HTML structure & JS filtering/analytics logic
├── index.css      # Custom styling sheets and theme variables
└── .gitignore     # Git ignore rules for system and editor configs
```

## ⚙️ How to Run

1. Clone or download this project directory.
2. Open [index.html](file:///d:/task2/index.html) in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Open the browser's developer tools (press `F12` or `Ctrl + Shift + I` / `Cmd + Option + I`) and view the **Console** tab to see the logged challenge results.
