# Bekalu Temesgen - Portfolio Website

A modern, responsive portfolio website for Bekalu Temesgen, showcasing expertise in System Administration and Security Engineering.

## Features

- **Modern UI Design**: Built with React and TailwindCSS for a sleek, professional appearance
- **Responsive Layout**: Fully responsive design that works on all devices
- **Smooth Navigation**: Fixed navigation with smooth scrolling to sections
- **Professional Sections**:
  - Hero section with introduction
  - About section highlighting professional journey
  - Skills section showcasing technical expertise
  - Experience section with career timeline
  - Contact section with form and social links
- **Dark Theme**: Professional dark theme optimized for readability
- **Interactive Elements**: Hover effects, animations, and transitions

## Technologies Used

- **React 18**: Modern React with hooks
- **Vite**: Fast build tool and development server
- **TailwindCSS**: Utility-first CSS framework
- **Lucide React**: Beautiful, consistent icons

## Installation & Setup

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Steps

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```

3. **Open in Browser**
   The development server will start at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Customization

### Personal Information

Update the following files with your actual information:

- **Contact Information**: Edit `src/components/Contact.jsx` to update email and social links
- **Experience**: Modify `src/components/Experience.jsx` with your actual work history
- **Skills**: Update `src/components/Skills.jsx` to reflect your specific skills
- **About**: Customize `src/components/About.jsx` with your personal story

### Styling

- **Colors**: Modify `tailwind.config.js` to change the color scheme
- **Fonts**: Add custom fonts in `src/index.css`
- **Layout**: Adjust component layouts in individual component files

## Project Structure

```
bekalu-portfolio/
├── index.html              # HTML entry point
├── package.json           # Dependencies and scripts
├── vite.config.js         # Vite configuration
├── tailwind.config.js     # TailwindCSS configuration
├── postcss.config.js      # PostCSS configuration
├── src/
│   ├── main.jsx           # React entry point
│   ├── App.jsx            # Main app component
│   ├── index.css          # Global styles
│   └── components/
│       ├── Navigation.jsx # Navigation bar
│       ├── Hero.jsx       # Hero section
│       ├── About.jsx      # About section
│       ├── Skills.jsx     # Skills section
│       ├── Experience.jsx # Experience section
│       └── Contact.jsx    # Contact section
└── README.md              # This file
```

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Import project in Vercel
3. Vercel will automatically detect and deploy

### Netlify

1. Build the project: `npm run build`
2. Upload the `dist` folder to Netlify
3. Or connect your GitHub repository for automatic deployments

### Other Hosting

Any static hosting service that supports single-page applications will work. Just upload the contents of the `dist` folder after building.

## License

This project is open source and available for personal and commercial use.

## Contact

For questions or collaboration opportunities, reach out through the contact form on the website or via email.

---

Built with ❤️ using React, Vite, and TailwindCSS
