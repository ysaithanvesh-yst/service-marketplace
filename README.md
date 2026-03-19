# Multi Client Service Marketplace Platform

A production-ready service marketplace where customers can book services from various merchants.

## Features
- **User Roles**: Admin, Merchant, Customer.
- **Merchant Dashboard**: Service CRUD, image uploads, booking management.
- **Customer Interface**: Search, filter, detailed views, and booking.
- **Booking System**: State management for bookings (Pending, Confirmed, Completed).
- **Payment Integration**: Stripe Checkout for secure transactions.
- **Reviews**: Customer rating and review system.
- **Admin Panel**: Global statistics and user management.

## Tech Stack
- **Frontend**: React.js, Tailwind CSS, Framer Motion, Lucide icons.
- **Backend**: Node.js, Express.js.
- **Database**: MongoDB (Mongoose).
- **Auth**: JWT with Cookie-based persistence.
- **Payments**: Stripe.
- **Cloud Storage**: Cloudinary (for service images).

## Getting Started

### Prerequisites
- Node.js installed on your machine.
- MongoDB (Local or Atlas).
- Cloudinary Account (for API keys).
- Stripe Account (for API keys).

### Backend Setup
1. Navigate to `/server`.
2. Install dependencies: `npm install`.
3. Create a `.env` file (template provided in `server/.env`).
4. Add your MongoDB URI, JWT Secret, Cloudinary keys, and Stripe keys.
5. Start the server: `npm run dev`.

### Frontend Setup
1. Navigate to `/client`.
2. Install dependencies: `npm install`.
3. Start the development server: `npm run dev`.
4. Open `http://localhost:5173`.

## UI Design
The platform features a modern, "Glassmorphic" design with:
- **Font**: Outfit (Google Fonts).
- **Colors**: Indigo Primary with Slate/Zinc accents.
- **Animations**: Subtle entry animations using Framer Motion.
- **Responsiveness**: Fully optimized for mobile and desktop.

---
Built with ❤️ by your Senior Full Stack Engineering Partner.
