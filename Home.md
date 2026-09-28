Welcome to the CS351-Project1-BayKicks wiki!
# Bay Kicks - CS351 Project 1

## Deployed Website
Website URL: https://storage.googleapis.com/cs351-project1/assets/images/index.html 

## Project Overview
Bay Kicks is a fictional online shoe store created as a React Single Page Application (SPA). The website allows users to browse products, view individual product information, select product options, add products to a shopping cart, and create an account.

The application runs entirely on the client side. Product information is stored locally in a JSON file, and there is no database or backend server for Project 1.

## Application Architecture
The application uses one React SPA with different views controlled by the main App component.

Main views include:

- Home View
- Shop View
- Product Detail View
- Account View
- Create Account View
- Cart View

The main App component maintains shared application data such as the shopping cart so that different parts of the website can access the same cart information.

## React Components
The project uses reusable React components, including:

**NavBar**  
Displays the Bay Kicks navigation and allows users to move between Home, Shop, Account, and Cart. It also displays the current number of items in the shopping cart.

**ProductList**  
Receives the product collection and uses JavaScript's `.map()` function to create ProductCard components.

**ProductCard**  
Displays information for an individual shoe, including its image, name, price, and product information. Clicking a product opens its detailed product view.

**CartItem**  
Displays an individual item in the shopping cart. It shows the selected product information, quantity, price, and line total. It also provides controls for increasing/decreasing quantity and removing the item.

## Product Data
Product information is stored in `products.json`. The store contains 25 products. The JSON data is passed to the React components rather than creating a separate HTML page for every product.

## Shopping Cart
The shopping cart uses React `useState` to maintain the current cart items.

Users can:

- Select product options
- Select a quantity
- Add a product to the cart
- Increase or decrease quantities
- Remove products
- View the number of items in the cart
- View the calculated subtotal

The cart count and subtotal are calculated from the current cart data.

## Account Forms
The application contains Account and Create Account views. The Create Account form uses client-side validation to prevent invalid or incomplete required information from being submitted.

## CSS and Bootstrap
Bootstrap 5 and custom CSS are used to create the layout and responsive design.

The navigation and page layout adjust based on the available screen size. On larger screens, navigation options are displayed horizontally. On smaller screens, the navigation changes to a compact hamburger-style menu.

Custom CSS is also used for product cards, product images, spacing, typography, and other visual elements of the Bay Kicks storefront.

## JavaScript / React Functionality
Important React and JavaScript functionality includes:

- React components
- Component props
- React `useState`
- Event handling
- `.map()` for rendering collections
- Conditional rendering
- Shopping cart calculations
- Product option selection
- Client-side form validation
- Responsive navigation and layout