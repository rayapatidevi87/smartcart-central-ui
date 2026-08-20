# 🛒 SmartCart Pro UI

SmartCart is a simple yet well-structured mini e-commerce web application designed to demonstrate how a real product catalog system works from both the user interface and functionality perspective. The goal of this project is not just to display products, but to provide an interactive shopping-like experience with search, cart handling, and wishlist features — all within a clean, centered, and responsive design.

Project Overview

This project simulates a basic online shopping environment where users can browse products, search for specific items, add them to a cart, and manage their selections. It focuses on clarity, usability, and layout — ensuring everything is centered and visually balanced, rather than scattered or misaligned.

Unlike basic static pages, this project includes dynamic behavior such as filtering results, updating cart quantities, and handling empty search states, which makes it closer to real-world applications.

 🚀 Key Features

Smart Search (Centered UX)
The search bar is placed at the center of the interface to make it the primary interaction point. As the user types, products are filtered instantly. If no matching product is found, a clear message is displayed instead of leaving the screen empty.

Cart Management
Users can:

* Add products to the cart
* Increase quantity automatically if the same item is added again
* Remove items when needed
* View the total cost dynamically

This reflects how actual e-commerce carts behave.

❤️ Wishlist
A lightweight wishlist system allows users to save products they are interested in without adding them to the cart. Duplicate entries are prevented to maintain clean data.

🎨 Centered & Clean UI
The entire layout is designed to stay centered on the screen regardless of device size. A gradient background and card-based layout ensure the interface looks modern and visually organized.

📱 Responsive Design
The grid layout automatically adjusts for different screen sizes, making the application usable on both desktops and smaller devices.

🧱 Tech Stack
* **Frontend:** HTML, CSS, JavaScript
* **Backend:** Node.js with Express
* **Data Handling:** In-memory (server) + LocalStorage (browser)

 Folder Structure

```
smartcart-pro-ui/
│
├── server.js
├── package.json
│
└── public/
     ├── index.html
     ├── style.css
     └── script.js
```
 ⚙️ How to Run the Project

1. Install Node.js from the official website
2. Open the project folder in VS Code
3. Run the following commands:

```
npm install
node server.js
```

4. Open your browser and go to:

```
http://localhost:5000
```

🧪 How to Use

* Use the search bar to find products (e.g., laptop, shoes, watch)
* Click **Add** to include items in your cart
* Use the remove option to delete items from the cart
* Add products to wishlist using the heart icon
* Observe total price updating automatically

🎯 Purpose of the Project

This project is built as a capstone-level implementation to demonstrate:

* Practical understanding of frontend layout and UI alignment
* Handling dynamic data using JavaScript
* Structuring a basic full-stack application
* Creating a user-friendly and interactive interface

It is suitable for academic submissions, internships, and portfolio demonstrations.

🔮 Possible Improvements
Future enhancements can include:

* User authentication (login/signup)
* Database integration (MongoDB)
* Payment gateway integration
* Product ratings and reviews
* Admin dashboard for product management

 👩‍💻 Author
Sukanya Devi Rayapati
B.Tech – CSE (AI/ML)
MNR University

This project reflects a balance between simplicity and functionality, focusing on building a clean, usable interface while implementing core e-commerce logic.
