# 📁 Cấu Trúc Dự Án - mia-vn-google-integration-v1.0

## 🎯 Tổng Quan

**Dự án**: MIA.vn Google Integration Platform v1.0
**Framework**: React 19.1.1 với CRACO (Create React App Configuration Override)
**Build Tool**: Webpack (qua react-scripts)
**Port**: 3000 (development)

---

## 📂 Cấu Trúc Thư Mục

```
mia-vn-google-integration-v1.0/
├── 📁 public/                    # Static files
│   ├── index.html               # HTML template
│   ├── favicon.ico
│   ├── manifest.json
│   └── sw.js                     # Service Worker
│
├── 📁 src/                       # Source code
│   ├── 📁 components/            # React Components
│   │   ├── 📁 Common/            # Common components (Loading, ErrorBoundary)
│   │   ├── 📁 Dashboard/         # Dashboard components
│   │   ├── 📁 GoogleDrive/       # Google Drive components
│   │   ├── 📁 GoogleSheet/       # Google Sheets components
│   │   ├── 📁 ai/                # AI Dashboard
│   │   ├── 📁 automation/        # Automation system
│   │   ├── 📁 google/            # Google integrations (Sheets, Drive, Apps Script)
│   │   ├── 📁 layout/            # Layout components
│   │   └── 📁 telegram/          # Telegram integration
│   │
│   ├── 📁 config/                # Configuration files
│   │   └── googleConfig.js
│   │
│   ├── 📁 constants/             # Constants
│   │   └── apiConstants.js
│   │
│   ├── 📁 hooks/                 # Custom React hooks
│   │   ├── useGoogleDrive.js
│   │   └── useGoogleSheets.js
│   │
│   ├── 📁 pages/                 # Page components
│   │   └── 📁 Login/
│   │       └── LoginPage.jsx
│   │
│   ├── 📁 services/              # API services
│   │   ├── googleAuth.js
│   │   ├── googleDrive.js
│   │   ├── googleSheets.js
│   │   ├── googleAppsScriptService.js
│   │   └── unifiedGoogleSheetsService.js
│   │
│   ├── 📁 store/                 # Redux store
│   │   ├── store.js
│   │   ├── actionTypes.js
│   │   └── 📁 reducers/          # Redux reducers
│   │
│   ├── 📁 utils/                 # Utility functions
│   │   ├── dateUtils.js
│   │   ├── fileUtils.js
│   │   └── validators.js
│   │
│   ├── App.jsx                   # Main App component
│   ├── App.css                   # App styles
│   ├── index.js                  # Entry point
│   └── index.css                 # Global styles
│
├── 📁 scripts/                   # Build & deployment scripts
│   ├── setup.js
│   ├── deploy.js
│   ├── health-check.js
│   ├── testGoogleConnection.js
│   ├── testTelegramConnection.js
│   └── testEmailService.js
│
├── 📁 docs/                      # Documentation
│   ├── 📁 architecture/
│   ├── 📁 deployment/
│   └── 📁 user-guide/
│
├── 📄 package.json               # Dependencies & scripts
├── 📄 craco.config.js            # CRACO configuration
├── 📄 .env                       # Environment variables
├── 📄 Dockerfile                 # Docker configuration
└── 📄 README.md                  # Project documentation
```

---

## 🔧 Công Nghệ Sử Dụng

### Frontend Stack

- **React**: 19.1.1
- **React DOM**: 19.1.1
- **Redux**: 5.0.1 (State management)
- **React Router**: 6.28.0 (Routing)
- **Ant Design**: 5.27.4 (UI components)
- **CRACO**: 7.1.0 (CRA configuration override)
- **React Scripts**: 5.0.1 (Build tool)

### Google APIs

- **googleapis**: 160.0.0
- **google-auth-library**: 10.3.0

### Data Visualization

- **Chart.js**: 4.5.0
- **react-chartjs-2**: 5.3.0
- **Recharts**: 3.2.1

### Other Services

- **@sendgrid/mail**: 8.1.6 (Email service)
- **axios**: 1.12.2 (HTTP client)

---

## 🚀 Scripts Chính

```bash
# Development
npm start              # Start dev server (port 3000)
npm run dev            # Start với backend

# Build
npm run build          # Production build
npm run build:prod     # Optimized build (no sourcemap)

# Testing
npm test               # Run tests
npm run test:google    # Test Google connection
npm run test:telegram  # Test Telegram bot
npm run test:email     # Test email service
npm run test:integration  # Full integration tests

# Health Check
npm run health-check   # System health check

# Deployment
npm run deploy:vercel  # Deploy to Vercel
npm run deploy:netlify # Deploy to Netlify
```

