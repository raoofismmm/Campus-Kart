# Campus-Kart
# 🛒 CampusKart

### Campus-Based Marketplace for Affordable Study Materials & Student Services

> **One student's unused resource can become another student's affordable opportunity.**

CampusKart is a college-exclusive marketplace designed to help students **buy and sell used study materials, products, and student services at affordable prices within the campus community**.

The project addresses two connected problems: the financial burden of educational resources on students and the unnecessary disposal of reusable study materials after each semester.

---

## 📌 Problem Statement

Many college students, especially those from middle-class families, need to carefully manage their educational expenses. Along with tuition fees, students often have to spend money on:

* 📚 Textbooks
* 📝 Notes
* 📖 Lab records
* 🧮 Calculators
* 💻 Laptops and tablets
* 🔌 Chargers and electronic accessories
* 🛠️ Other academic materials

At the same time, after every semester, many students simply throw away their old textbooks, notes, and other useful materials or sell them as scrap.

This creates a **win-lose situation**:

* One student has a resource they no longer need.
* Another student needs the same resource but may not want to buy it at full price.
* A useful resource eventually becomes waste.

### 💡 CampusKart's Solution

CampusKart creates a **student-to-student campus marketplace** where students can:

**Sell → Earn some value from unused resources**

**Buy → Get useful resources at affordable prices**

**Reuse → Reduce unnecessary waste**

**Offer Skills → Earn through student-oriented services**

---

# 🎯 Objectives

* Reduce the cost of study materials for students.
* Provide a dedicated marketplace within the campus.
* Encourage reuse of textbooks, notes, devices, and other resources.
* Help students sell materials they no longer need.
* Allow students to offer their skills as services.
* Enable direct communication between buyers and sellers.
* Build trust through ratings and reviews.
* Create a simple and student-friendly marketplace experience.

---

# ✨ Features

## 🔐 College-Exclusive Authentication

Students can register using their college email address.

The current implementation validates the:

```text
@icet.ac.in
```

email domain.

This helps keep the marketplace focused on the college community.

---

## 🛍️ Marketplace

Students can browse available products and services through a centralized marketplace.

### Product Categories

* 📚 Academic
* 🛠️ Study Tools
* 💻 Tech Items

### Service Categories

* 🎓 Academic Services
* 💻 Tech Services
* 🎨 Creative
* 🧠 Skill-Based

---

## 🔎 Search & Filtering

Users can search listings using keywords and filter results based on:

* Category
* Product / Service
* Price
* Date

The marketplace also supports sorting by:

* Newest
* Oldest
* Price: Low → High
* Price: High → Low

---

## 📦 Create Listings

Students can create their own listings by providing information such as:

* Title
* Description
* Category
* Subcategory
* Price
* Condition
* Tags
* Image
* Product / Service type

---

## 💬 Student-to-Student Messaging

Buyers can contact sellers directly through the platform.

Messages are associated with the relevant listing and include sender, receiver, listing, message content, and timestamp information.

---

## ⭐ Ratings & Reviews

Users can rate sellers after interacting with them.

The system supports:

* ⭐ Star ratings
* 💬 Written reviews
* 📊 Seller average rating

This helps users make more informed decisions.

---

## 👤 Student Profiles

Each user can have a profile containing information such as:

* Name
* Department
* Semester
* College email
* Bio
* Rating
* Number of reviews
* Number of listings

---

## 📊 Personal Dashboard

Users can manage their marketplace activity from their dashboard.

The dashboard provides statistics such as:

* Active listings
* Total listing views
* Average rating
* Number of reviews

Users can also manage their own listings.

---

# 🛠️ Technologies Used

| Technology           | Purpose                             |
| -------------------- | ----------------------------------- |
| **HTML5**            | Webpage structure                   |
| **CSS3**             | UI design and responsive layout     |
| **JavaScript ES6+**  | Application logic and functionality |
| **LocalStorage API** | Client-side data persistence        |
| **JSON**             | Data serialization                  |
| **SVG**              | Interface icons                     |
| **Google Fonts**     | Typography                          |
| **Unsplash**         | Sample listing images               |

### Architecture

The current version is a **client-side web application**.

```text
┌──────────────────────┐
│       Student        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    Web Browser       │
│                      │
│ HTML5                │
│ CSS3                 │
│ JavaScript           │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    CampusKart        │
│    Application       │
│                      │
│ Authentication       │
│ Marketplace          │
│ Listings             │
│ Search & Filters     │
│ Messaging            │
│ Ratings              │
│ Dashboard            │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Browser LocalStorage │
│                      │
│ Users                │
│ Listings             │
│ Messages             │
│ Ratings              │
│ Session              │
└──────────────────────┘
```

---

# 💾 Data Storage

The current prototype does **not** use an external database.

Instead, it uses the browser's **LocalStorage API**.

The application stores data using keys such as:

```text
ck_users
ck_listings
ck_messages
ck_ratings
ck_session
```

Data is serialized using JSON before being stored in LocalStorage.

> ⚠️ LocalStorage is suitable for the current prototype but is not intended to replace a production database.

---

