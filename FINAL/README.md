# Frio — Cook More, Waste Less

## Project Overview

Frio is an interactive website that helps users manage their fridge ingredients, discover recipes, and reduce food waste. It is designed for college students, people who live alone, and anyone who wants to make cooking more convenient.

## Live Website

[Visit Frio](https://yc7972-cloud.github.io/Final-Frio/FINAL/)

## Documentation

[View Full Project Documentation](https://docs.google.com/document/d/1PuxIkoKgpTODCBEffcNL9AR0kvhcjZbnMQucHQ3yF1Q/edit?usp=sharing)

## Features

### Home
- Display personalized recipe recommendations based on available ingredients.
- Display ingredients that are expiring soon.
- Browse recipes by meal type.
- Find random recipes based on meal preferences, cooking time, and ingredient availability.

### Recipes
- Search and filter recipes.
- Identify available and missing ingredients.
- View recipe details and cooking instructions.
- Add missing ingredients directly to the shopping list.
- Add and delete personal recipes with custom photos and cooking instructions.

### My Fridge
- Add, edit, delete, search, and filter ingredients.
- Manage ingredient quantities, units, categories, and expiry dates.
- Automatically calculate days until expiry.
- Sort ingredients by expiry date.
- Update quantities using the Used Some and Used All buttons.

### Shopping List
- Add, delete, and check off shopping items.
- Receive missing ingredients from recipes.
- Prevent duplicate shopping items.
- Track shopping progress with a dynamic progress bar.
- Clear completed items.

## Development Process

**Midterm**

I mainly focused on the visual design, page structure, and responsive layout. I created three main pages: Home, Recipes, and My Fridge. However, most of the content was static.

**Final Presentation**

I focused on JavaScript and user interactions. I added ingredient management, recipe matching, localStorage, and dynamic homepage recommendations.

**Final Development**

After my presentation, I continued developing Frio into a more complete website. I added a Shopping List page, ingredient editing, quantity management, automatic expiry tracking, custom recipes, and random recipe recommendations. I also customized Bootstrap components and used GSAP animations to improve the user experience.

## Source Code Explanation

### Recipe Matching

Recipe matching was the piece of code I explained during my final presentation.

I used `forEach()` to loop through the required ingredients for each recipe and `includes()` to check whether each ingredient was available in the user's fridge. If an ingredient was missing, `canMake` became false, and I used `push()` to store the missing ingredient in an array.

This allows the website to update recipe recommendations whenever users add or remove ingredients.

### Local Storage and Data Sharing

I used `localStorage`, `JSON.stringify()`, and `JSON.parse()` to save and retrieve ingredients, personal recipes, and shopping items. This allows different pages to share data and prevents information from disappearing when the page is refreshed.

### Random Recipe Recommendation

I used URL parameters and `filter()` to find recipes that match the user's meal preferences and available cooking time. The website prioritizes recipes that users can already make, especially those using near-expiry ingredients. I then used `Math.random()` and `Math.floor()` to select a recipe.

## Challenges and Solutions

- **Connecting different pages:** I used localStorage to share data between pages.
- **Managing expiry dates:** I used JavaScript to calculate the number of days between the current date and an ingredient's expiry date.
- **Custom recipe photos:** I used FileReader and Canvas to process and compress uploaded images.
- **Responsive design:** I adjusted image sizes, spacing, and layouts for desktop and mobile devices.
- **JavaScript debugging:** I used the browser console to identify errors and tested features individually.

## What I Learned

Through this project, I became more comfortable with JavaScript, especially arrays, objects, functions, event listeners, conditional statements, and DOM manipulation.

I also learned how to use localStorage, URL parameters, Bootstrap components, and GSAP animations. Most importantly, I learned how to connect different features and turn a visual design into a functional and interactive website.

## Next Steps

- Match recipes based on ingredient quantities instead of ingredient names alone.
- Add user accounts and a database for cross device access.
- Add automatic expiry notifications.
- Explore barcode scanning for easier ingredient entry.
- Expand the recipe collection and improve personalized recommendations.

## Technologies Used

- HTML
- CSS
- JavaScript
- Bootstrap
- GSAP
- localStorage

---

Created by Angela Chen for Intro to Web Development, NYU, Fall 2026.