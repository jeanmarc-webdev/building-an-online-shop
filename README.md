# Building an Online Shop

This project was built while following *Django 5 By Example* by Antonio Melé.

A complete e-commerce application built with Django, featuring product management, shopping cart functionality, customer orders, Stripe payments, asynchronous task processing, Redis-powered recommendations, coupon management, and multilingual support.

---

## Features

* Product catalog
* Product categories
* Shopping cart using Django sessions
* Customer order management
* Stripe Checkout integration
* Payment webhook processing
* PDF invoice generation
* CSV order export
* Coupon and discount system
* Redis product recommendation engine
* Celery asynchronous tasks
* RabbitMQ message broker
* Flower monitoring dashboard
* Internationalization (i18n)
* Rosetta translation management
* django-parler model translations
* django-localflavor form validation

---

## Technologies Used

* Python
* Django 5
* SQLite
* Stripe
* Redis
* Celery
* RabbitMQ
* Flower
* WeasyPrint
* django-parler
* django-rosetta
* django-localflavor
* HTML / CSS
* JavaScript

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/building-an-online-shop.git
cd building-an-online-shop
```

Create a virtual environment:

```bash
python -m venv env
```

Activate the environment:

### Windows

```bash
.\env\Scripts\activate
```

### Linux / macOS

```bash
source env/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply migrations:

```bash
python manage.py migrate
```

Run the development server:

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

## Related Repository

This project also includes a portfolio repository documenting the learning progression and step-by-step development across chapters.

👉 https://github.com/jeanmarc-webdev/building-an-online-shop-portfolio
