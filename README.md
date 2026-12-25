# 🛒 Advanced Ecommerce Project

A full-featured e-commerce platform built with Django — product catalog, shopping cart, order management, and secure payments.

<p align="center">
  <img src="https://img.shields.io/badge/Django-4.x-green?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/HTML%2FCSS-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SQLite-Database-lightgrey?style=for-the-badge" />
</p>

---

## 📖 Overview

**Advanced Ecommerce Project** is a fully functional e-commerce platform built with Django using Class-Based Views (CBV) architecture. It provides a complete online shopping experience from product browsing to checkout.

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **User Authentication** | Register, login, and password reset via email |
| **Product Catalog** | Browse products with pagination, descriptions, and images |
| **Shopping Cart** | Add, remove, and update items; calculate totals |
| **Order Management** | Create orders, view order history |
| **Home Page** | Featured products and categories landing page |
| **Payment Integration** | Secure payments via Stripe or PayPal |

## 📁 Project Structure

```
accounts/     → User authentication (register, login, password reset)
home/         → Landing page and featured products
orders/       → Order creation, items, and history
cart/         → Shopping cart management
products/     → Product catalog, details, and categories
payments/     → Payment gateway integration (Stripe, PayPal)
```

## 🚀 Installation

```bash
# 1. Clone the repository
git clone https://github.com/alirezz2030/advanced-Ecommerce-Project.git
cd advanced-Ecommerce-Project

# 2. Create a virtual environment
python -m venv venv
#   macOS/Linux: source venv/bin/activate
#   Windows:     venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Apply migrations
python manage.py migrate

# 5. Run the development server
python manage.py runserver

# 6. Open the app: http://127.0.0.1:8000/
```

## 📧 Email Setup (Password Reset)

Configure Gmail SMTP in `settings.py`:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-app-password'
DEFAULT_FROM_EMAIL = EMAIL_HOST_USER
```

> For Gmail with 2-step verification, generate an [App Password](https://support.google.com/accounts/answer/185833) in your Google Account settings.

## 🎨 Frontend Contributions

Frontend developers can enhance UX/UI by:
- Adding **Tailwind CSS**, **Bootstrap**, or **Material Design**
- Making the site fully **responsive** (mobile, tablet, desktop)
- Adding **JavaScript** interactivity (React.js, Vue.js, or AJAX)

## 🤝 Contributing

Contributions are welcome! Feel free to fork and submit a pull request.

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature"
git push origin feature/your-feature
```

---

## 👤 Author

**Alireza (alirezz2030)**  
Python & Django Developer | Data Analysis  
GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [www.linkedin.com/in/narimannamjo](https://www.www.linkedin.com/in/narimannamjo)

## 🔗 Share

[![Share on LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/shareArticle?mini=true&url=https://github.com/alirezz2030/advanced-Ecommerce-Project&title=Advanced%20Ecommerce%20Project&summary=A%20full-featured%20e-commerce%20platform%20built%20with%20Django.&source=https://github.com/alirezz2030)

