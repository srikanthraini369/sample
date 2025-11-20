---
description: Repository Information Overview
alwaysApply: true
---

# Smart Billing Frontend Application

## Summary
Smart Billing is a React-based web application built with Vite for managing client billings, invoices, employees, managers, and projects. It features a responsive UI with Tailwind CSS, real-time notifications, PDF generation capabilities, and interactive data management with React Router for navigation.

## Structure
The project is organized as follows:
- **src/main.jsx** - Application entry point with React Router DOM root
- **src/App.jsx** - Main application component
- **src/Pages/** - Feature pages including Client, Employee, Invoice, Manager, Projects, Notifications, and Cards management with corresponding JSON data files
- **src/Components/** - Reusable UI components
- **src/Auth/** - Authentication-related modules
- **src/Home/** - Home page components
- **src/assets/** - Static assets including background images
- **frontend/** - Root of the application directory containing configuration files

## Language & Runtime
**Language**: JavaScript (JSX/ES6+)
**Runtime**: Node.js (npm)
**Version**: React 19.1.1, React Router 7.9.4
**Build System**: Vite (rolldown-vite@7.1.14)
**Package Manager**: npm

## Dependencies
**Main Dependencies**:
- react@19.1.1 - React UI library
- react-dom@19.1.1 - React DOM rendering
- react-router-dom@7.9.4 - Client-side routing
- axios@1.13.0 - HTTP client
- framer-motion@12.23.24 - Animation library
- jspdf@3.0.3 & jspdf-autotable@5.0.2 - PDF generation
- react-icons@5.5.0 - Icon library
- react-hot-toast@2.6.0 - Toast notifications
- react-toastify@11.0.5 - Alternative toast notifications
- lucide-react@0.545.0 - Additional icon set

**Development Dependencies**:
- vite@7.1.14 (rolldown-vite) - Build tool
- @vitejs/plugin-react@5.0.4 - React plugin for Vite
- tailwindcss@3.4.18 - Utility-first CSS framework
- postcss@8.5.6 - CSS preprocessor
- autoprefixer@10.4.21 - CSS vendor prefixing
- eslint@9.36.0 - JavaScript linter
- @types/react & @types/react-dom - Type definitions

## Build & Installation

### Install Dependencies
```bash
npm install
```

### Development Server
```bash
npm run dev
```

### Production Build
```bash
npm run build
```

### Preview Build
```bash
npm run preview
```

### Code Linting
```bash
npm run lint
```

## Configuration Files
- **vite.config.js** - Vite configuration with React plugin
- **tailwind.config.js** - Tailwind CSS configuration with custom assets and theme extensions
- **postcss.config.js** - PostCSS configuration with Tailwind and Autoprefixer plugins
- **eslint.config.js** - ESLint configuration for code quality
- **index.html** - HTML entry point with "Smart Billing" title
- **package.json** - Dependencies and scripts configuration

## Main Features
- **Client Management** - CRUD operations for clients with search and filter capabilities
- **Employee Management** - Employee data management with table view
- **Invoice Generation** - PDF invoice creation with jsPDF and autotable
- **Manager Dashboard** - Manager oversight and reporting
- **Projects Management** - Project tracking and organization
- **Notifications System** - Real-time notification display
- **Responsive UI** - Mobile-friendly design with Tailwind CSS breakpoints
- **Toast Notifications** - User feedback via react-hot-toast
