# TerraPeek 🌍

TerraPeek is a modern, interactive, web-based geographic discovery game inspired by GeoGuessr. Players are placed in a random real-world location and must use visual clues to guess their location on an interactive map.

## 🚀 Tech Stack

- **Framework**: React (v19) + TypeScript
- **Build Tool**: Vite
- **Styling**: SCSS (Sass) + CSS Modules + Design Tokens
- **Routing**: React Router
- **State Management**:
  - **Server State**: TanStack Query (React Query)
  - **Client/Global State**: Zustand
- **Map & Geography**: Leaflet + React Leaflet
- **Animations**: Framer Motion
- **Form Management**: React Hook Form + Zod
- **Utilities**: Axios, date-fns, clsx, uuid, React Toastify

---

## 📂 Project Structure

```text
geo-quest/
├── frontend/             # Frontend React application
│   ├── src/
│   │   ├── api/          # Axios instance & HTTP interceptors
│   │   ├── assets/       # Media assets (images, icons, SVGs)
│   │   ├── components/   # Reusable UI components (buttons, cards, inputs)
│   │   ├── constants/    # Global constants & configurations
│   │   ├── features/     # Feature-based modules (auth, game, profile)
│   │   ├── hooks/        # Custom React hooks
│   │   ├── layouts/      # Application page layouts
│   │   ├── pages/        # Route-level pages
│   │   ├── router/       # Router configuration
│   │   ├── services/     # Feature-independent frontend services
│   │   ├── store/        # Zustand state stores
│   │   ├── styles/       # SCSS design tokens, variables, & globals
│   │   ├── types/        # TypeScript interfaces and types
│   │   └── utils/        # Pure helper functions
│   └── package.json      # Frontend package configuration
├── frontend.md           # Frontend engineering specification (FES)
├── design-system.md      # Frontend design system specification (EDS)
└── README.md             # Project documentation (this file)
```

---

## 🛠️ Getting Started

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed (v18+ recommended).

### Installation & Run

1. Navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Build the application for production:
   ```bash
   npm run build
   ```

5. Lint the codebase:
   ```bash
   npm run lint
   ```
