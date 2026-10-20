<div align="center">

# 🚗 RentWheels

### Modern Full-Stack Car Rental & Fleet Management Platform

[![Next.js](https://img.shields.io/badge/Next.js-16.0-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-green?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)](https://www.oracle.com/java/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

<p align="center">
  A seamless, enterprise-grade vehicle booking and fleet operations solution. Built with a responsive Next.js frontend, an administrative telemetry portal, and a robust Spring Boot REST backend.
</p>

[Key Features](#-key-features) • [Visual Tour](#-visual-tour--screenshots) • [Architecture](#-system-architecture) • [Tech Stack](#-technology-stack) • [Getting Started](#-installation--setup) • [API Reference](#-api-endpoints)

---

</div>

## 🌟 Overview

**RentWheels** delivers an end-to-end digital mobility platform bridging customer vehicle reservations with back-office operations:

- **For Customers**: An intuitive, fast interface to explore available cars, filter by transmission, fuel type, seating, and budget, upload digital driver's licenses, configure flexible rental periods, and calculate transparent costs in real time (base rates + mandatory insurance + 18% GST).
- **For Fleet Administrators**: A dedicated operations dashboard providing live business telemetry (daily revenue, active bookings, fleet utilization, overdue alerts), comprehensive vehicle lifecycle management (inventory additions, specification editing, availability toggling), and booking auditing.

---

## 📸 Visual Tour & Screenshots

### 🚘 Customer Booking Portal

<table>
  <tr>
    <td width="50%">
      <h4 align="center">1. Landing Page & Quick Search</h4>
      <img src="docs/screenshots/01-home-hero.png" alt="RentWheels Landing Page" width="100%"/>
      <p align="center"><em>Location-based vehicle search with pickup/drop-off calendar dates and times.</em></p>
    </td>
    <td width="50%">
      <h4 align="center">2. Interactive Vehicle Fleet Catalog</h4>
      <img src="docs/screenshots/02-catalog.png" alt="Fleet Catalog with Filters" width="100%"/>
      <p align="center"><em>Real-time filtering by price range slider, transmission (Auto/Manual), fuel, and seating.</em></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4 align="center">3. Vehicle Specifications & Pricing</h4>
      <img src="docs/screenshots/03-car-details.png" alt="Vehicle Detail View" width="100%"/>
      <p align="center"><em>Comprehensive specs (engine capacity, mileage, airbags, boot space) and daily pricing card.</em></p>
    </td>
    <td width="50%">
      <h4 align="center">4. Checkout & License Verification</h4>
      <img src="docs/screenshots/04-checkout.png" alt="Booking Checkout & DL Upload" width="100%"/>
      <p align="center"><em>Driver's license front/back upload, transparent cost breakdown with insurance & GST.</em></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4 align="center">5. About Us & Leadership</h4>
      <img src="docs/screenshots/05-about.png" alt="About Us" width="100%"/>
      <p align="center"><em>Company mission and leadership team showcase.</em></p>
    </td>
    <td width="50%">
      <h4 align="center">6. Contact & Support Center</h4>
      <img src="docs/screenshots/06-contact.png" alt="Contact & Support" width="100%"/>
      <p align="center"><em>Direct support channels, location directory, and customer service inquiries.</em></p>
    </td>
  </tr>
</table>

### 🧑‍💼 Admin Operations Dashboard

<table>
  <tr>
    <td width="50%">
      <h4 align="center">1. Operations Telemetry Overview</h4>
      <img src="docs/screenshots/07-admin-dashboard.png" alt="Admin Dashboard Overview" width="100%"/>
      <p align="center"><em>Daily revenue, active bookings, fleet utilization percentage, and recent activity timeline.</em></p>
    </td>
    <td width="50%">
      <h4 align="center">2. Fleet Management & Status Tracking</h4>
      <img src="docs/screenshots/08-admin-fleet.png" alt="Fleet Management" width="100%"/>
      <p align="center"><em>Real-time inventory table, availability states, vehicle addition, and direct CRUD operations.</em></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4 align="center">3. Booking Management & Tracking</h4>
      <img src="docs/screenshots/09-admin-bookings.png" alt="Bookings Management" width="100%"/>
      <p align="center"><em>Lifecycle status badges (Confirmed, In Progress, Completed, Pending), export, and filters.</em></p>
    </td>
    <td width="50%">
      <h4 align="center">4. Reports & Business Analytics</h4>
      <img src="docs/screenshots/10-admin-reports.png" alt="Reports & Analytics" width="100%"/>
      <p align="center"><em>Monthly revenue trajectory, average booking values, and vehicle usage rates.</em></p>
    </td>
  </tr>
</table>

---

## ✨ Key Features

### 🛒 Customer Experience
- 🔍 **Dynamic Fleet Catalog**: Instant multi-attribute search across vehicle make, transmission (automatic/manual), fuel type (petrol/diesel/EV), and seating capacity.
- 💰 **Transparent Dynamic Pricing**: Real-time computation reflecting base rate $\times$ duration + mandatory damage waiver insurance + 18% GST with zero hidden fees.
- 🪪 **Digital License Upload**: Secure multipart file handling for front and back images of the driver's license prior to reservation confirmation.
- 💳 **Flexible Payment Selection**: Support for digital workflows including Credit/Debit Cards, UPI, Net Banking, and Pay at Pickup.
- 🧾 **Digital Invoice Generation**: Backend-powered downloadable PDF receipts (via OpenPDF) containing full trip and payment metadata.

### 🏢 Fleet & Operations Management
- 📊 **Executive KPI Metrics**: Real-time tracking of Gross Daily Revenue, Active Reservations, Fleet Utilization (%), and Overdue Returns.
- 🚗 **Fleet Inventory CRUD**: Add new vehicles with comprehensive mechanical specs (engine displacement, mileage, airbag count, boot capacity, sunroof, GPS).
- 🔄 **Live Status Control**: Toggle vehicles between `Available`, `Booked`, and `Maintenance` states.
- 📋 **Order Auditing**: Filter and track reservation histories, customer contacts, pickup locations, and transaction sums.
- 📈 **Business Insights**: Monthly booking distribution graphs, customer retention metrics, and utilization trends.

---

## 🏛️ System Architecture

RentWheels adopts a clean decoupled architecture separating client interfaces, operational dashboards, and backend domain logic:

```mermaid
flowchart TD
    subgraph Clients["Presentation Layer (Client)"]
        UserApp["Customer Web App\n(Next.js 16 + React 19)\nhttp://localhost:3000"]
        AdminApp["Admin Dashboard\n(Next.js 16 + Tailwind)\nhttp://localhost:3002"]
    end

    subgraph Gateway["Next.js Proxy Rewrites"]
        ProxyUser["/api/* -> :8080/api/*"]
        ProxyAdmin["/api/* -> :8080/api/*"]
    end

    subgraph Backend["Application Layer (Spring Boot 3)"]
        CarCtrl["CarController\n/api/cars"]
        BookCtrl["BookingController\n/api/bookings"]
        UserCtrl["UserController\n/api/users"]
        AuthCtrl["AuthController\n/api/auth"]
        PdfGen["OpenPDF Engine\n(Invoice Generation)"]
    end

    subgraph Persistence["Persistence & Storage Layer"]
        JPA["Spring Data JPA / Hibernate"]
        MySQL[("MySQL 8.0 Database\n(car_rental)")]
        FileStorage[("Document Storage\n/uploads/dl/*")]
    end

    UserApp --> ProxyUser --> Backend
    AdminApp --> ProxyAdmin --> Backend

    CarCtrl --> JPA
    BookCtrl --> JPA
    BookCtrl --> PdfGen
    UserCtrl --> JPA
    UserCtrl --> FileStorage
    AuthCtrl --> JPA

    JPA --> MySQL
```

---

## 💻 Technology Stack

| Layer | Technologies | Role / Justification |
| :--- | :--- | :--- |
| **User Frontend** | Next.js 16 (App Router), React 19, TypeScript | High-performance server-side rendering, client transitions, and type safety |
| **Admin Frontend** | Next.js 16, React 19, Recharts, Lucide Icons | Dark-mode operational console with real-time charting and data grids |
| **Styling & UI** | Tailwind CSS v4, Radix UI primitives, `sonner` | Responsive utility styling, accessible dialogs, popovers, and toast feedback |
| **Backend API** | Spring Boot 3.x, Java 17 | Enterprise MVC architecture, RESTful controllers, file upload streams |
| **ORM & Database** | Spring Data JPA, Hibernate, MySQL 8.x | Relational mapping, schema auto-generation, transactional integrity |
| **Document Engine**| OpenPDF (`com.github.librepdf:openpdf`) | Programmatic vector PDF invoice and rental receipt generation |
| **Security & Auth** | Spring Security Crypto (BCrypt), Token Repository | Cryptographic password hashing and session token verification |

---

## 🚀 Installation & Setup

### 📋 Prerequisites

Ensure the following runtimes and tools are installed on your machine:
- **Node.js**: `v18.0.0+` (Node 22 recommended)
- **Package Manager**: `pnpm` (or `npm`)
- **Java Development Kit (JDK)**: `17+` (e.g., OpenJDK / Eclipse Temurin)
- **Maven**: `3.8+` (or included `mvn` wrapper)
- **MySQL Server**: `8.0+` running on localhost:3306

---

### 1️⃣ Database Setup

Create the MySQL database instance:

```sql
CREATE DATABASE car_rental;
```

---

### 2️⃣ Backend Configuration & Startup

1. Open `backend/src/main/resources/application.properties` and verify your MySQL credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/car_rental?createDatabaseIfNotExist=true&useSSL=false
   spring.datasource.username=root
   spring.datasource.password=your_mysql_password
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=false
   server.port=8080
   ```

2. Run the Spring Boot application from the backend directory:
   ```bash
   cd backend
   mvn spring-boot:run
   ```
   *The backend will initialize and listen on `http://localhost:8080`.*

---

### 3️⃣ Customer Frontend Setup

From the repository root:

```bash
# Install dependencies
pnpm install

# Start development server
pnpm run dev
```

*The customer web application will be accessible at `http://localhost:3000` (or `http://localhost:3001` if port 3000 is occupied).*

---

### 4️⃣ Admin Dashboard Setup

You can launch the admin dashboard directly from the root repository or inside `admin/`:

```bash
# Option A: From root repository
pnpm run dev:admin

# Option B: From admin directory
cd admin
pnpm install
pnpm run dev
```

*The admin operational console will be accessible at `http://localhost:3002`.*

---

## 📡 API Endpoints

All backend REST services run on `http://localhost:8080` (and are mirrored via `/api/*` rewrites on the Next.js apps):

### 🚗 Vehicle Fleet Management
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/cars` | Retrieve all available vehicles with pricing and specs |
| `GET` | `/api/cars/{id}` | Fetch detailed specifications for a specific vehicle |
| `POST` | `/api/cars` | Add a new car listing to the fleet (Admin) |
| `PUT` | `/api/cars/{id}` | Update vehicle specs, status, or daily rate |
| `DELETE` | `/api/cars/{id}` | Remove a vehicle from the fleet |

### 📅 Bookings & Invoicing
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/bookings` | List all historical and current reservations |
| `GET` | `/api/bookings/{id}` | Fetch a single reservation by ID |
| `POST` | `/api/bookings` | Create a new customer reservation with pricing calculation |
| `GET` | `/api/bookings/{id}/receipt` | Download generated PDF rental receipt & invoice |

### 👤 Identity & Verification
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Register a new user account with BCrypt password hashing |
| `POST` | `/api/auth/login` | Authenticate credentials and receive session token |
| `GET` | `/api/users` | List registered user profiles |
| `POST` | `/api/users/{id}/dl` | Multipart upload for Driver's License documents (front & back) |

---

## 📁 Project Structure

```plaintext
Car Rental/
├── app/                        # Next.js 16 Customer App (App Router)
│   ├── page.tsx                # Landing page & search banner
│   ├── catalog/                # Vehicle catalog & filter controls
│   │   └── [id]/               # Individual vehicle details & specs
│   ├── checkout/               # Reservation checkout & DL upload
│   ├── booking/confirmation/   # Booking confirmation & receipt retrieval
│   ├── about/                  # Company story & leadership
│   ├── contact/                # Contact and customer support
│   ├── login/ & signup/        # Customer authentication views
│   └── layout.tsx              # Root HTML & styling layout
│
├── components/                 # Reusable UI components (Customer)
│   ├── catalog/                # Car cards, grid, filters, headers
│   ├── checkout/               # Checkout forms, cost calculator
│   ├── ui/                     # Radix UI primitives & design tokens
│   ├── navigation.tsx          # Responsive navbar
│   └── footer.tsx              # Application footer
│
├── admin/                      # Admin Dashboard Next.js Application
│   ├── app/
│   │   ├── page.tsx            # Dashboard overview with KPI cards
│   │   ├── fleet/              # Fleet inventory management
│   │   ├── bookings/           # Reservation tracking & filtering
│   │   ├── customers/          # Customer audit directory
│   │   └── reports/            # Business performance reports
│   └── components/             # Admin sidebar, revenue charts, metrics
│
├── backend/                    # Spring Boot 3 Java Application
│   ├── src/main/java/com/example/carrental/
│   │   ├── controller/         # Car, Booking, User, Auth REST Controllers
│   │   ├── entity/             # JPA Entities (Car, Booking, User, SessionToken)
│   │   └── repository/         # Spring Data JPA Database Repositories
│   └── src/main/resources/     # application.properties & database configs
│
└── docs/screenshots/           # High-resolution production interface gallery
```

---

## 🗺️ Roadmap & Future Enhancements

- [x] Responsive vehicle catalog with dynamic price and spec filtering
- [x] Multi-step checkout with insurance calculation and 18% GST breakdown
- [x] Multipart Driver's License image upload & document verification
- [x] Automated OpenPDF vector receipt generation
- [x] Comprehensive dark-mode admin operations console
- [ ] Payment gateway integration (Stripe / Razorpay webhooks)
- [ ] JWT authentication with role-based access control (RBAC)
- [ ] Real-time vehicle telematics & GPS location tracking
- [ ] Automated SMS / Email reservation confirmations via SendGrid / Twilio
- [ ] Progressive Web App (PWA) offline support

---

## 🤝 Contributing

Contributions to RentWheels are welcome! Please follow these steps:

1. **Fork** the repository.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'feat: add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a **Pull Request**.

---

## 📄 License

This project is open-source software licensed under the [MIT License](LICENSE). Feel free to use, modify, and distribute it with attribution.

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/sparsh-sharma-08">Sparsh Sharma</a> & Contributors</sub>
</div>