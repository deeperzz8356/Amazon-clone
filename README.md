# Amazon-inspired storefront

A frontend learning project with product listing and cart code written in HTML, CSS, and JavaScript. This project is not affiliated with Amazon.

![Storefront screenshot](https://github.com/user-attachments/assets/54ab2e13-8bdd-4f0a-a136-2922c0e170aa)

## Repository contents

- `amazon.html`: product listing page backed by `scripts/amazon.js`.
- `checkout.html`, `order.html`, and `tracking.html`: additional storefront pages.
- `data/`: product, cart, and delivery-option data; cart code uses browser local storage.
- `jasmine-standalone-5.1.1/`: Jasmine test runner and test files.

## Preview

From the repository root, with Python installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/amazon.html`. A local server is useful because the page imports JavaScript modules.

The project includes references to asset paths that may not match the checked-in directories, so some images or links may not load. The preview and Jasmine tests have not been independently run.
