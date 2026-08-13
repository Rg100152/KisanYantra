
# 🚜 KisanYantra — Farming Machinery Rental Platform

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/Rg100152/KisanYantra)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for Farmers](https://img.shields.io/badge/Made%20for-Farmers-orange.svg)](https://github.com/Rg100152)

**KisanYantra** is a complete digital marketplace connecting farmers with local machinery owners. It enables farmers to rent high-quality tractors, harvesters, and implements at affordable daily rates, reducing capital costs while increasing agricultural productivity.

![KisanYantra Hero Section](https://via.placeholder.com/800x400/2e7d32/f57c00?text=KisanYantra+Farming+Machinery+Rental)

## ✨ Key Features

### 🚜 Machinery Discovery
- **Browse Equipment**: View available tractors, harvesters, and implements
- **Smart Filters**: Filter by category (Tractor, Harvester, Implement)
- **Real-time Search**: Search by name, category, or location
- **Detailed Cards**: HP, location, owner info, and daily rates

### 📅 Rental Management
- **Instant Booking**: Rent machinery with a single click
- **Duration Selection**: Choose rental days (1-30 days)
- **Delivery Options**: Self-pickup or farm delivery
- **Price Calculator**: Real-time total estimation

### 👨‍🌾 Farmer Dashboard
- **Active Rentals**: Track your current bookings
- **Return Dates**: View when equipment is due back
- **Owner Contact**: Direct communication with owners

### 🏪 Owner Portal
- **List Equipment**: Owners can register their machinery
- **Earnings Tracking**: Monitor rental income (coming soon)

## 🏗️ Architecture

```mermaid
graph LR
    A[Farmer User] -->|Search/Browse| B[Frontend Interface]
    B -->|Filter| C[Machinery DB]
    B -->|Book| D[Booking Engine]
    D -->|Calculate| E[Pricing Calculator]
    D -->|Store| F[Active Rentals]
    G[Owner] -->|List| C
```

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Frontend** | HTML5, CSS3 | Responsive, farmer-friendly UI |
| **Styling** | CSS Variables, Flexbox, Grid | Modern, scalable design |
| **Fonts** | Google Fonts (Roboto, Zilla Slab) | Professional typography |
| **Icons** | FontAwesome 6 | Intuitive visual cues |
| **Images** | Picsum Photos + Fallback | Equipment imagery |
| **JavaScript** | Vanilla JS | Dynamic rendering and logic |
| **No Backend** | Static JSON | Simulated database |

## 📁 Project Structure

```
KisanYantra/
├── index.html          # Single-page application
├── css/
│   └── style.css      # Complete styling with themes
├── images/
│   ├── tractors/      # Tractor images
│   ├── harvesters/    # Harvester images
│   └── implements/    # Implement images
├── README.md
└── LICENSE
```

## 🚀 Getting Started

### Prerequisites
- Modern web browser
- Internet connection (for fonts and icons)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rg100152/KisanYantra.git
   cd KisanYantra
   ```

2. **Open the application**
   - Double-click `index.html` to open in your browser
   - Or use Live Server in VS Code
   ```bash
   # Using Python's simple server
   python -m http.server 8000
   # Navigate to http://localhost:8000
   ```

### Usage

1. **Browse Equipment**: View available machinery on the homepage
2. **Filter**: Click category chips (Tractor, Harvester, Implement)
3. **Search**: Type in the search bar to find specific equipment
4. **Rent**: Click "Rent Now" on any card
5. **Book**: Select duration and delivery option
6. **Confirm**: Complete the booking process
7. **Track**: View active rentals in "My Rentals" dashboard

## 🎨 Custom Theme & Images

### Color Customization

Modify the CSS variables in `:root`:

```css
:root {
    --primary-green: #2e7d32;     /* Main brand color */
    --light-green: #e8f5e9;       /* Light background */
    --accent-orange: #f57c00;     /* Highlight/CTA color */
    --dark-soil: #3e2723;         /* Dark text/accents */
    --text-main: #212121;         /* Primary text */
    --text-muted: #757575;        /* Secondary text */
    --bg-body: #f4f6f8;          /* Page background */
    --white: #ffffff;             /* Card background */
    --border: #e0e0e0;           /* Borders */
    --shadow: 0 4px 12px rgba(0,0,0,0.08);
}
```

### Image Management

Replace placeholder images with your own:

```javascript
// In app.js - machinery database
{
    image: "your-image-path.jpg"
}

// For fallback, add images to /images/ folder
```

### Adding New Machinery

```javascript
// In app.js - db array
{
    id: 7,
    name: "Sonalika Tiger 60",
    category: "Tractor",
    hp: "60 HP",
    location: "Varanasi (15km away)",
    owner: "Rajesh Kumar",
    pricePerDay: 1400,
    image: "images/tractors/sonalika-tiger.jpg"
}
```

## 📱 Responsive Design

| Breakpoint | Layout |
|------------|--------|
| Desktop (>1024px) | 3-column grid, full hero |
| Tablet (768-1024px) | 2-column grid, adjusted hero |
| Mobile (<768px) | Single column, compact hero |

## 🔧 Customization Guide

### Adding New Categories
```html
<!-- In filter container -->
<button class="filter-chip" onclick="filterData('NewCategory')">New Category</button>
```

### Modifying Pricing Logic
```javascript
// In calculateTotal() function
const basePrice = currentActiveItem.pricePerDay;
const deliveryFee = parseInt(document.getElementById('deliveryOption').value);
const total = (basePrice * days) + deliveryFee;
```

### Adding New Features
- **User Authentication**: Add login/register system
- **Payment Gateway**: Integrate UPI/NetBanking
- **Reviews & Ratings**: Add farmer feedback system
- **Real-time Availability**: Track equipment status

## 🔒 Privacy & Security

- **No Data Storage**: All data is client-side
- **No Tracking**: No analytics or third-party scripts
- **Open Source**: Fully transparent codebase
- **Safe Interaction**: No sensitive data collected

## 🧪 Testing

```bash
# Manual testing:
1. Open index.html
2. Test all filter categories
3. Test search functionality
4. Test booking flow
5. Verify price calculation
6. Test dashboard view
7. Verify responsive behavior
8. Test on different browsers
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Ideas
- Add real-time availability
- Implement user authentication
- Create backend API
- Add payment gateway
- Develop mobile app
- Add GPS location tracking
- Implement weather-based recommendations

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

## 🙏 Acknowledgements

- **FontAwesome** for professional icons
- **Google Fonts** for clean typography
- **Picsum Photos** for placeholder images
- **Open Source Community** for inspiration
- **Indian Farmers** for their invaluable contribution

## 📞 Contact

**Project Maintainer**: Rg100152  
**GitHub**: [Rg100152](https://github.com/Rg100152)  
**Project Link**: [https://github.com/Rg100152/KisanYantra](https://github.com/Rg100152/KisanYantra)

---

<p align="center">
  🚜 <strong>KisanYantra</strong> — Empowering Farmers, Sharing Resources
</p>

<p align="center">
  <sub>Reducing capital costs, increasing agricultural productivity.</sub>
</p>
```

## 📝 Instructions to Use This README

1. **Create the file**: In your repository, create `README.md` in the root folder
2. **Copy the content**: Paste the entire markdown content above
3. **Customize (Important)**:
   - Replace placeholder screenshot URL with an actual screenshot
   - Add your own images to the `images/` folder
   - Update the repository URL if different
   - Modify contact information
   - Add your specific license if different
4. **Add Images**:
   - Create an `images/` folder
   - Add tractor, harvester, and implement images
   - Update image paths in the JavaScript
5. **Push to GitHub**:
   ```bash
   git add README.md images/
   git commit -m "Add professional README with custom images and theme"
   git push origin main
   ```

## ✨ README Highlights

This README is designed to:
- **Reflect Rural/Agricultural Theme**: Warm, earthy colors and farmer-focused language
- **Showcase Practical Features**: Clear, actionable features for real farmers
- **Provide Visual Appeal**: Image support and responsive design guidelines
- **Offer Technical Depth**: Architecture, customization, and database structure
- **Look Professional**: Badges, tables, and structured sections
- **Encourage Contribution**: Clear guidelines and improvement ideas
- **Celebrate Farmers**: Acknowledge the agricultural community

The README beautifully bridges traditional farming needs with modern technology!
