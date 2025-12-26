# Tanushri B - Portfolio Website

A premium, highly animated, professional portfolio website built with React + Vite.

## Features

- ✨ Smooth animations using Framer Motion
- 🌓 Dark/Light theme toggle with persistence
- 📱 Fully responsive design (mobile, tablet, desktop)
- 🎯 Scroll-based reveal animations
- 💫 Micro-interactions and hover effects
- 🚀 Optimized performance
- ♿ Accessible and ATS-friendly

## Tech Stack

- React 19
- Vite
- Framer Motion
- React Icons

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The portfolio will be available at `http://localhost:5173`

### Build

```bash
npm run build
```

## Project Structure

```
src/
├── components/          # React components
│   ├── Header.jsx      # Navigation header
│   ├── Hero.jsx        # Hero section
│   ├── About.jsx       # About section
│   ├── Skills.jsx      # Skills section
│   ├── Projects.jsx     # Projects section
│   ├── Achievements.jsx # Achievements section
│   ├── CodingProfiles.jsx # Coding profiles section
│   ├── Contact.jsx     # Contact section
│   └── Footer.jsx      # Footer
├── context/             # React context
│   └── ThemeContext.jsx # Theme management
├── App.jsx             # Main app component
└── main.jsx            # Entry point
```

## Customization

To add your resume PDF:
1. Place your resume PDF in the `public` folder
2. Update the resume download link in `src/components/Contact.jsx`

## License

Personal portfolio - All rights reserved.
