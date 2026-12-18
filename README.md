<div align="center">

# 🌱 CarboNeu

### Track your carbon footprint. Understand it. Neutralise it.

A full-stack web app that calculates a person's daily CO₂ emissions across **energy, travel, fuel and food**, visualises the results, and lets users **offset their footprint** through positive climate actions.

![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![EJS](https://img.shields.io/badge/View_Engine-EJS-B4CA65)
![Passport](https://img.shields.io/badge/Auth-Passport.js-34E27A)
![Chart.js](https://img.shields.io/badge/Charts-Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/UI-Bootstrap_5-7952B3?logo=bootstrap&logoColor=white)

</div>

---

## 📌 Table of Contents

1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [Key Features](#-key-features)
4. [Tech Stack](#-tech-stack)
5. [System Architecture](#-system-architecture)
6. [How the Emission Calculation Works](#-how-the-emission-calculation-works)
7. [Database Design](#-database-design)
8. [API / Route Reference](#-api--route-reference)
9. [Project Structure](#-project-structure)
10. [Getting Started](#-getting-started)
11. [Environment Variables](#-environment-variables)
12. [Security Practices](#-security-practices)
13. [Roadmap](#-roadmap)
14. [What I Learned](#-what-i-learned)
15. [Author](#-author)

---

## 🌍 Overview

**CarboNeu** (Carbon + Neutral) helps individuals measure their personal carbon footprint and take concrete steps towards carbon neutrality.

A user registers once with their lifestyle profile (diet, home appliances, share of renewable energy). After that, they log daily activity such as appliance hours, kilometres travelled and fuel consumed. CarboNeu converts this into kg CO₂ using emission factors stored in the database, saves a history, and shows a category-wise breakdown. In the **Neutralise** section, users record positive actions (planting trees, saving energy, composting and more) and see their net emission fall, along with relatable equivalents such as *trees needed* or *litres of petrol*.

## 🎯 Problem Statement

Most people have no idea how much CO₂ their daily choices produce, so they cannot decide where to cut down. Existing calculators are either generic (ignoring the appliances and diet a person actually has) or give a one-time number with no tracking and no path to action.

**CarboNeu solves this by:**
- Personalising the calculation to the user's own appliances, star ratings, diet and energy mix
- Storing every calculation, so users can track their history over time
- Closing the loop: *measure → understand → offset*

## ✨ Key Features

| Area | What it does |
|---|---|
| 🔐 **Authentication** | Secure registration and login with Passport.js (local strategy), bcrypt-hashed passwords, session-based auth, flash messages and protected routes |
| 👤 **Personalised profile** | At sign-up the user sets food preference (vegan / vegetarian / non-vegetarian with meat frequency), renewable-energy share (25 / 50 / 75 / 100 %) and appliances (AC, Fan, Refrigerator, Washing Machine, Geyser) with power rating, star rating and count |
| 📝 **Multi-step emission input** | A guided form for appliance usage hours, transport (air, train, metro, bus, electric bus, car, electric car) and fuel (petrol, diesel, CNG, LPG, wood, coal) |
| 🧮 **Emission engine** | Server-side calculation from DB-stored emission factors, with an appliance efficiency multiplier based on star rating and a renewable vs non-renewable grid split |
| 📊 **Analytics dashboard** | Per-entry breakdown by category with Chart.js, plus a full history of past calculations |
| 🌳 **Neutralise page** | Lifetime emission totals, average per entry, category sums and real-world equivalents (trees needed, litres of petrol, flight hours) |
| ♻️ **Offset tracking** | Log positive actions (plant trees, skip meals, save energy, save fuel, recycle, compost) and emission reductions; each is stored and subtracted from the user's net emission |
| ✅ **Input validation** | Joi schemas for users, inputs and analytics payloads |

## 🛠️ Tech Stack

**Backend:** Node.js, Express 5, Passport.js (`passport-local`), express-session, connect-flash, bcrypt, Joi, CORS, dotenv

**Database:** MongoDB with Mongoose 8 (ODM)

**Frontend:** EJS with `ejs-mate` layouts, Bootstrap 5, custom CSS, vanilla JavaScript, Chart.js

**Tooling:** npm, Git/GitHub, VS Code

## 🏗️ System Architecture

CarboNeu follows an **MVC-style** structure with a clear separation between routing, business logic and data access.

```
┌────────────┐   HTTP    ┌────────────────────────────────────────────┐   Mongoose   ┌──────────────┐
│  Browser   │ ────────► │  Express App                               │ ───────────► │   MongoDB    │
│ (EJS views │ ◄──────── │  Router ─► Middleware ─► Controller ─► Model│ ◄─────────── │ Users        │
│  + Chart.js)│  HTML    │          (auth, Joi)     (calc logic)      │              │ Analytics    │
└────────────┘           └────────────────────────────────────────────┘              │ Offsets      │
                                                                                      │ CarbonFactors│
                                                                                      └──────────────┘
```

**Request flow example (submitting emission data):**
1. `POST /input/submit-input` hits the router
2. `ensureAuthenticated` middleware checks the session
3. The controller loads the user profile and all `CarbonFactor` documents
4. Emissions are computed per category and summed
5. The result is saved as an `Analytics` document and the user is redirected to `/analytics`

## 🧮 How the Emission Calculation Works

All values are in **kg CO₂**. Emission factors live in the database (`CarbonFactor` collection) and can be changed without touching code.

```
Total Emission = Energy + Fuel + Travel + Food
```

**1. Energy (personalised per user)**

```
applianceKWh = Σ (powerKWh × efficiency(starRating) × hoursUsed) / 1000
renewableKWh = totalKWh × renewable%
nonRenewableKWh = totalKWh × (100 − renewable%)
Energy CO₂ = nonRenewableKWh × 0.82 + renewableKWh × 0.05
```

Star-rating efficiency multiplier: ★1 = 1.00, ★2 = 0.95, ★3 = 0.90, ★4 = 0.85, ★5 = 0.80

**2. Travel** = Σ (km × factor) for air, train, metro, bus, electric bus, car, electric car

**3. Fuel** = Σ (quantity × factor) for petrol, diesel, CNG, LPG, wood, coal

**4. Food** = daily factor by diet type (vegan, vegetarian, rare / some / mostly meat)

**Offset factors (kg CO₂ saved per unit):**

| Action | Unit | Factor |
|---|---|---|
| Plant trees | per tree | 21 |
| Skip meals (food) | per meal | 2.5 |
| Energy saving | per unit | 3.0 |
| Fuel saved | per litre | 2.3 |
| Transport distance saved | per km | 0.21 |
| Composting organic waste | per kg | 0.5 |
| Recycled waste | per kg | 0.05 |

> ⚠️ Factors are simplified, India-oriented approximations for educational use, not certified carbon accounting values.

## 🗄️ Database Design

| Collection | Purpose | Key fields |
|---|---|---|
| **User** | Account and lifestyle profile | `name`, `email` (unique), `password` (hashed), `foodChoice{type, frequency}`, `usesNonRenewableEnergy`, `renewableEnergyPercent`, `appliances[{name, count, details[{powerKWh, starRating}]}]`, `totalEmission` |
| **EmissionAnalytics** | One document per calculation | `userId`, `totalEmission`, `breakdown{energy, travel, fuel, food, others}`, `createdAt` (indexed) |
| **Offset** | Positive actions and reductions | `userId`, `type` (positive / reduction), `activityType`, `quantity`, `reductionKgCO2`, `createdAt` |
| **CarbonFactor** | Emission-factor lookup table | `category`, `name`, `co2Emission`, `unit` |
| **Combustion** | Schema for raw activity input | `userId`, `energyUsage[]`, `transport{}`, `solidFuels{}`, `liquidFuels{}` |

## 🔌 API / Route Reference

| Method | Route | Auth | Description |
|---|---|---|---|
| GET | `/register` | ❌ | Registration page |
| POST | `/register` | ❌ | Create account (hashes password, saves profile) |
| GET | `/login` | ❌ | Login page |
| POST | `/login` | ❌ | Authenticate via Passport, redirect to `/home` |
| GET | `/logout` | ✅ | End session |
| GET | `/home` | ❌ | Landing / dashboard page |
| GET | `/input` | ✅ | Multi-step emission input form |
| POST | `/input/submit-input` | ✅ | Calculate and store emission, redirect to analytics |
| GET | `/analytics` | ✅ | History of all user calculations |
| GET | `/analytics/:id` | ✅ | Detailed breakdown with charts for one calculation |
| GET | `/neutral` | ✅ | Neutralisation dashboard (totals, equivalents, offsets) |
| GET / POST | `/neutral/add-positive` | ✅ | Form / handler for a positive action |
| POST | `/neutral/add-multiple` | ✅ | Log several actions in one request (JSON) |
| GET / POST | `/neutral/reduce-existing` | ✅ | Form / handler to reduce an existing emission |

## 📁 Project Structure

```
CarboNeu/
├── app.js                  # App entry: middleware, session, Passport, routes
├── carbonfac.js            # Seed script for emission factors
├── schema.js               # Joi validation schemas
├── config/
│   └── db.js               # MongoDB connection
├── middleware/
│   └── auth.js             # ensureAuthenticated guard
├── Models/                 # Mongoose models
│   ├── user.js
│   ├── analytics.js
│   ├── offset.js
│   ├── carbonfactor.js
│   └── input.js
├── router/                 # Route definitions
│   ├── user.js
│   ├── input.js
│   ├── analytics.js
│   └── neutral.js
├── controller/             # Business logic
│   ├── user.js
│   ├── input.js            # Emission calculation engine
│   ├── analytics.js
│   └── offset.js           # Offset / reduction logic
├── views/                  # EJS templates
│   ├── layout/boiler.ejs
│   ├── includes/           # nav, footer
│   ├── users/              # login, register
│   └── pages/              # index, input, analytics, neutral, forms
└── public/                 # CSS, client JS, images and SVG icons
```

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or later
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yogita369/Carboneu.git
cd Carboneu/CarboNeu

# 2. Install dependencies
npm install

# 3. Create your .env file (see below)

# 4. Seed the emission factors (run once)
node carbonfac.js

# 5. Start the server
node app.js
```

Open **http://localhost:5000** and register a new account.

## 🔑 Environment Variables

Create a `.env` file inside `CarboNeu/`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/carboneu
```

## 🔒 Security Practices

- Passwords hashed with **bcrypt** (10 salt rounds), never stored in plain text
- Session-based authentication with **Passport.js**; private routes guarded by middleware
- Input validation with **Joi** schemas
- Secrets loaded from environment variables via `dotenv`
- Each user can only read their own analytics and offsets (queries are scoped by `userId`)

## 🗺️ Roadmap

- [ ] Migrate the frontend from EJS to **React** (backend and styling stay the same), exposing the backend as a REST API
- [ ] Move the session secret to `.env` and add `helmet`, rate limiting and CSRF protection
- [ ] Add `.gitignore` entries for `node_modules` and `.env`
- [ ] Time-based charts (weekly / monthly trends) and goal setting
- [ ] Leaderboard / community challenges
- [ ] Unit tests for the emission calculation engine
- [ ] Docker setup and a hosted live demo
- [ ] Export reports as PDF

## 💡 What I Learned

- Designing a **personalised calculation pipeline** where user profile data and database-driven factors combine on the server
- Implementing **authentication and authorisation** end to end with Passport.js and sessions
- Structuring a Node.js app in an **MVC pattern** with separate routers, controllers and models
- Modelling nested data in MongoDB (appliances with per-unit details) and validating it with Joi
- Turning raw numbers into understandable insight (equivalents, breakdown charts)

## 👩‍💻 Author

**Yogita Yadav**
B.Tech Computer Engineering, Bajaj Institute of Technology, Wardha

[![GitHub](https://img.shields.io/badge/GitHub-yogita369-181717?logo=github)](https://github.com/yogita369)

> If you found this project interesting, please consider giving it a ⭐

---

<div align="center">Made with 💚 for a greener planet</div>
