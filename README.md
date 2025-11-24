# Sembark Store - React + TypeScript Project

This is a simple e-commerce frontend application built using React with TypeScript. It includes a product listing page, product detail page, and a shopping cart system using React Context API.

---

## Features

- Product List Page (Home Page)
- Product Detail Page
- Add to Cart functionality
- Cart Item Count in Navbar
- API data fetched from Fake Store API
- E2E Testing using Cypress
- Fully responsive layout

---

## Tech Stack

- React + TypeScript
- Vite
- React Router DOM
- Context API
- Cypress (for testing)

---

## Installation and Setup

### 1. Clone the Repository

```sh
git clone https://github.com/your-username/sembark-store.git
cd sembark-store
```

### 2. Install Dependencies

```sh
npm install
```

### 3. Start Development Server

```sh
npm run dev
```

App runs on:

```
http://localhost:5173/
```

---

## Cypress Setup and Testing

### Install Cypress

```sh
npm install cypress --save-dev
```

### Run Cypress

```sh
npx cypress open
```

Then choose:

```
E2E Testing → Your Browser → Start
```

### Sample Cypress Test File  
`cypress/e2e/sample.cy.ts`

```ts
describe("Home Page Tests", () => {

  beforeEach(() => {
    cy.visit("/");
  });

  it("Loads homepage and shows products", () => {
    cy.contains("Sembark Store").should("exist");
    cy.get(".product-card", { timeout: 10000 })
      .should("have.length.greaterThan", 0);
  });

  it("Navigates to product details page", () => {
    cy.get(".product-card-link", { timeout: 10000 }).first().click();
    cy.url().should("include", "/product/");
    cy.get(".add-btn").should("exist");
  });

  it("Adds product to cart", () => {
    cy.get(".product-card-link").first().click();
    cy.get(".add-btn").click();
    cy.get(".cart-count").should(($count) => {
      expect(Number($count.text())).to.be.greaterThan(0);
    });
  });
});
```

---

## Folder Structure

```
src/
 ├── components/
 │   ├── Navbar.tsx
 │   ├── HomePage.tsx
 │   ├── ProductCard.tsx
 │   └── ProductDetailPage.tsx
 ├── context/
 │   └── CartContext.tsx
 ├── types/
 │   └── index.ts
 ├── pages/
 │   └── NotFound.tsx
 ├── App.tsx
 └── main.tsx

cypress/
 └── e2e/
     └── sample.cy.ts
```

---

## API Used

```
https://fakestoreapi.com/products
```

---

## Scripts

| Command | Description |
|---------|------------|
| `npm run dev` | Run development server |
| `npm run build` | Build project |
| `npm run preview` | Preview production build |
| `npm run test` | Run Cypress |

---

## Future Improvements

- Full Cart Page
- Checkout System
- Authentication (Login/Register)
- Dark Mode

---

## License

This project is open-source and free to use.

---

## Author

Name: Your Name  
GitHub: https://github.com/your-username

---

If you found this project helpful, please give it a star on GitHub.

