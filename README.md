<div align="center">
  <br />
  <h1>Black Mason — Multi-Vendor E-Commerce Platform 🛍️</h1>

  <p align="center">
    <strong>Modern, Role-Based Multi-Vendor Storefront with Customer, Seller &amp; Admin Portals</strong>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/React-19.2-61DAFB.svg?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-8.3-646CFF.svg?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Redux_Toolkit-2.13-764ABC.svg?style=for-the-badge&logo=redux&logoColor=white" alt="Redux Toolkit" />
    <img src="https://img.shields.io/badge/MUI-9.4-007FFF.svg?style=for-the-badge&logo=mui&logoColor=white" alt="Material UI" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4.svg?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/Spring_Boot-4.1-6DB33F.svg?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
    <img src="https://img.shields.io/badge/Java-25-ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 25" />
    <img src="https://img.shields.io/badge/PostgreSQL-42.7-4169E1.svg?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Auth-JWT-black.svg?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT Auth" />
  </p>

  <p align="center">
    <a href="#-quick-start--local-development">Quick Start</a> •
    <a href="#-frontend-architecture">Frontend Architecture</a> •
    <a href="#-system-portals--routes">Portals &amp; Routes</a> •
    <a href="#-redux-state-management">State Management</a> •
    <a href="#%EF%B8%8F-backend-functionality">Backend API</a> •
    <a href="#-security--access-control">Security</a> •
    <a href="#-frequently-asked-questions-faq">FAQ</a>
  </p>
  <br />
</div>

---

**Black Mason** is a full-stack, role-based multi-vendor e-commerce platform delivering three dedicated experiences — a **Customer Storefront**, a **Seller Portal**, and an **Admin Dashboard**. The project is powered by a **React 19 + TypeScript + Redux Toolkit** frontend paired with a **Spring Boot + PostgreSQL** REST API.

> **Frontend-First Showcase.** Primary development in this repository focuses on the `Frontend/` application — responsive UI architecture, multi-portal routing, Redux Toolkit state management, Formik/Yup form workflows, and seamless REST API integration.

---

## ⚡ Quick Start & Local Development

Run the frontend and backend independently or side by side:

| Service | Directory | Command | Default URL |
| :--- | :--- | :--- | :--- |
| **Frontend (Dev Server)** | `Frontend/` | `npm install && npm run dev` | `http://localhost:5173` |
| **Frontend (Type-Check & Build)** | `Frontend/` | `npm run build` | `Frontend/dist/` |
| **Frontend (Lint)** | `Frontend/` | `npm run lint` | — |
| **Frontend (Preview Build)** | `Frontend/` | `npm run preview` | `http://localhost:4173` |
| **Backend (Spring Boot)** | `ecomm/ecomm/` | `./mvnw spring-boot:run` | `http://localhost:8080` |

### 💻 Local Development Quickstart

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Gurmeet-GSK/ecomm.git
   cd ecomm
   ```
2. **Start the Frontend**:
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```
3. **Start the Backend** *(optional if testing against a hosted API)*:
   ```bash
   cd ecomm/ecomm
   ./mvnw spring-boot:run
   ```
4. **Prerequisites**:
   - **Node.js** & **npm** for the Vite/React frontend.
   - **Java 25** & **Maven** for the Spring Boot backend.
   - **PostgreSQL** database, plus **Razorpay** / **Stripe** keys (payments) and **SMTP** credentials (email/OTP) configured in the backend.

---

## 🎨 Frontend Architecture

The frontend (`Frontend/`) is built with modern React 19, strict TypeScript, Material UI, Tailwind CSS v4, and Redux Toolkit.

### Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework & Language** | React 19.2, TypeScript 6.0 | Component-driven, type-safe UI |
| **Build Tool & Linter** | Vite 8.3, `oxlint` | Fast HMR dev server, production bundling, linting |
| **State Management** | Redux Toolkit 2.13, React Redux 9.3 | Centralized async thunks & portal state |
| **Routing** | React Router DOM 7.18 | Multi-portal SPA routing & protected route guards |
| **UI & Styling** | Material UI 9.4, Tailwind CSS 4.3, Emotion / Styled Components | Component library, custom theming & utility styling |
| **Forms & Validation** | Formik 2.4, Yup 1.7 | Structured forms with schema validation |
| **Networking** | Axios 1.20 | REST API client (`src/config/Api.ts`) |
| **UI Extras** | `@mui/x-date-pickers`, `react-slick`, `dayjs` | Date pickers, carousels, date formatting |

