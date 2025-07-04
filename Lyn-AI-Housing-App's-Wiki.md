# Home

**Welcome to the LYN AI Housing Investment App Wiki!**

This wiki provides documentation, guides, and the roadmap for the LYN AI Housing Investment platform—a full-stack web application that leverages AI to help users discover and analyze real estate investment opportunities.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Roadmap](#roadmap)
- [Current Status](#current-status)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Frontend Guide](#frontend-guide)
- [Backend Guide](#backend-guide)
- [Testing](#testing)
- [Contributing](#contributing)
- [FAQ](#faq)

---

# Project Overview

LYN AI Housing Investment is a web platform that uses artificial intelligence to help users:
- Search for properties with high appreciation potential
- Analyze real estate data and trends
- Make smarter investment decisions

**Tech Stack:**
- **Frontend:** React (Vite), modern CSS, React Router
- **Backend:** Django REST Framework
- **Database:** SQLite (dev), easily swappable for PostgreSQL
- **AI/ML:** (Planned) Integration for property value prediction

---

# Roadmap

| Milestone         | Status      | Description                                      |
|-------------------|------------|--------------------------------------------------|
| MVP UI            | ✅ Complete | Home, About, Properties, Login/Register, Dashboard|
| API Integration   | ✅ Complete | Connect React frontend to Django REST API         |
| AI Integration    | ⏳ Planned  | Add ML models for property value prediction      |
| User Auth         | ✅ Complete | Register/Login, mock admin for testing           |
| Responsive Design | ✅ Complete | Mobile-friendly UI                               |
| Testing           | ⏳ Planned  | Add unit/integration tests                       |
| Deployment        | ⏳ Planned  | Docker, CI/CD, production hosting                |

---

# Current Status

- **Frontend:** All main pages implemented, navigation and footer logic handled via modern CSS (`:has()`), mock admin login for testing.
- **Backend:** Django REST API for property listings, ready for further expansion.
- **Docs:** Project structure and setup instructions up to date.

---

# Project Structure

```
lyn-housing-ai-app/
├── backend/
│   ├── listings/           # Django app: models, views, serializers, urls
│   ├── lynapp-django/      # Django project: settings, root urls
│   ├── manage.py           # Django management script
│   └── requirements.txt    # Python dependencies
├── frontend/
│   └── lynapp-react/
│       ├── public/         # Static assets
│       └── src/
│           ├── assets/         # Component-level assets
│           ├── components/     # Reusable React components
│           ├── hooks/          # Custom React hooks
│           ├── pages/          # Page components (auth, guest, user)
│           ├── services/       # API service layer
│           ├── styles/         # Global/shared styles
│           ├── App.jsx         # Main app component
│           ├── main.jsx        # React entry point
│           └── index.css       # Global CSS
├── docs/                   # Documentation
├── LICENSE
└── README.md
```

---

# Setup & Installation

## Prerequisites

- Node.js (v18+ recommended)
- Python 3.8+
- pip

## Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Frontend

```bash
cd frontend/lynapp-react
npm install
npm run dev
```

Visit [http://localhost:5173](http://localhost:5173) (or as shown in your terminal).

---

# Frontend Guide

- **Routing:** Uses React Router v6. Navigation and footer visibility are handled via CSS using the `:has()` selector for a clean, declarative UI.
- **Mock Login:** Use `admin`/`admin` to log in and access the dashboard for testing.
- **Component Structure:** Pages are organized by user role (`auth`, `guest`, `user`).
- **Styling:** Modern CSS, with global and component-level styles.

---

# Backend Guide

- **Django REST Framework** provides API endpoints for property listings.
- **Key files:**
  - `listings/models.py`: Property data models
  - `listings/views.py`: API logic
  - `listings/serializer.py`: Data serialization
  - `lynapp-django/settings.py`: Project settings
- **Database:** Uses SQLite by default; can be swapped for PostgreSQL in production.

---

# Testing

- **Frontend:** (Planned) Add unit and integration tests using Jest and React Testing Library.
- **Backend:** (Planned) Add Django tests in `listings/tests.py`.

---

# Contributing

1. Fork the repo and create your branch.
2. Make your changes and add tests if possible.
3. Open a pull request with a clear description.

See `docs/CONTRIBUTING.md` for more details.

---

# FAQ

**Q: What is LYN AI Housing Investment?**  
A: LYN AI is a web platform that helps you find and analyze real estate investment opportunities using artificial intelligence.

**Q: How do I search for properties?**  
A: Go to the “Properties” page from the main menu. You can search by city and use filters to narrow down your results.

**Q: How do I create an account?**  
A: Click “Register” in the navigation bar and fill out the sign-up form. You’ll be able to log in right away.

**Q: I forgot my password. What should I do?**  
A: Click the “Forgot password?” link on the login page. (Note: For demo/testing, this may not be fully implemented yet.)

**Q: How do I log in as an admin for testing?**  
A: Use `admin` as both the email and password on the login page to access the dashboard.

**Q: What can I do on the dashboard?**  
A: The dashboard lets you view your account details and (in future versions) manage your saved properties and preferences.

**Q: Is my data secure?**  
A: This is a demo application. Please do not use real personal information. In production, your data would be protected with industry-standard security.

**Q: Who can I contact for support or feedback?**  
A: Please open an issue on our GitHub repository or use the contact information provided on the “Contact Us” section of the website.

**Q: What browsers are supported?**  
A: The app works best on the latest versions of Chrome, Firefox, Edge, and Safari.

**Q: Can I use this app on my phone?**  
A: Yes! The site is mobile-friendly and works on most smartphones and tablets.

---
