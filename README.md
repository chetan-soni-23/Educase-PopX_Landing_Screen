# PopX Landing Screen - Educase Project

A React-based web application built with Vite, featuring user authentication and profile management. This application implements Material Design principles with custom form styling and smooth page transitions.

---

## 🛠️ Getting Started

### Installation & Setup

1. **Clone this repository:**
   ```bash
   git clone <repository-url>
   cd PopX-Landing-Screen-Educase
   ```

2. **Install required packages:**
   ```bash
   npm install
   ```

3. **Launch development server:**
   ```bash
   npm run dev
   ```

4. **Access the application:**
   - Local: `http://localhost:5173`

### Build for Production

```bash
npm run build
npm run preview
```

---

## 🧰 Technologies Used

| Technology | Purpose |
|-----------|---------|
| **React 19** | UI library |
| **Vite** | Build tool & dev server |
| **React Router DOM** | Client-side routing |
| **React Hook Form** | Form state management |
| **Material-UI (MUI)** | Component library |
| **Custom CSS** | Styling & themes |

---

## ✨ Key Highlights

- **User Registration:** Create account with form validation
- **User Authentication:** Login with credential verification via localStorage
- **Profile Display:** View registered user information
- **Material Design Inputs:** Outlined text fields with floating labels
- **Custom Font Support:** Adobe Clean font integration
- **Responsive Layout:** Mobile-friendly centered design
- **Client-side Routing:** Multi-page navigation without page refresh

---

## 📁 Project Structure

```
PopX-Landing-Screen-Educase/
│
├── public/                    # Static assets
├── src/
│   ├── Components/            # React components
│   │   ├── Login.jsx         # Login page component
│   │   ├── Signup.jsx        # Registration form
│   │   ├── ProfileCard.jsx   # User profile display
│   │   └── Welcome.jsx       # Landing/welcome screen
│   │
│   ├── Styles/               # Component-specific styles
│   │   ├── Login.css
│   │   ├── Signup.css
│   │   ├── ProfileCard.css
│   │   └── Welcome.css
│   │
│   ├── assets/               # Media & fonts
│   │   ├── fonts/           # Custom font files
│   │   └── react.svg
│   │
│   ├── App.jsx              # Main app component
│   ├── App.css              # App-level styles
│   ├── main.jsx             # Application entry point
│   └── index.css            # Global styles & Material-UI overrides
│
├── index.html               # HTML template
├── vite.config.js          # Vite configuration
├── package.json            # Dependencies & scripts
└── README.md              # Documentation
```

---

## 🔐 Authentication Flow

1. **Signup:** Users register with full name, phone, email, password, and company details
2. **Data Storage:** Credentials saved in browser's localStorage
3. **Login:** Authentication by comparing input with stored credentials
4. **Profile:** Display user information after successful login

---

## 🎨 Styling Approach

- Global styles defined in `index.css`
- Material-UI components customized with sx props and CSS classes
- Material Design outlined text fields with animated labels
- Component-specific styles isolated in `/Styles` directory
- Custom font (Adobe Clean) loaded via @font-face

---

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint code checker |

