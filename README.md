# Quick-bite
A complete, real-time food delivery ecosystem featuring Customer, Driver, and Admin interfaces. Built with Firebase, PHP, Leaflet Maps, and Razorpay

# 🍔 Quick Bite - Real-Time Food Delivery System

**Quick Bite** is a comprehensive, multi-role food delivery application designed to simulate a real-world delivery ecosystem. It features three distinct interfaces (Customer, Driver, Admin) that synchronize in real-time using Firebase.

## 🚀 Live Demo
[Insert your InfinityFree Link Here]

## ✨ Key Features

### 📱 Customer App
*   **Authentication:** Secure Login/Signup via Email & Google (Firebase Auth).
*   **Dynamic Menu:** Browse restaurants and dishes fetched instantly from the database.
*   **Live Cart:** Add/Remove items with dynamic total calculation.
*   **Secure Checkout:** Integrated **Razorpay** for online payments & Cash on Delivery support.
*   **Live Tracking:** View the driver's real-time location on a map as they approach delivery.
*   **Verification:** Email OTP verification system using PHP.

### 🚚 Driver App
*   **Real-Time Alerts:** Receive new order notifications instantly.
*   **GPS Tracking:** Transmits live location coordinates to the customer during delivery.
*   **Navigation:** Integrated Google Maps direction support.
*   **Secure Handshake:** OTP delivery verification system to ensure secure package handover.

### 🛡️ Admin Panel
*   **Dashboard:** Visual analytics for Total Revenue, Active Orders, and Users.
*   **Menu Management:** Add, Edit, or Delete Restaurants and Dishes.
*   **Order Control:** Monitor order status (Placed → Preparing → Out → Delivered).
*   **Security:** Email-whitelisted access to prevent unauthorized entry.

## 🛠️ Tech Stack

*   **Frontend:** HTML5, CSS3 (Mobile-First Design), Vanilla JavaScript.
*   **Backend / Database:** Firebase Realtime Database & Firebase Authentication.
*   **Server-Side Scripting:** PHP (for SMTP Email handling).
*   **Maps & Geolocation:** Leaflet.js (OpenStreetMap) & HTML5 Geolocation API.
*   **Payments:** Razorpay Payment Gateway.

## 📸 Screenshots

| Customer Home | Live Tracking | Admin Dashboard |
|:---:|:---:|:---:|
| ![Customer](link_to_screenshot_1) | ![Tracking](link_to_screenshot_2) | ![Admin](link_to_screenshot_3) |

## ⚙️ Installation & Setup

1.  **Clone the repo:**
    ```bash
    git clone https://github.com/yourusername/quick-bite.git
    ```
2.  **Configure Firebase:**
    *   Create a project at [Firebase Console](https://console.firebase.google.com/).
    *   Enable **Authentication** (Email/Google).
    *   Create a **Realtime Database**.
    *   Replace `const firebaseConfig` in all HTML files with your credentials.
3.  **Configure Email (PHP):**
    *   Open `send_email.php`.
    *   Add your SMTP credentials (Gmail App Password recommended).
4.  **Configure Payments:**
    *   Add your Razorpay Key ID in `index.html`.
5.  **Deploy:**
    *   Upload files to any PHP-supported hosting (e.g., InfinityFree, XAMPP for local).

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 📝 License
This project is [MIT](LICENSE) licensed.