---

## ⚙️ Cấu Hình CRACO

**File**: `craco.config.js`

### Tính Năng

1. **Webpack Polyfills**: Thêm polyfills cho Node.js modules (crypto, buffer, stream, etc.)
2. **Source Map Filtering**: Loại bỏ warnings từ Google API packages
3. **Dev Server**: Port 3000, history API fallback, hot reload

### Polyfills được thêm

- `util`, `url`, `stream`, `crypto`, `buffer`, `process`
- `querystring`, `http`, `https`, `os`, `path`, `vm`, `zlib`, `assert`

---

## 📦 Components Chính

### 1. **Common Components**

- `Loading.jsx` - Loading spinner
- `ErrorBoundary.js` - Error handling
- `Notification.js` - Toast notifications

### 2. **Dashboard Components**

- `LiveDashboard.jsx` - Real-time dashboard
- `DemoDashboard.js` - Demo dashboard

### 3. **Google Integration**

- `GoogleSheetsIntegration.jsx` - Google Sheets
- `GoogleDriveIntegration.jsx` - Google Drive
- `GoogleAppsScriptIntegration.jsx` - Apps Script

### 4. **Automation**

- `AutomationDashboard.jsx` - Automation dashboard
- `AutomationPanel.jsx` - Automation panel
- `one_automation_system/` - Python automation scripts

### 5. **AI & Analytics**

- `AIDashboard.jsx` - AI analytics dashboard

### 6. **Telegram**

- Telegram bot integration components

---

## 🔐 Authentication

**Login Page**: `src/pages/Login/LoginPage.jsx`

### Features

- Professional UI với dark/light mode
- Rate limiting (3 attempts)
- Session management
- Remember me option
- Audit logging

### Demo Credentials

- `admin` / `admin123` (Administrator)
- `user` / `user123` (Regular User)
- `demo` / `demo123` (Demo User)

---

## 🌐 Routing

**Main Router**: `src/App.jsx`

### Routes

- `/auth/login` - Login page
- `/dashboard` - Main dashboard
- `/google/sheets` - Google Sheets
- `/google/drive` - Google Drive
- `/automation` - Automation dashboard
- `/ai` - AI analytics
- `/telegram` - Telegram integration

---

## 📊 State Management

**Redux Store**: `src/store/store.js`

### Reducers

- `authReducer` - Authentication state
- `googleReducer` - Google services state
- `uiReducer` - UI state (theme, loading)
- `dataReducer` - Data state
- `errorReducer` - Error handling

---

## 🔌 Services

### Google Services

- `googleAuth.js` - Google authentication
- `googleSheets.js` - Google Sheets API
- `googleDrive.js` - Google Drive API
- `googleAppsScriptService.js` - Apps Script integration
- `unifiedGoogleSheetsService.js` - Unified Sheets service

---

## 🧪 Testing

### Test Scripts

```bash
npm run test:google      # Test Google Sheets/Drive
npm run test:telegram    # Test Telegram bot
npm run test:email       # Test SendGrid email
npm run test:integration # Full integration test
npm run health-check     # System health check
```

### Test Reports

- `email-test-report-YYYY-MM-DD.json`
- `telegram-test-report-YYYY-MM-DD.json`
- `health-report-YYYY-MM-DD.json`

---

## 🐳 Docker Support

- **Dockerfile**: Production build
- **docker-compose.yml**: Multi-container setup

---

## 📝 Environment Variables

**File**: `.env`

### Required

- `REACT_APP_GOOGLE_SHEETS_SPREADSHEET_ID`
- `GOOGLE_SERVICE_ACCOUNT_EMAIL`
- `GOOGLE_PRIVATE_KEY`
- `SENDGRID_API_KEY`
- `TELEGRAM_BOT_TOKEN`

---

## ✅ Trạng Thái Hiện Tại

- ✅ **Dependencies**: Đã cài đặt (`node_modules` tồn tại)
- ✅ **Environment**: Có file `.env`
- ✅ **Build Config**: CRACO đã cấu hình
- ✅ **Components**: Đầy đủ components
- ✅ **Services**: Đầy đủ services
- ✅ **Routing**: Đã cấu hình routes
- ✅ **State Management**: Redux đã setup

---

## 🚀 Khởi Chạy Dự Án

```bash
cd /Users/phuccao/mia-vn-google-integration/mia-vn-google-integration-v1.0
npm start
```

**URL**: <http://localhost:3000>

---

*Generated: 2025-11-24*
*Version: 1.0.0*