### Directory Structure

```text
Frontend/src/
├── customer/            # Customer storefront (Navbar, Home, Product, Cart, Checkout, Account, Wishlist, Review, Auth, BecomeSeller)
├── seller/              # Seller portal (SellerDrawerList, Dashboard, Products, Orders, Payment, Account)
├── admin/               # Admin dashboard (Dashboard, Sellers, Coupon, HomePage management)
├── State/               # Redux Toolkit store & 15 feature slices (global, customer, seller, admin)
├── Routes/              # SellerRoutes.tsx & protected SellerRoute.tsx guard
├── config/              # Axios API instance & base configuration (Api.ts)
├── Theme/               # Custom Material UI theme (customTheme.ts)
├── data/                # Category hierarchies (levelTwo / levelThree), filters & HomeCategories
├── types/               # Shared TypeScript interfaces & domain models
└── Util/                # Helper utilities
```

---

## 🧭 System Portals & Routes

All application routes are orchestrated in [`Frontend/src/App.tsx`](Frontend/src/App.tsx) and wrapped with the custom MUI `ThemeProvider` and global `Navbar`:

| Portal | Route Path | Description |
| :--- | :--- | :--- |
| **Customer** | `/` | Storefront home page with category grids, deals & carousels |
| **Customer** | `/login` | Customer authentication flow |
| **Customer** | `/products` • `/products/:category` | Product catalog listing with filtering & category views |
| **Customer** | `/product-details/:categoryId/:name/:productId` | Detailed product view |
| **Customer** | `/reviews/:productId` | Product ratings & customer reviews |
| **Customer** | `/cart` • `/wishlist` | Shopping cart & saved wishlist management |
| **Customer** | `/checkout` • `/payment-success/:orderId` | Checkout flow & payment confirmation |
| **Customer** | `/account/*` | Customer profile, addresses & order history |
| **Customer** | `/become-seller` | Seller onboarding & registration flow |
| **Seller** *(Protected)* | `/seller/*` | Seller dashboard, products, orders, payments & account (`SellerRoute` guard) |
| **Admin** | `/admin/*` | Platform dashboard, seller management, coupons & homepage configuration |

---

## 📦 Redux State Management

Global application state is managed via **Redux Toolkit** in `Frontend/src/State/`:

| Scope | Files / Slices | Responsibility |
| :--- | :--- | :--- |
| **Core** | `Store.ts`, `AuthSlice.ts` | Root store configuration, typed hooks (`useAppDispatch`, `useAppSelector`), user auth & profile |
| **Customer** | `ProductSlice.ts`, `cartSlice.ts`, `orderSlice.ts`, `wishlistSlice.ts`, `couponSlice.ts`, `customerSlice.ts` | Catalog browsing, cart operations, orders, wishlist, coupons & home categories |
| **Seller** | `sellerSlice.ts`, `sellerAuthSlice.ts`, `sellerProductSlice.ts`, `sellerOrderSlice.ts`, `transactionSlice.ts` | Seller auth/profile, inventory CRUD, order fulfillment & transaction reports |
| **Admin** | `adminSlice.ts`, `DealSlice.ts` | Admin management operations & promotional deals |

---

## ⚙️ Backend Functionality

The backend (`ecomm/ecomm/`) is a **Spring Boot 4.1.1 (Java 25)** REST API backed by **PostgreSQL** and **Spring Data JPA**.

### Core Technologies
- **Framework:** Spring Boot WebMVC, Spring Data JPA, Spring Security, Spring Validation
- **Database:** PostgreSQL (`42.7.3`)
- **Authentication:** `jjwt` (`0.13.0`) stateless JWT authentication
- **Integrations:** Razorpay (`1.4.10`), Stripe (`33.4.2`), Spring Boot Starter Mail (OTP & notifications)
- **Utilities:** Lombok, OkHttp, Apache Commons Text