# 📂 Project Structure

The current project is implemented as a single HTML file containing the application structure, styling, and JavaScript logic.

```text
CampusKart/
│
└── CampusKart.html
```

Inside the HTML file:

```text
CampusKart.html
│
├── HTML
│   ├── Navigation
│   ├── Authentication
│   ├── Home
│   ├── Marketplace
│   ├── Listing Details
│   ├── Create Listing
│   ├── Dashboard
│   ├── Profile
│   └── Messages
│
├── CSS
│   ├── Layout
│   ├── Components
│   ├── Cards
│   ├── Forms
│   ├── Animations
│   └── Responsive Design
│
└── JavaScript
    ├── Authentication
    ├── Marketplace
    ├── Search
    ├── Filtering
    ├── Listings
    ├── Messaging
    ├── Ratings
    ├── Profiles
    ├── Dashboard
    └── LocalStorage
```

---

# 🚀 Running the Project

Since the current version is a client-side web application, no backend server is required.

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Open the project

Navigate to the project directory:

```bash
cd CampusKart
```

### 3. Run the application

Open:

```text
CampusKart.html
```

in a modern web browser.

You can also use **VS Code Live Server** for a better development experience.

---

# 🧪 Testing

The following functionality can be tested:

| Test                              | Expected Result             |
| --------------------------------- | --------------------------- |
| Register with valid college email | Account created             |
| Register with non-college email   | Registration rejected       |
| Login                             | User authenticated          |
| Logout                            | Session removed             |
| Search listing                    | Matching listings displayed |
| Filter category                   | Correct listings displayed  |
| Filter product/service            | Correct type displayed      |
| Sort by price                     | Listings sorted             |
| Create listing                    | Listing appears             |
| View listing                      | Details displayed           |
| Contact seller                    | Messaging interface opens   |
| Send message                      | Message stored              |
| Submit rating                     | Seller rating updated       |
| View profile                      | Profile displayed           |
| Delete listing                    | Listing removed/closed      |
| Refresh page                      | Stored data loaded          |

---

# 📈 Current Status

### 🟢 Prototype / MVP

The current version demonstrates the core marketplace concept and user experience.

### Implemented

* [x] Student registration
* [x] College email validation
* [x] Login / Logout
* [x] Marketplace
* [x] Product listings
* [x] Service listings
* [x] Search
* [x] Category filtering
* [x] Product/service filtering
* [x] Price sorting
* [x] Listing creation
* [x] Image upload support
* [x] Seller profiles
* [x] Messaging
* [x] Ratings & reviews
* [x] Dashboard
* [x] LocalStorage persistence
* [x] Responsive UI

---

# ⚠️ Current Limitations

The current prototype has some limitations:

* No centralized server-side database.
* Authentication is currently client-side.
* No online payment gateway.
* No real-time backend messaging.
* LocalStorage data is browser/device dependent.
* Currently focused on the ICET campus community.
* No dedicated admin panel.
* No cloud-based image storage.

---

# 🔮 Future Enhancements

Future versions can introduce:

### Backend

* Node.js / Express or Spring Boot backend
* REST APIs
* Centralized database

### Database

* MySQL
* PostgreSQL
* MongoDB

### Authentication

* Secure password hashing
* Email verification
* OTP authentication
* Secure sessions

### Marketplace

* Wishlist
* Saved listings
* Advanced search
* Personalized recommendations
* Listing reporting

### Communication

* Real-time chat
* Notifications
* Email notifications

### Payments

* Online payment gateway
* Transaction tracking
* Digital receipts

### Multi-College Expansion

The platform can eventually evolve from:

```text
ICET Marketplace
       ↓
College Marketplace
       ↓
University Marketplace
       ↓
Multi-College Student Marketplace
```

---

# 🌱 Social & Environmental Impact

CampusKart is not only a marketplace.

It promotes a **reuse-first culture among students**.

Instead of:

```text
Semester Ends
      ↓
Old Books / Notes
      ↓
Scrap / Waste
```

CampusKart encourages:

```text
Semester Ends
      ↓
List Unused Material
      ↓
Another Student Finds It
      ↓
Affordable Purchase
      ↓
Resource Reused
```

This can help:

* 💰 Reduce student expenses
* ♻️ Reduce unnecessary waste
* 📚 Increase access to educational resources
* 🤝 Encourage student collaboration
* 💡 Create opportunities for students to monetize skills

---

# 🤝 Contribution

Contributions and suggestions are welcome.

If you would like to improve the project:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Test the application.
5. Submit a pull request.

---

# 👨‍💻 Project

**Project Name:** CampusKart

**Type:** College-Based Marketplace Web Application

**Target Users:** College Students

**Primary Purpose:** Affordable exchange of used study materials, products, and student services.

**Current Technology:** HTML5 + CSS3 + JavaScript + LocalStorage

---

# 📜 License

This project is developed as an academic/project prototype.

License details can be added according to the requirements of the project or institution.

---

## 💡 Core Idea

> **Don't throw away what another student can use.**

### CampusKart — Buy Less. Sell Smart. Reuse More. 🎓♻️
