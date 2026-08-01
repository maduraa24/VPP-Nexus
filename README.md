# VPP Nexus - Virtual Power Plant Energy Management Dashboard

A comprehensive energy management dashboard for virtual power plants, featuring real-time monitoring, analytics, simulation, and reporting capabilities.

## 🚀 Features

- **Real-time Dashboard**: Live energy flow monitoring with key metrics
- **Digital Twin**: Interactive campus map with asset visualization
- **Advanced Analytics**: AI-powered insights and forecasting
- **What-If Simulator**: Scenario testing and optimization
- **Energy Reports**: Comprehensive reporting with data export
- **System Settings**: Configurable alerts and thresholds

## 🛠️ Tech Stack

- **Frontend**: React 18 with Vite
- **Styling**: Tailwind CSS with custom components
- **Charts**: Recharts for data visualization
- **Icons**: Lucide React
- **Routing**: React Router DOM
- **Date Handling**: date-fns


### Customization

- **Colors**: Modify `tailwind.config.js` for custom color schemes
- **Components**: All UI components are in `src/components/ui/`
- **Pages**: Main application pages are in `src/Pages/`
- **Data**: Mock data entities are in `src/entities/`

## 📁 Project Structure

```
VPP/
├── src/
│   ├── components/
│   │   ├── ui/           # Reusable UI components
│   │   ├── dashboard/    # Dashboard-specific components
│   │   ├── digitaltwin/  # Digital twin components
│   │   ├── reports/      # Report components
│   │   └── simulator/    # Simulator components
│   ├── Pages/            # Main application pages
│   ├── entities/         # Data models and mock APIs
│   ├── integrations/     # External service integrations
│   ├── utils/            # Utility functions
│   ├── Layout.jsx        # Main layout component
│   ├── App.jsx           # Root application component
│   └── main.jsx          # Application entry point
├── public/               # Static assets
├── index.html            # HTML template
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite configuration
├── tailwind.config.js    # Tailwind CSS configuration
├── postcss.config.js     # PostCSS configuration
└── render.yaml           # Render deployment configuration
```

## 🎨 UI Components

The application uses a custom component library built on top of Tailwind CSS:

- **Card**: Container components with consistent styling
- **Button**: Various button styles and sizes
- **Input**: Form input components
- **Badge**: Status and category indicators
- **Switch**: Toggle controls
- **Select**: Dropdown selections
- **Sidebar**: Navigation sidebar with responsive behavior

## 📊 Data Visualization

Charts and graphs are powered by Recharts:

- **Line Charts**: Time-series data (energy flow, trends)
- **Area Charts**: Forecasted data with gradients
- **Bar Charts**: Comparative data (costs, savings)
- **Pie Charts**: Energy source distribution

## 🔄 Real-time Features

- **Live Data Updates**: Dashboard refreshes every 5 seconds
- **Asset Monitoring**: Real-time asset status updates
- **Alert System**: Dynamic alert generation and management
- **Simulation Engine**: AI-powered scenario testing

## 🚀 Performance Optimizations

- **Code Splitting**: Automatic chunk splitting for better loading
- **Lazy Loading**: Components loaded on demand
- **Image Optimization**: Optimized assets and icons
- **Bundle Analysis**: Built-in bundle size monitoring


## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a Pull Request


**VPP Nexus** - Empowering sustainable energy management through intelligent technology.