### REST Controllers (`com.gsk.controller`)

| Domain | Controllers |
| :--- | :--- |
| **Auth & Users** | `AuthController`, `UserController`, `CustomerController` |
| **Catalog & Storefront** | `ProductController`, `ReviewController`, `HomeController`, `HomeCategoryController`, `DealController` |
| **Shopping & Payments** | `CartController`, `WishlistController`, `OrderController`, `PaymentController` |
| **Seller Operations** | `SellerController`, `SellerProductController`, `SellerOrderController`, `TransactionController` |
| **Admin Operations** | `AdminController`, `AdminCouponController` |

### Backend Package Structure
`ecomm/ecomm/src/main/java/com/gsk/` is organized into `config`, `controller`, `domain`, `exceptions`, `modal`, `repository`, `request`, `response`, `service`, and `utils`.

---

## 🔐 Security & Access Control

- **JWT-Based Authentication**: Both customer and seller sessions use stateless JSON Web Tokens issued by the backend (`JwtProvider`) and validated on each request (`JwtTokenValidator`).
- **Role-Separated Token Storage**: The frontend stores `customer_jwt`, `seller_jwt`, and `role` in `localStorage` and automatically hydrates the active user or seller profile on app mount.
- **Protected Seller Routes**: `/seller/*` is guarded by `SellerRoute` in [`Frontend/src/App.tsx`](Frontend/src/App.tsx). Authenticated sellers visiting `/login` or `/become-seller` are automatically redirected to `/seller`.
- **Spring Security Configuration**: Centralized security filter chain and CORS/access rules live in `com.gsk.config.AppConfig`.

---

## 🛠️ Developer Workflow & Documentation

- **Change Tracking**: All project updates, refactors, and verification steps are logged in [`PROJECT_CHANGELOG.md`](PROJECT_CHANGELOG.md).
- **Suggestions & Improvements**: See [`SUGGESTIONS.md`](SUGGESTIONS.md) for documented improvement notes.
- **Frontend Verification**: Run `npm run build` (`tsc -b && vite build`) and `npm run lint` (`oxlint`) inside `Frontend/` before committing.
- **Backend Package Note**: Java source files live under `com.gsk`, while `ecomm/ecomm/pom.xml` currently retains `com.priyanshu` as its Maven `groupId`.

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><strong>💻 Can I run only the Frontend?</strong></summary>
<br />
Yes. Navigate to <code>Frontend/</code>, run <code>npm install && npm run dev</code>, and open <code>http://localhost:5173</code>. Full dynamic flows (auth, products, cart, orders, payments) require the Spring Boot backend or a configured API endpoint in <code>Frontend/src/config/Api.ts</code>.
</details>

<details>
<summary><strong>💳 Which payment gateways are supported?</strong></summary>
<br />
The backend includes dependencies and integration support for both <strong>Razorpay</strong> and <strong>Stripe</strong>, paired with the frontend checkout and <code>/payment-success/:orderId</code> routes.
</details>

<details>
<summary><strong>🔑 How does Seller vs Customer authentication work?</strong></summary>
<br />
The frontend maintains separate token lookups for customers (<code>customer_jwt</code>) and sellers (<code>seller_jwt</code> / <code>jwt</code> with <code>role === "ROLE_SELLER"</code>). Seller routes under <code>/seller/*</code> are protected via the <code>SellerRoute</code> component.
</details>

<details>
<summary><strong>🗄️ What database does the backend use?</strong></summary>
<br />
The Spring Boot backend is configured for <strong>PostgreSQL</strong> using Spring Data JPA (Hibernate).
</details>

---

<div align="center">
  <p>Built by <strong>Gurmeet-GSK</strong></p>
  <p>
    <a href="https://github.com/Gurmeet-GSK/ecomm">GitHub Repository</a> •
    <a href="PROJECT_CHANGELOG.md">Changelog</a>
  </p>
</div>
