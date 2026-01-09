# Admin Panel

A modern, responsive admin dashboard for managing customers and orders with a clean UI.

## Features

✨ **Modern UI Design**
- Light, professional color scheme
- Responsive design for all devices
- Smooth animations and transitions

👥 **Customer Management**
- View all customers with detailed information
- Add new customers with invoice tracking
- Display customer details in comprehensive table

📊 **Order Management**
- Add multiple orders per customer
- Track quantities, sources, and destinations
- Calculate totals and dues automatically

📱 **Additional Features**
- WhatsApp integration for sharing invoices
- PDF download functionality
- CSV export support
- Responsive mobile layout

## Project Structure

```
html-admin-panel/
├── index.html              # Dashboard
├── pages/
│   ├── login.html         # Login page
│   └── users.html         # Customer management
├── assets/
│   ├── css/
│   │   └── style.css      # Global styles
│   └── js/
│       ├── app.js         # Authentication
│       └── mangal.js      # Utilities
└── README.md
```

## Setup

1. **Clone/Download** the project
2. **Start Backend Server** on port 3000
3. **Open in Browser**:
   - Login: `http://localhost:3000` → navigate to admin panel
   - Dashboard: `pages/index.html`
   - Users: `pages/users.html`

## Hosting Options

### Option 1: Vercel (Recommended - Free)
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel
```
- Link: vercel.com
- Free tier includes SSL, CDN
- Automatic deployments from Git

### Option 2: GitHub Pages (Free)
```bash
# Push to GitHub
git init
git add .
git commit -m "Initial commit"
git push origin main
```
- Go to repo Settings → Pages
- Select main branch
- Access at: `username.github.io/repo-name`
- ⚠️ Note: Backend API must be external (uses CORS)

### Option 3: Netlify (Free)
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy
```
- Link: netlify.com
- Easy drag-and-drop deployment
- Automatic SSL & CDN

### Option 4: Traditional Hosting (Paid)
**Providers**: Bluehost, Hostinger, NameCheap, AWS

```bash
# Via FTP/SFTP
- Upload html-admin-panel/ folder to public_html/
- Access via: yourdomain.com
```

### Option 5: Docker (Self-hosted)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

## Production Checklist

Before going live:

- [ ] Update backend API URL (change `localhost:3000` to production URL)
- [ ] Enable HTTPS on backend
- [ ] Set up CORS properly
- [ ] Add environment variables for sensitive data
- [ ] Test all API endpoints
- [ ] Enable caching headers
- [ ] Add error handling/logging
- [ ] Test on mobile devices
- [ ] Set up database backups

## Environment Setup

Create `.env` file for production:

```
VITE_API_URL=https://your-api.com/api
VITE_APP_NAME=Admin Panel
```

Update API calls in JavaScript:

```javascript
const API_URL = process.env.VITE_API_URL || 'http://localhost:3000/api';

const res = await fetch(`${API_URL}/customers/get-customers`);
```

## Quick Deployment Steps

### Deploy to Vercel (Easiest)
```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Login to Vercel
vercel login

# 3. Deploy
cd html-admin-panel
vercel

# 4. Follow prompts and confirm deployment
```
✅ Your app will be live in seconds!

### Deploy to Netlify
```bash
# 1. Connect GitHub repo
# 2. Go to netlify.com → New site from Git
# 3. Select your repository
# 4. Deploy settings: Build command (leave empty), Publish directory: ./
# 5. Click Deploy
```

### Deploy to cPanel Hosting
```bash
# 1. Upload via FTP to public_html/
# 2. Update API URL in JavaScript files
# 3. Access via yourdomain.com
```

## CORS Configuration (If Backend Needed)

Add to your backend (Node.js/Express):

```javascript
const cors = require('cors');
app.use(cors({
  origin: ['https://yourdomain.com', 'http://localhost:3000'],
  credentials: true
}));
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/customers/get-customers` | Fetch all customers |
| POST | `/api/customers/add-customer` | Add new customer |

### Request Body (Add Customer)

```json
{
  "name": "John Doe",
  "invoiceNo": "INV001",
  "quantity": "10",
  "source": "Delhi",
  "destination": "Mumbai",
  "emailMobile": "john@example.com",
  "price": "100",
  "totalAmount": "1000",
  "paidAmount": "800",
  "dues": "200",
  "date": "2026-01-09"
}
```

## Usage

### Login
1. Navigate to `login.html`
2. Enter email and password
3. Click Login

### Add Customer
1. Click **+ Add Users** button
2. Fill in all fields
3. Click **Submit**
4. Data syncs with backend API

### View Details
- Click on any row to view order details
- Add multiple orders per customer
- Track payment status

### Export Data
- 📥 Download as PDF
- 📄 Export as CSV
- 📊 Export as Excel

## Color Scheme

- **Primary**: #667eea (Purple)
- **Success**: #28a745 (Green)
- **Background**: #f8f9fa (Light Gray)
- **Text**: #495057 (Dark Gray)

## Browser Support

✅ Chrome / Edge / Firefox / Safari
✅ Desktop & Mobile

## Notes

- Table has horizontal scroll for large datasets
- Responsive sidebar collapses on mobile
- All prices displayed in ₹ (Indian Rupee)
- Forms validate required fields

---

**Version**: 1.0  
**Last Updated**: January 9, 2026

**Live url** :https://radiant-toffee-d0337f.netlify.app/pages/users
