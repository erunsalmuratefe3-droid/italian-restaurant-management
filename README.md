# Casa Italia — Restaurant Management System

An English-language restaurant management web application for an Italian restaurant. Built with HTML, CSS and vanilla JavaScript.

## Features

- **Menu:** 20 Italian dishes across starters, soups, pasta, mains, pizza and desserts. Each dish includes a description, price, preparation time, image and one-portion recipe.
- **Order management:** Build orders by selecting dishes and quantities. Orders receive a unique reference and received timestamp.
- **Kitchen display:** Track orders through New, Preparing and Ready. The screen records completion time.
- **Inventory:** Ingredient quantities, units, minimum stock levels and storage areas (dry storage, refrigerator and freezer).
- **Recipe-based stock deduction:** Ingredient quantities are deducted exactly once when an order moves from New to Preparing. The transition is blocked when any ingredient is insufficient.
- **Deliveries:** Record incoming ingredient deliveries and increase stock.
- **Reports:** Completed order count, most prepared dishes, low-stock ingredients and order history.
- **Persistence:** Demo data is stored in the browser using localStorage.

## Run locally

Open `index.html` in a modern browser. No build tools or server are required.

## Publish with GitHub Pages

1. Open the repository **Settings**.
2. Select **Pages** in the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/(root)`, then save.
5. After GitHub Pages finishes publishing, open the URL shown in the Pages section.

## Notes

- The interface and application content are in English.
- Menu prices and starting inventory quantities are illustrative training data.
- Dish photographs are loaded from Unsplash and require an internet connection.
- This is a front-end training/demo application. Browser localStorage is not a shared database and is not suitable for live multi-device restaurant operations or statutory POS/tax records.
