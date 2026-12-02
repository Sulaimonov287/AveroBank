# 🏦 AveroBank — Online Banking Web App

A Django web application that simulates online banking: users sign in with a phone number, open an account, issue cards and transfer money.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

## ✨ Features

- **Custom User model** — login by phone number instead of username
- Bank **account** with personal data and balance
- **Cards**: create, view, delete; each card has its own balance
- **Money transfers** by phone number or card number
- **Transaction history** — for the account and for each card
- Recipient lookup (check card / check phone) before transfer

## 🗂 Data model

```
User ── Account ──< Card
  │                  │
  └──< Transaction >─┘   (sender, receiver, source card, receiver card, amount)
```

## 🛠 Tech stack

Python · Django · Django ORM · Django Forms · HTML/CSS · SQLite

## ▶️ Run locally

```bash
git clone https://github.com/Sulaimonov287/AveroBank.git
cd AveroBank
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django
python manage.py migrate
python manage.py runserver
```

> ⚠️ Educational project — not for real financial data.
