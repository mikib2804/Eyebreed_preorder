# EYEBREED — E-Commerce & Pre-Order Platform

<p align="center">
  **A modern e-commerce experience built for the Eyebreed fashion brand.**
  <br />
  A full-stack shopping platform featuring product management, pre-orders, secure checkout, and a dedicated administration system.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-Framework-black?style=for-the-badge&logo=next.js" />
  <img src="https://img.shields.io/badge/TypeScript-Language-3178C6?style=for-the-badge&logo=typescript" />
  <img src="https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma" />
  <img src="https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe" />
</p>

---

## 📖 Overview

**Eyebreed** is a full-stack e-commerce platform developed for a fashion brand, designed to provide a premium online shopping experience while giving administrators complete control over the store.

The platform combines a customer-facing storefront with a dedicated management dashboard, supporting product catalogs, promotional campaigns, pre-order workflows, order management, and payment processing.

Built with a focus on scalability, maintainability, and user experience, the application brings the essential operations of an online fashion business into one centralized system.

## ✨ Key Features

### 🛍️ E-Commerce Experience
- Modern and responsive storefront.
- Dynamic product catalog and product management.
- Product images and detailed product information.
- Shopping cart and checkout experience.
- Customer registration and authentication.
- Customer profiles and order history.

### 📦 Pre-Order System
- Dedicated pre-order shopping experience.
- Pre-order availability notifications.
- Estimated delivery information.
- Dedicated pre-order management for administrators.
- Clear communication of pre-order policies.

### 💳 Payment Integration
- Stripe checkout integration.
- Payment success and failure handling.
- Checkout configuration for testing and production.
- Order processing and payment status management.

### 🎯 Promotions & Discounts
- Configurable discount campaigns.
- Multi-item promotional offers.
- Second-item discount functionality.
- Free-shipping promotional rules.
- Centralized discount management.

### ⚙️ Administration Dashboard
- Create, edit, and manage products.
- Upload and manage product images.
- Manage customer orders.
- Track shipped and unshipped orders.
- Dedicated pre-order management.
- Configure shipping prices and promotional rules.
- Manage customer contact messages.
- Maintenance mode and website availability controls.

### 👤 Customer Management
- User authentication and persistent sessions.
- Customer profiles.
- Personal order history.
- Marketing opt-in preferences.
- Automated transactional email notifications.

### 📧 Communication & Integrations
- Email notifications through SMTP / email services.
- Registration and order confirmation emails.
- Payment failure notifications.
- Promotional announcements for subscribed customers.
- WhatsApp customer communication integration.
- Instagram Graph API integration.

## 🏗️ Architecture

The application follows a full-stack architecture built around Next.js, with database access managed through Prisma.

```mermaid
flowchart TD
    A[Customer] --> B[Next.js Storefront]
    B --> C[Application Server]
    C --> D[Prisma ORM]
    D --> E[(Database)]

    C --> F[Stripe API]
    C --> G[Email Service]
    C --> H[Instagram Graph API]
    C --> I[WhatsApp Integration]

    J[Administrator] --> K[Admin Dashboard]
    K --> C
    C --> E
```

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Full-stack web framework |
| React | User interface |
| TypeScript | Type-safe development |
| Prisma | Database ORM |
| Stripe | Payment processing |
| Instagram Graph API | Social media integration |
| SMTP / Resend | Email notifications |
| WhatsApp API Links | Customer communication |

## 🎨 Design & User Experience

The platform uses a premium visual identity inspired by the Eyebreed brand.

Design principles include:

- Luxury-inspired brown and neutral color palette.
- Responsive layouts for desktop and mobile.
- Clean typography and consistent spacing.
- Interactive product experiences.
- Smooth transitions and loading states.
- Accessible interface elements.
- Consistent design language across storefront and administration.

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- A configured database supported by the Prisma schema
- Stripe account for payment integration

### 1. Clone the repository

```bash
git clone https://github.com/mikib2804/Eyebreed_preorder.git

cd Eyebreed_preorder
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root.

Example configuration:

```env
DATABASE_URL="your_database_connection_string"

STRIPE_SECRET_KEY="your_stripe_secret_key"
STRIPE_PUBLISHABLE_KEY="your_stripe_publishable_key"
STRIPE_WEBHOOK_SECRET="your_webhook_secret"
STRIPE_CHECKOUT_ENABLED=false

INSTAGRAM_USER_ID="your_instagram_user_id"
INSTAGRAM_ACCESS_TOKEN="your_instagram_access_token"
INSTAGRAM_GRAPH_API_VERSION="v24.0"

RESEND_API_KEY="your_resend_api_key"
```

Additional environment variables may be required depending on the enabled integrations.

**Important:** Never commit real API keys, passwords, database credentials, or other secrets to GitHub.

### 4. Configure the database

Generate the Prisma client:

```bash
npx prisma generate
```

Apply database migrations:

```bash
npx prisma migrate deploy
```

For local development, use:

```bash
npx prisma migrate dev
```

### 5. Start the development server

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

### 6. Build for production

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

## 🌐 Deployment

The project is designed to support production deployment with a dedicated application domain.

Production deployment considerations include:

- Environment-specific configuration.
- Database connectivity and migrations.
- Secure Stripe production credentials.
- HTTPS and domain configuration.
- Persistent application data.
- Server-side payment verification.
- Secure management of application secrets.

## 🔐 Security Considerations

- Keep sensitive environment variables server-side.
- Validate payment events through Stripe webhooks.
- Enforce authorization for administrative operations.
- Validate customer input on the server.
- Protect customer and order information.
- Never expose private API credentials in client-side code.

## 👨‍💻 Developer

**Michael Banker**

Full-Stack Engineer | React, Next.js, Node.js & TypeScript

- GitHub: [@mikib2804](https://github.com/mikib2804)
- Project: [Eyebreed Official](https://eyebreedofficial.com/)

---

<p align="center">
  **EYEBREED**
  <br />
  Built with passion, technology, and attention to detail.
</p>
