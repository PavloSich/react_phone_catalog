# React Phone Catalog

React Phone Catalog is a multi-page e-commerce style web application that allows users to browse phones, tablets, and accessories, view detailed product information, and manage favorites and shopping cart state.

The project focuses on clean architecture, reusable components, URL-driven state, and responsive design.

## Live Preview

https://pavlosich.github.io/react_phone-catalog/


## Design Reference

Implement the catalog with shopping cart and favorites pages based on the following design:

Design reference (Figma): https://www.figma.com/file/T5ttF21UnT6RRmCQQaZc6L/Phone-catalog-(V2)-Original

## Technologies Used

- React
- TypeScript
- Vite
- React Router DOM
- SCSS (modules, variables, mixins)
- Swiper
- ESLint & Stylelint
- GitHub Pages

## Getting Started

Clone the repository:

bash
````
git clone https://github.com/PavloSich/react-phone-catalog.git
cd react-phone-catalog
````

Install dependencies:
````
npm install
````

Run the project locally:
````
npm start
````

## Features

### • Responsive design
Optimized for different screen sizes and devices. Supports widths 320px, 640px, and 1200px.

### • Navigation
react-router-dom is used to enable navigation between multiple pages while preserving catalog state during navigation.

### • Favorites and cart
Users can add products to favorites or the shopping cart with dynamic total price calculation.

### • Product filtering
Products can be filtered by capacity and color directly on the product details page.

### • Sorting
Products can be sorted using a dropdown menu with the following options:
- Newest
- Alphabetically
- Cheapest

### • URL-driven state
Sorting, pagination, and items-per-page values are stored in URL query parameters, allowing state persistence on page reload and direct linking.

### • Pagination
Users can navigate through large product lists, select the number of items per page, and dynamically update page count.

### • Scroll to top button
Provides a convenient way to return to the top of the page when navigating.

### • Loader
A visual loading indicator is displayed during data fetching.
