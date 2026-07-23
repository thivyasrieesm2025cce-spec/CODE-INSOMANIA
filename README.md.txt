# CampusTrust – AI Powered Secure Campus Marketplace

## 🚀 Overview

CampusTrust is a secure campus marketplace designed exclusively for college students to buy, sell, and exchange used products within their institution.

Unlike general marketplaces such as OLX or Facebook Marketplace, CampusTrust allows only verified students to participate, creating a safer and more trusted environment for campus trading. The platform also enhances the buying and selling experience with AI-assisted features such as fair price recommendation, product description generation, and secure QR-based exchange verification.

---

# ❗ Problem Statement

Students frequently buy and sell used products such as:

- 📚 Textbooks
- 🧮 Scientific Calculators
- 💻 Laptops & Electronics
- 🥼 Lab Coats & Lab Equipment
- 🚲 Bicycles
- 🎒 Hostel Essentials
- 🪑 Furniture
- ✏️ Stationery

Currently, students rely on WhatsApp groups, OLX, Facebook Marketplace, or word-of-mouth, which present several challenges:

- No student verification
- Fake or duplicate listings
- Unfair pricing
- Misleading product descriptions
- Unsafe transactions
- Lack of trust between buyers and sellers
- No campus-specific marketplace

There is a need for a secure platform that enables verified students to list, discover, and exchange used products safely within the campus.

---

# 💡 Our Solution

CampusTrust is an AI-powered secure marketplace exclusively designed for college students.

The platform enables verified students to:

- Buy used products
- Sell unused items
- Search and filter products
- Connect with sellers
- Complete secure exchanges
- Receive AI-assisted selling recommendations

By combining a modern marketplace with AI-powered assistance, CampusTrust improves trust, transparency, and convenience for campus trading.

---

# ✨ Key Features

## 🎓 Verified Student Marketplace

- Student registration
- College email verification
- Verified student badge
- Trusted campus-only community

---

## 🛒 Smart Marketplace

- Browse products
- Search products
- Category filters
- Product details page
- Wishlist
- Product status
  - Available
  - Reserved
  - Sold

---

## 🤖 AI Assisted Selling

- AI Price Recommendation
- AI Product Description Generator
- AI Condition Verification *(Prototype)*
- AI Scam Detection *(Prototype)*

---

## 🔐 Secure Exchange

- QR-based exchange verification
- Seller trust score
- Verified student badge
- Product verification badges

---

## 👤 User Profile

- Student profile
- Trust score
- Products listed
- Products sold
- Wishlist
- Transaction history

---

## 📊 Dashboard

- Products Listed
- Products Sold
- Products Bought
- Money Saved
- Carbon Saved
- Recent Activity

---

# 🏗️ System Architecture

```
                 React + Tailwind CSS
                         │
                         ▼
                   Flask Backend
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      MongoDB     Firebase Auth     Gemini AI
```

---

# 🛠️ Tech Stack

## Frontend

- React
- Vite
- Tailwind CSS
- Lucide React Icons

## Backend

- Flask
- Flask-CORS

## Database

- MongoDB

## Authentication

- Firebase Authentication

## Artificial Intelligence

- Google Gemini API

## QR Code Generation

- Python QRCode Library

## Image Storage

- Cloudinary

---

# 📱 Application Modules

- Landing Page
- Login
- Register
- Home Marketplace
- Product Details
- Sell Product
- User Profile
- Dashboard

---

# 🎯 Future Enhancements

- AI-powered duplicate listing detection
- Real-time buyer–seller chat
- Campus payment integration
- Admin moderation dashboard
- Multi-college marketplace
- Personalized product recommendations
- Product rental system
- AI-powered demand prediction

---

# 🌱 Impact

CampusTrust promotes a circular economy within educational institutions by encouraging students to reuse products instead of purchasing new ones.

The platform helps:

- Reduce unnecessary waste
- Save money for students
- Promote sustainable practices
- Improve trust among students
- Create a secure campus trading ecosystem

---

# 📌 Current Project Status

🚧 This project is currently under active development.

The development roadmap is:

- ✅ Frontend UI/UX
- 🔄 Backend Development
- 🔄 Database Integration
- 🔄 AI Feature Integration
- 🔄 QR-based Secure Exchange
- 🔄 Testing & Deployment

---

# 📂 Project Structure

```
CampusTrust/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── assets/
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── models/
│   ├── services/
│   └── uploads/
│
└── README.md
```

---

# 🚀 Getting Started

### Clone the Repository

```bash
git clone <repository-url>
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
pip install -r requirements.txt
python app.py
```

---

# 📌 Current Project Status

🚧 This project is currently under active development.

Development Roadmap:

- ✅ Frontend UI/UX
- 🔄 Backend Development
- 🔄 Database Integration
- 🔄 AI Feature Integration
- 🔄 QR-based Secure Exchange
- 🔄 Testing & Deployment