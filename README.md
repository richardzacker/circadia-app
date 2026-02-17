# 🏢 Circadia Order & Project Management App

A comprehensive web application for managing furniture installation orders, projects, vendors, documents, and punch lists. Built for commercial workspace installation teams.

## ✨ Features

### 📦 Order Management
- Track manufacturer orders with tracking numbers
- Monitor shipments and arrival dates
- Store carrier information and support contacts
- Real-time status updates (Ordered → In Transit → Delivered)

### 🏗️ Project Management
- Visual project timelines with color-coded calendar
- Master calendar view consolidating all projects
- Track project status (Planning → Active → Closed)
- Client information and date ranges

### 👥 Vendor Directory
- Comprehensive subcontractor and vendor database
- Contact information with click-to-call phone numbers
- Categorized by service type (Delivery, Installation, Electrical, etc.)
- Easy add/edit/remove functionality

### 📄 Document Repository
- Centralized storage for CAD drawings, schedules, and plans
- Filter by project and search by filename
- Support for PDF, DWG, XLSX, DOCX, and image files
- File metadata with upload dates and sizes

### ✅ Punch List
- Track deficiencies and field corrections
- Photo attachments for visual documentation
- Status workflow (Open → In Progress → Resolved)
- Filter by project and status with quick stats

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended - Free Forever)

1. **Fork or clone this repository**
   ```bash
   git clone https://github.com/yourusername/circadia-app.git
   cd circadia-app
   ```

2. **Push to your GitHub account**
   ```bash
   git remote set-url origin https://github.com/YOURUSERNAME/circadia-app.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository Settings
   - Click "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Choose `main` branch and `/ (root)` folder
   - Click Save

4. **Access your app**
   - Your app will be live at: `https://YOURUSERNAME.github.io/circadia-app/`
   - Wait 1-2 minutes for the first deployment

### Option 2: Netlify

1. **Drag and drop deployment**
   - Go to [app.netlify.com/drop](https://app.netlify.com/drop)
   - Drag the entire `circadia-app` folder onto the page
   - Get instant URL

### Option 3: Vercel

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   cd circadia-app
   vercel
   ```

### Option 4: Run Locally

Simply open `index.html` in any modern web browser. No server required!

## 📱 Progressive Web App

This app can be installed on mobile devices:
- **iOS**: Open in Safari → Share → "Add to Home Screen"
- **Android**: Open in Chrome → Menu → "Install App"

## 🔒 Data Storage

All data is stored locally in your browser using `localStorage`. This means:
- ✅ No server costs or database needed
- ✅ Works completely offline after first load
- ✅ Your data stays private on your device
- ⚠️ Clearing browser data will delete your records
- ⚠️ Data is not shared between devices automatically

### Backup & Restore

While the app doesn't have built-in export yet, you can:
1. Use browser developer tools to export localStorage
2. Deploy updates by replacing `index.html` with a new version
3. Consider implementing cloud sync if needed for your team

## 🎨 Customization

### Branding
The app is themed for Circadia with:
- Primary color: `#1C2B39` (Charcoal Navy)
- Accent color: `#2ABFB0` (Teal)
- Typography: DM Sans font family

To customize for your company, search and replace color codes in `index.html`.

### Seed Data
Sample data is included for demonstration. To start fresh:
1. Open `index.html` in a text editor
2. Find the `INIT_` constants (around line 250)
3. Replace with empty arrays: `const INIT_ORDERS = [];`

## 🛠️ Technical Details

- **Framework**: React 18 (loaded via CDN)
- **Styling**: Inline CSS with custom design system
- **Storage**: Browser localStorage API
- **Build**: None required - single HTML file
- **Deployment**: Static hosting (any CDN/hosting platform)

## 📋 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Android)

## 🤝 Support

For issues or feature requests related to this deployment:
- Check the [deployment guide](github-deploy-guide.html) included in this repo
- Visit [GitHub Pages documentation](https://docs.github.com/en/pages)

---

**Built for Circadia** • St. Louis, MO • Workspace Design Solutions

_Last updated: February 2025_
