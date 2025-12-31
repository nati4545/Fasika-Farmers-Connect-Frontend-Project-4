# Fasika Farmers' Connect (Frontend Prototype)

This is a **Frontend Prototype** for the Fasika Farmers' Connect platform, built to replicate the designs from Google Stitch. It provides a comprehensive interface for Farmers, Buyers, and Administrators to interact within an agricultural ecosystem.

## 🚀 Features

- **Public Landing Page**: Modern, responsive design with hero, features, and testimonials.
- **Authentication**: Login and Registration screens with role selection (Farmer/Buyer).
- **Farmer Dashboard**:
  - Overview with Real-time Charts (Recharts) & KPIs.
  - Listings Management (Add/Edit/Delete products).
  - Weather Insights (7-day forecast, planting advisory).
  - Market Prices (Live commodity trends).
- **Buyer Dashboard**:
  - Overview of orders and spend.
  - Marketplace Search with filters.
- **Admin Dashboard**:
  - System health monitoring.
  - User management.
- **Shared Features**: Dark mode support, Settings page, Responsive Sidebar.

## 🛠️ Tech Stack

- **Framework**: React 18 (Vite)
- **Styling**: Tailwind CSS v3.4 + clsx + tailwind-merge
- **Routing**: React Router DOM v6
- **Icons**: Lucide React
- **Charts**: Recharts
- **Components**: Custom, reusable components (Card, Button, Input, Modal).

## 📦 Setup & Installation

1.  **Clone the repository** (if applicable) or navigate to the project folder.
2.  **Install dependencies**:
    ```bash
    npm install
    ```
3.  **Run Development Server**:
    ```bash
    npm run dev
    ```
    Open [http://localhost:5173](http://localhost:5173) in your browser.

## 🚢 Deployment

This project is optimized for deployment on **Vercel** or **Netlify**.

### Deploy on Vercel
1.  Push the code to GitHub.
2.  Import the project in Vercel.
3.  Vercel will automatically detect Vite and set the build command (`npm run build`) and output directory (`dist`).
4.  Deploy!

### Deploy on Netlify
1.  Push to GitHub.
2.  New Site from Git -> Select Repository.
3.  Build Command: `npm run build`
4.  Publish Directory: `dist`
5.  Deploy Site.

_Note: If you encounter routing issues on refresh (404s), add a `_redirects` file in `public/` with content: `/* /index.html 200`._

## 🎨 Customization

- **Colors**: Edit `tailwind.config.js` and `src/index.css` (CSS variables) to change the theme.
- **Data**: All data is currently mocked in the components (e.g., `src/data` or within component files). Connect to an API by replacing these arrays with `fetch` calls.

## 📱 Accessibility

- Semantic HTML tags used throughout.
- ARIA labels and roles where appropriate.
- High contrast colors for readability (Dark Mode optimized).
