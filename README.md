# ♻ ReWear — Sustainable Fashion Marketplace

**ReWear** is a sustainable fashion marketplace built with **Python, Flask, SQLite, HTML, CSS, and JavaScript**. It allows users to discover, buy, wishlist, and sell pre-loved or upcycled clothing.

The project is designed to run easily in **Google Colab using a single Python cell**.

## 🌱 Project Overview

ReWear promotes sustainable fashion by giving old and pre-loved clothes a second life.

Users can:

* Browse sustainable clothing
* Search products
* Filter products by category
* View product details
* Create an account
* Login and logout securely
* Add products to a shopping cart
* Add products to a wishlist
* Sell/list their own clothes
* Place orders
* Provide delivery addresses
* View previous orders
* Track available product stock
* Manage their account

---

## ✨ Features

### 🏠 Home Page

* Sustainable fashion landing page
* Featured products
* Shop Now and Sell Clothes buttons
* Responsive design

### 🛍️ Shop

* Browse all available products
* Search by product name, category, or description
* Filter by category
* Add products to cart
* View product details

### 👕 Product Details

* Product name
* Category
* Price
* Description
* Available stock
* Add to Cart
* Wishlist functionality

### 🔐 Authentication

* User registration
* Login/logout
* Password confirmation
* Password hashing using Werkzeug
* Session-based authentication
* Protected pages using `login_required`

### ♻️ Sell Clothes

Logged-in users can list their own clothing with:

* Product name
* Category
* Price
* Quantity/stock
* Emoji
* Description

### ❤️ Wishlist

Users can:

* Add products to wishlist
* Remove products from wishlist
* View saved products

### 🛒 Shopping Cart

The cart is implemented using browser `localStorage`.

Features include:

* Add products
* Increase quantity
* Remove products
* Clear cart
* Automatic cart count
* Total price calculation

### 📦 Checkout & Orders

Users can:

* Enter a delivery address
* Place an order
* Receive an order ID
* View order history
* See ordered products and quantities

The application also automatically decreases product stock after a successful order.

### 👤 Account

Users can view:

* Name
* Email
* Account information
* Orders
* Sell Clothes option

---

## 🧰 Technologies Used

| Technology   | Purpose                         |
| ------------ | ------------------------------- |
| Python       | Backend programming             |
| Flask        | Web framework                   |
| SQLite       | Database                        |
| Werkzeug     | Password hashing                |
| HTML5        | Web structure                   |
| CSS3         | Styling and responsive design   |
| JavaScript   | Cart and interactive features   |
| Jinja2       | Dynamic HTML templates          |
| Google Colab | Development/runtime environment |

---

## 📁 Project Structure

```text
ReWear/
│
├── app.py
├── rewear.db
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── shop.html
│   ├── product.html
│   ├── auth.html
│   ├── sell.html
│   ├── cart.html
│   ├── orders.html
│   ├── account.html
│   └── wishlist.html
│
└── static/
    ├── style.css
    └── script.js
```

---

## 🗄️ Database

ReWear uses **SQLite**.

The following tables are created automatically:

### `users`

Stores registered user information.

* `id`
* `name`
* `email`
* `password`
* `created_at`

### `products`

Stores clothing products.

* `id`
* `seller_id`
* `name`
* `category`
* `price`
* `description`
* `emoji`
* `stock`
* `created_at`

### `orders`

Stores customer orders.

* `id`
* `user_id`
* `total`
* `address`
* `status`
* `created_at`

### `order_items`

Stores individual products belonging to orders.

### `wishlist`

Stores products saved by users.

---

## 🚀 Run in Google Colab

### 1. Open Google Colab

Create a new notebook.

### 2. Paste the complete code

Paste the provided **ReWear single-cell code** into one Colab cell.

### 3. Run the cell

The code automatically:

1. Installs Flask and Werkzeug
2. Creates the `ReWear` project
3. Creates Flask backend
4. Creates HTML templates
5. Creates CSS
6. Creates JavaScript
7. Initializes SQLite
8. Adds demo products
9. Starts the Flask server
10. Generates a Google Colab website URL

After execution, you will see:

```text
🎉 REWEAR WEBSITE IS READY!

🌐 WEBSITE LINK:
<your Colab website URL>
```

Click the generated URL to open the website.

---

## 📦 Demo Products

The application automatically creates demo products when the database is empty:

* Recycled T-Shirt — ₹599
* Upcycled Jeans — ₹999
* Reworked Jacket — ₹1299
* Vintage Shirt — ₹699
* Casual Hoodie — ₹899
* Denim Skirt — ₹749

---

## 🔄 Application Flow

```text
User
 │
 ├── Home
 │    └── Featured Products
 │
 ├── Shop
 │    ├── Search
 │    ├── Category Filter
 │    └── Product Details
 │
 ├── Register / Login
 │
 ├── Wishlist
 │
 ├── Cart
 │    └── Checkout
 │         └── Order
 │
 ├── Orders
 │
 ├── Account
 │
 └── Sell Clothes
      └── Add Product
```

---

## 🔒 Security

The application includes basic security features such as:

* Password hashing with Werkzeug
* Session-based login
* Protected routes
* SQLite parameterized queries
* Stock validation during checkout
* Transaction rollback when an order fails

> **Important:** This project is suitable as a learning/demo application. Before deploying it publicly, the Flask secret key, production server configuration, CSRF protection, validation, database configuration, and other security controls should be strengthened.

---

## 🎨 Design

ReWear uses a clean green-and-white visual style inspired by sustainability and environmental awareness.

### Design characteristics

* ♻ Green sustainability theme
* 📱 Responsive layout
* 🛍️ Product cards
* 🔘 Rounded buttons
* 🧾 Clean checkout/order cards
* 📲 Mobile-friendly navigation
* 🌿 Sustainable-fashion branding

---

## 🔮 Future Improvements

Possible upgrades include:

* Product image upload
* User profile editing
* Seller dashboard
* Product editing/deletion
* Product reviews and ratings
* Payment gateway integration
* Order status tracking
* Admin dashboard
* Seller verification
* Email notifications
* Product sorting
* Price range filtering
* Pagination
* Better mobile navigation
* Cloud database
* Production deployment
* CSRF protection
* Secure environment-based secret keys

---

## 📌 Project Goal

The main goal of ReWear is to encourage **sustainable fashion and circular clothing consumption** by creating a platform where clothing can be reused, resold, and given a new life.

> **Old Clothes • New Fashion • Sustainable Future ♻**

---

## 👨‍💻 Built With

**Python + Flask + SQLite + HTML + CSS + JavaScript**

Made for sustainable fashion and a greener future. 🌱

# ♻ ReWear

**Old Clothes. New Fashion.**
