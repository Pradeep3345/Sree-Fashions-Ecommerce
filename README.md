# 🛍️ Sree Fashions - E-Commerce Platform

<div align="center">

![Sree Fashions Banner](screenshots/homepage.png)

**A Modern, Full-Stack E-Commerce Fashion Store with UPI Payment Integration**

[![Made with Django](https://img.shields.io/badge/Made%20with-Django%204.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![DRF](https://img.shields.io/badge/DRF-REST%20API-red?style=for-the-badge)](https://www.django-rest-framework.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

[View Demo](#-demo) · [Report Bug](../../issues) · [Request Feature](../../issues)

</div>

---

## 📖 Table of Contents

- [About The Project](#-about-the-project)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Installation](#-installation)
- [Configuration](#️-configuration)
- [API Documentation](#-api-endpoints)
- [Project Structure](#-project-structure)
- [What I Learned](#-what-i-learned)
- [Roadmap](#️-roadmap)
- [Contributing](#-contributing)
- [Contact](#-contact)
- [License](#-license)

---

## 🎯 About The Project

**Sree Fashions** is a comprehensive e-commerce platform designed for a fashion retail business. Built from the ground up as a real-world business application, it demonstrates modern web development practices, secure payment processing, and scalable architecture.

### 🌟 Why This Project?

Built as a **production-ready application** for our office's fashion retail business, this project showcases:

- 💡 Real-world problem-solving
- 🏗️ Enterprise-level architecture
- 🔒 Secure payment integration
- 📱 Modern, responsive design
- 🚀 Scalable codebase

### 🎨 Design Philosophy

- **User-Centric:** Intuitive UX with smooth navigation
- **Mobile-First:** Fully responsive across all devices
- **Fast & Modern:** PWA-enabled with offline support
- **Secure:** JWT authentication + secure payment flow
- **Scalable:** Modular architecture for easy expansion

---

## 📸 Screenshots

### 🏠 Homepage
![Homepage](screenshots/homepage.png)
*Modern homepage with hero slider, categories, and featured products*

### 👕 Product Detail
![Product Detail](screenshots/product-detail.png)
*Comprehensive product page with variants, reviews, and image zoom*

### 🛒 Shopping Cart
![Cart Page](screenshots/cart-page.png)
*Smart cart with coupon support and real-time updates*

### 💳 Checkout Process
![Checkout](screenshots/checkout.png)
*Multi-step checkout with address selection and payment method*

### 💰 UPI Payment
![Payment Page](screenshots/payment-page.png)
*Seamless UPI payment with QR code and UTR verification*

### 📊 Admin Dashboard
![Admin Dashboard](screenshots/admin-dashboard.png)
*Powerful admin panel with real-time analytics and management tools*

---

## ✨ Features

### 🛍️ Customer Features

- 🔐 **Authentication System**
  - Email/Password Registration & Login
  - JWT-based Authentication
  - OTP-based Password Reset
  - Email Verification

- 🛒 **Shopping Experience**
  - Browse products by category and gender
  - Advanced filtering (price, size, color, brand)
  - Real-time search with suggestions
  - Product comparison (up to 4 products)
  - Wishlist management
  - Recently viewed products
  - Flash sales with countdown timer

- 💳 **Smart Checkout**
  - Multi-step checkout process
  - Multiple delivery addresses
  - **UPI Payment** with QR code generation
  - **Cash on Delivery (COD)** option
  - Coupon code system
  - Order tracking

- 📦 **Order Management**
  - Real-time order status tracking
  - Order history
  - Cancel orders
  - Payment status tracking
  - UTR-based payment verification

- ⭐ **Reviews & Ratings**
  - Product reviews with ratings
  - Verified purchase badges
  - Review moderation

- 📱 **Progressive Web App**
  - Installable on mobile devices
  - Offline support with Service Worker
  - Push notification ready
  - App-like experience

### 👨‍💼 Admin Features

- 📊 **Dashboard Analytics**
  - Real-time sales statistics
  - Revenue charts
  - Order status distribution
  - Top-selling products
  - Recent activity tracking

- 📦 **Product Management**
  - Add/Edit/Delete products
  - Product variants (Size, Color, Stock)
  - Multiple image upload
  - Bulk operations
  - Featured/New/Best Seller flags
  - Flash sale management

- 📋 **Order Management**
  - View all orders
  - Update order status
  - Track payments
  - Add tracking numbers
  - Customer communication

- 💳 **Payment Verification**
  - UPI payment approval workflow
  - View payment screenshots
  - UTR verification
  - Manual payment approval/rejection
  - Automated email notifications

- 🎟️ **Marketing Tools**
  - Coupon management (percentage/fixed/free shipping)
  - Discount codes with validation
  - Usage tracking
  - Expiry management

- 📱 **UPI Settings**
  - Multiple UPI IDs support
  - Custom QR code upload
  - Easy UPI ID switching
  - No code changes needed

---

## 🛠️ Tech Stack

### Backend
- **Framework:** Django 4.2
- **API:** Django REST Framework
- **Database:** PostgreSQL 15
- **Authentication:** JWT (Simple JWT)
- **Email:** Django SMTP + Gmail

### Frontend
- **HTML5** & **CSS3**
- **JavaScript** (Vanilla ES6+)
- **Bootstrap 5** for responsive design
- **Swiper.js** for carousels
- **Chart.js** for analytics
- **QR Code Generator** for UPI payments

### DevOps & Tools
- **Version Control:** Git & GitHub
- **Development:** Python venv
- **Package Manager:** pip
- **Environment:** python-decouple

### Payment Integration
- **UPI Payment** with QR code
- **UTR Verification** system
- **Screenshot Upload** for proof
- **Cash on Delivery** option

---

## 🚀 Installation

### Prerequisites

Make sure you have the following installed:

- Python 3.11 or higher
- PostgreSQL 12 or higher
- Git
- pip (Python package manager)

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Pradeep3345/Sree-Fashions-Ecommerce.git
   cd Sree-Fashions-Ecommerce

2. Create and activate virtual environment

# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate

3. Install dependencies

pip install -r requirements.txt

4. Setup PostgreSQL Database

psql -U postgres

CREATE DATABASE sree_fashions_db;
CREATE USER your_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE sree_fashions_db TO your_user;
\q

5. Setup Environment Variables

Create .env file in the project root:

env

# Django
SECRET_KEY=your-secret-key-here
DEBUG=True

# Database
DB_NAME=sree_fashions_db
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432

# Email Configuration
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
DEFAULT_FROM_EMAIL=Sree Fashions <your-email@gmail.com>

# Site
SITE_URL=http://127.0.0.1:8000

6. Run Migrations

python manage.py makemigrations
python manage.py migrate

7. Create Superuser

python manage.py createsuperuser

8. Load Sample Data (Optional)

python create_sample_data.py

9. Run Development Server

python manage.py runserver

10. Access the Application

🌐 Store: http://127.0.0.1:8000
🔐 Admin Dashboard: http://127.0.0.1:8000/admin-panel/
📦 Django Admin: http://127.0.0.1:8000/admin/

⚙️ Configuration

Gmail SMTP Setup
Enable 2-Step Verification on your Gmail account
Generate App Password: https://myaccount.google.com/apppasswords
Use the 16-character password in EMAIL_HOST_PASSWORD
UPI Payment Setup
Login to Admin Dashboard
Navigate to UPI Settings
Add your UPI ID and payee name
Optionally upload a custom QR code
Set as active

📚 API Endpoints

Authentication

POST   /api/v1/auth/register/           - User registration
POST   /api/v1/auth/login/              - User login
POST   /api/v1/auth/logout/             - User logout
POST   /api/v1/auth/token/refresh/      - Refresh JWT token
POST   /api/v1/auth/forgot-password/    - Password reset OTP
POST   /api/v1/auth/reset-password/     - Reset password
GET    /api/v1/auth/profile/            - Get user profile
PUT    /api/v1/auth/profile/            - Update profile

Products

GET    /api/v1/products/                - List all products
GET    /api/v1/products/{slug}/         - Get product details
GET    /api/v1/products/search/         - Search products
GET    /api/v1/products/featured/       - Featured products
GET    /api/v1/products/new-arrivals/   - New arrivals
GET    /api/v1/products/best-sellers/   - Best sellers
GET    /api/v1/products/flash-sale/     - Flash sale items
GET    /api/v1/products/categories/     - List categories

Cart & Orders

GET    /api/v1/orders/cart/             - Get user cart
POST   /api/v1/orders/cart/add/         - Add to cart
PUT    /api/v1/orders/cart/items/{id}/  - Update cart item
DELETE /api/v1/orders/cart/items/{id}/  - Remove from cart
POST   /api/v1/orders/cart/apply-coupon/- Apply coupon
POST   /api/v1/orders/create/           - Create order
GET    /api/v1/orders/                  - List orders
GET    /api/v1/orders/{number}/         - Order details

Payments

GET    /api/v1/payments/{order}/        - Get payment details
POST   /api/v1/payments/{order}/submit/ - Submit payment proof
POST   /api/v1/payments/{order}/admin-verify/ - Admin verify

📂 Project Structure

Sree-Fashions-Ecommerce/
│
├── 📁 apps/                        # Django applications
│   ├── users/                      # User authentication & profile
│   ├── products/                   # Products, categories, variants
│   ├── orders/                     # Orders & shopping cart
│   ├── payments/                   # UPI payment integration
│   ├── wishlist/                   # User wishlist
│   ├── reviews/                    # Product reviews & ratings
│   ├── coupons/                    # Discount coupons
│   ├── notification/               # Email notifications
│   ├── analytics/                  # Sales analytics
│   └── core/                       # Core functionality
│
├── 📁 static/                      # Static files
│   ├── css/                        # Stylesheets
│   ├── js/                         # JavaScript files
│   ├── images/                     # Static images
│   └── manifest.json               # PWA manifest
│
├── 📁 templates/                   # HTML templates
│   ├── base.html                   # Base template
│   ├── index.html                  # Homepage
│   ├── pages/                      # Customer pages
│   ├── admin_dashboard/            # Admin dashboard pages
│   ├── includes/                   # Reusable components
│   └── errors/                     # Error pages
│
├── 📁 media/                       # User uploaded files
├── 📁 screenshots/                 # Project screenshots
├── 📁 sree_fashions/               # Project configuration
│   ├── settings.py                 # Django settings
│   ├── urls.py                     # URL configuration
│   └── wsgi.py                     # WSGI config
│
├── 📄 manage.py                    # Django management
├── 📄 requirements.txt             # Python dependencies
├── 📄 .env.example                 # Environment template
├── 📄 .gitignore                   # Git ignore rules
├── 📄 README.md                    # Project documentation
└── 📄 LICENSE                      # MIT License

🎓 What I Learned
Building this project taught me valuable skills and concepts:

🏗️ Complex Architecture Design
Designed a modular Django architecture with 10+ apps
Implemented separation of concerns between apps
Created reusable serializers and views

🛒 Shopping Cart Architecture
Built a robust cart system that persists across sessions
Handled complex scenarios: variant management, stock validation
Implemented real-time price calculations with coupons
Solved cart synchronization between database and frontend

❤️ Wishlist Implementation
Created a scalable wishlist system with product variants
Implemented cross-device sync using JWT authentication
Built optimistic UI updates for better UX

💳 Payment Architecture
Integrated UPI payment with QR code generation
Built UTR-based verification system
Designed admin approval workflow
Implemented COD as alternative payment method
Managed payment state transitions

🎨 Frontend Development
Built responsive UI with Bootstrap 5 without any framework
Created reusable JavaScript modules
Implemented advanced features: search suggestions, product zoom, comparison
Managed complex state with vanilla JavaScript

🔒 Security Best Practices
Implemented JWT authentication with refresh tokens
Created protected admin routes
Secured API endpoints with proper permissions
Prevented common vulnerabilities (XSS, CSRF)

📊 Database Design
Designed normalized schema with 20+ models
Optimized queries with select_related and prefetch_related
Implemented efficient indexing strategies
Managed complex relationships (M2M, FK, self-referencing)

🎯 API Development
Built 50+ RESTful API endpoints
Implemented pagination, filtering, and search
Created custom permissions and throttling
Documented API structure

📱 Progressive Web App
Implemented Service Worker for offline support
Created installable web app experience
Optimized for mobile performance
Handled caching strategies

🚀 Real-World Problem Solving
Managed product variants (size + color + stock)
Handled inventory management
Implemented order status workflows
Built admin verification systems

🤝 Contributing
Contributions make the open-source community amazing! Any contributions you make are greatly appreciated.

Fork the Project
Create your Feature Branch (git checkout -b feature/AmazingFeature)
Commit your Changes (git commit -m 'Add some AmazingFeature')
Push to the Branch (git push origin feature/AmazingFeature)
Open a Pull Request

📞 Contact
Pradeep

📧 Email: pradeepsam337@gmail.com
🐙 GitHub: @Pradeep3345
📍 Location: Hyderabad, India
🔗 Project Link: https://github.com/Pradeep3345/Sree-Fashions-Ecommerce
📄 License
Distributed under the MIT License. See LICENSE for more information.

🙏 Acknowledgments
Django Documentation
Django REST Framework
Bootstrap 5
Bootstrap Icons
Google Fonts
All the amazing open-source contributors

<div align="center">
⭐ Star this repo if you find it helpful!
Built with ❤️ by Pradeep

</div> ```