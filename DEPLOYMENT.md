# Fasika Farmers' Connect Frontend

A modern React-based web application connecting farmers with buyers, built with Vite, React Router, and Tailwind CSS.

## 🚀 Deployment on Netlify

This project is configured for easy deployment on Netlify.

### Option 1: Deploy via Netlify UI (Recommended)

1. **Push your code to GitHub/GitLab/Bitbucket**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

2. **Connect to Netlify**
   - Go to [Netlify](https://app.netlify.com/)
   - Click "Add new site" → "Import an existing project"
   - Choose your Git provider and select this repository
   - Netlify will auto-detect the settings from `netlify.toml`
   - Click "Deploy site"

### Option 2: Deploy via Netlify CLI

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify**
   ```bash
   netlify login
   ```

3. **Initialize and Deploy**
   ```bash
   netlify init
   netlify deploy --prod
   ```

### Option 3: Drag and Drop

1. **Build the project locally**
   ```bash
   npm install
   npm run build
   ```

2. **Deploy the `dist` folder**
   - Go to [Netlify Drop](https://app.netlify.com/drop)
   - Drag and drop the `dist` folder

## 🛠️ Local Development

### Prerequisites
- Node.js 18 or higher
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
fasika-farmers-connect-frontend/
├── public/              # Static assets
│   └── _redirects      # Netlify redirect rules
├── src/
│   ├── components/     # Reusable UI components
│   ├── layouts/        # Layout components
│   ├── pages/          # Page components
│   │   ├── public/     # Public pages (Landing, Login, Register)
│   │   ├── farmer/     # Farmer dashboard pages
│   │   ├── buyer/      # Buyer dashboard pages
│   │   ├── admin/      # Admin dashboard pages
│   │   └── common/     # Shared pages
│   ├── App.jsx         # Main app component with routing
│   └── index.css       # Global styles
├── netlify.toml        # Netlify configuration
├── vite.config.js      # Vite configuration
└── tailwind.config.js  # Tailwind CSS configuration
```

## 🔧 Configuration Files

### netlify.toml
Contains build settings and redirect rules for client-side routing support.

### public/_redirects
Fallback redirect configuration for React Router SPA support.

## 🌐 Environment Variables

If your app requires environment variables, create a `.env` file locally and add them in Netlify:
- Go to Site settings → Environment variables
- Add your variables (e.g., `VITE_API_URL`)

## 📝 Features

- **Landing Page**: Public-facing homepage
- **Authentication**: Login and registration
- **Farmer Dashboard**: Manage listings, view weather, market prices
- **Buyer Dashboard**: Browse marketplace, manage orders
- **Admin Dashboard**: User and listing management
- **Responsive Design**: Mobile-friendly UI with Tailwind CSS
- **Client-side Routing**: React Router with proper SPA support

## 🐛 Troubleshooting

### Build Fails on Netlify
- Ensure Node version is 18 or higher (configured in `netlify.toml`)
- Check that all dependencies are in `package.json`
- Review build logs for specific errors

### 404 Errors on Page Refresh
- Verify `netlify.toml` and `public/_redirects` are present
- Check that redirects are properly configured

### Styling Issues
- Ensure Tailwind CSS is properly configured
- Check that PostCSS is processing correctly

## 📄 License

This project is private and proprietary.
