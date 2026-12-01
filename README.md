<div align="center">

# 🏠 HomeConnect

**A modern, high-performance real estate & property management platform.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-00C853?style=for-the-badge&logo=vercel&logoColor=white)](https://homeconnecteub.vercel.app/)
[![Frontend Repo](https://img.shields.io/badge/Frontend_Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alifur-rahman/home-connect)
[![Backend Repo](https://img.shields.io/badge/Backend_Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alifur-rahman/home-connect-server)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[🌐 Live Site](https://homeconnecteub.vercel.app/) · [💻 Frontend](https://github.com/alifur-rahman/home-connect) · [🗄 Backend](https://github.com/alifur-rahman/home-connect-server) · [👤 Author](https://github.com/alifur-rahman)

</div>

---

## 📖 About The Project

**HomeConnect** is a performant and aesthetically modern web application built for the real estate and property management market. It provides a seamless experience for property owners to list and manage their properties, and for renters to find, apply for, and manage rental agreements.

Built on the **Next.js App Router**, the frontend is optimized for speed, SEO, and developer experience — delivering a polished, production-grade experience across every device.

> **Live Demo:** [https://homeconnecteub.vercel.app/](https://homeconnecteub.vercel.app/)
>
> **Repositories:** [Frontend](https://github.com/alifur-rahman/home-connect) · [Backend](https://github.com/alifur-rahman/home-connect-server)

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| ⚡ **Performance & SEO** | Server-Side Rendering (SSR) and Static Site Generation (SSG) for fast loads and optimal search visibility. |
| 🗺 **Interactive Property Map** | `react-leaflet` powered maps to browse listings geographically. |
| 🎨 **Accessible UI** | Radix UI primitives ensure WCAG-compliant, fully customizable components. |
| ✍️ **Robust Forms** | `react-hook-form` + `zod` validation for error-proof authentication, listings, and payments. |
| 🔍 **Advanced Search** | Filter properties by location, price, type, and rental status. |
| 📱 **Responsive Design** | Fluid layouts via Tailwind CSS across desktop, tablet, and mobile. |
| 👤 **Role-Based UI** | Dynamic dashboards and navigation for owners vs. renters. |
| 💳 **Secure Payments** | Stripe integration for seamless rent and transaction handling. |

---

## 🛠 Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | Next.js 15 (App Router) |
| **Language** | TypeScript |
| **UI Library** | React 19 |
| **Styling** | Tailwind CSS, Radix UI, `clsx`, `tailwind-merge` |
| **Forms & Validation** | react-hook-form, Zod |
| **State Management** | Redux Toolkit, React Redux |
| **Data Fetching** | TanStack Query, Axios |
| **Maps** | Leaflet, react-leaflet |
| **Payments** | Stripe |
| **Auth / Backend** | Firebase, Socket.IO |
| **Rich Text & Docs** | TipTap, jsPDF, html-to-image |
| **Charts & UI Extras** | Recharts, Embla Carousel, Framer Motion |
| **Icons** | Lucide React, React Icons |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **npm** or **yarn**

### 1. Clone the Repository

```bash
git clone https://github.com/alifur-rahman/home-connect.git
cd home-connect
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the root directory:

```bash
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000/api/v1
```

> The backend source is available at [home-connect-server](https://github.com/alifur-rahman/home-connect-server).

### 4. Run the Development Server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the app.

---

## 📂 Folder Structure

```bash
home-connect/
├── public/                 # Static assets (images, favicon)
├── src/
│   ├── app/                # Next.js App Router (routes & pages)
│   │   ├── (auth)/         # Authentication route groups
│   │   ├── properties/     # Property listing & detail pages
│   │   └── rentals/        # Rent management pages
│   ├── components/         # Reusable UI components
│   │   ├── ui/             # Radix UI wrapper components
│   │   └── layout/         # Navbar, Header, Footer
│   ├── hooks/              # Custom React hooks
│   ├── services/           # API communication logic
│   ├── store/              # Redux Toolkit slices & store
│   ├── styles/             # Global styles
│   └── utils/              # Utility helpers
├── package.json
└── tsconfig.json
```

---

## 👤 Author

**Alifur Rahman**

- 🌐 **GitHub:** [https://github.com/alifur-rahman](https://github.com/alifur-rahman)
- 💻 **Frontend Repository:** [https://github.com/alifur-rahman/home-connect](https://github.com/alifur-rahman/home-connect)
- 🗄 **Backend Repository:** [https://github.com/alifur-rahman/home-connect-server](https://github.com/alifur-rahman/home-connect-server)
- 🚀 **Live Project:** [https://homeconnecteub.vercel.app/](https://homeconnecteub.vercel.app/)

---

<div align="center">

**⭐ If you like this project, consider giving it a star! ⭐**

</div>
# home-connect
