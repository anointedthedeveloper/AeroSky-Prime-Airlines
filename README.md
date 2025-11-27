# AeroSky Prime Airlines ✈️

A complete, modern, multi-page website for a fictional luxury airline company featuring stunning animations, responsive design, and premium user experience.

## 🌟 Features

### Pages
- **Home** - Hero section, quick search, features, destinations preview, testimonials
- **Flights** - Flight schedule, fleet information, live updates
- **Destinations** - Explore 200+ destinations with filtering by region
- **Services** - Cabin classes, in-flight services, airport amenities, loyalty program
- **Booking** - Complete booking form with passenger details and special requests
- **Contact** - Multiple contact methods, contact form, FAQ section, global offices

### Design Features
- ✨ Stunning animations (fades, slides, parallax, hover effects, ripples)
- 📱 Fully responsive (mobile, tablet, desktop)
- 🎨 Bright, attractive colors with premium gradient designs
- 🎭 Beautiful form styling with interactive elements
- 🚀 Smooth transitions and micro-interactions
- 💎 Modern UI/UX with clean layouts
- 🌈 External CSS only (no inline styles or internal style tags)

### Technical Features
- Pure HTML, CSS, and JavaScript (no frameworks)
- Modular CSS architecture (styles.css + animations.css)
- Interactive JavaScript functionality
- Mobile-first responsive design
- Accessibility-friendly markup
- Performance optimized

## 📁 Project Structure

```
AeroSky-Prime-Airlines/
├── index.html
├── flights.html
├── destinations.html
├── services.html
├── booking.html
├── contact.html
├── css/
│   ├── styles.css
│   └── animations.css
├── js/
│   └── main.js
└── README.md
```

## 🚀 Getting Started

### View Locally
1. Open `index.html` in your web browser
2. Navigate through the pages using the navigation menu
3. Experience the full airline booking journey

### Features to Explore
- Try the booking form with passenger selection
- Filter destinations by region
- Explore different cabin classes
- Submit the contact form
- Check the FAQ accordion
- Test mobile responsiveness

## 🎨 Color Palette

- Primary Blue: `#0066FF`
- Secondary Cyan: `#00D4FF`
- Accent Orange: `#FF6B35`
- Dark: `#1a1a2e`
- Light: `#f8f9fa`

## 📦 Git Setup and GitHub Push Commands

### Using Git Bash

```bash
# Navigate to GithubProjects folder (create if it doesn't exist)
cd ~
mkdir -p GithubProjects
cd GithubProjects

# Create the project folder
mkdir AeroSky-Prime-Airlines
cd AeroSky-Prime-Airlines

# Copy all your project files into this directory
# (Move the files from your current location to this folder)

# Initialize Git repository
git init

# Add all files to staging
git add .

# Create initial commit
git commit -m "Initial commit: Complete AeroSky Prime Airlines website with 6 pages, animations, and responsive design"

# Create a new repository on GitHub
# Go to https://github.com/new
# Repository name: AeroSky-Prime-Airlines
# Description: Modern luxury airline website with stunning animations and responsive design
# Choose Public or Private
# DO NOT initialize with README, .gitignore, or license
# Click "Create repository"

# After creating the repository on GitHub, you'll see commands like:
# Add your GitHub repository as remote

git remote add origin https://github.com/anointedthedeveloper/AeroSky-Prime-Airlines.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### Alternative: Using GitHub CLI

If you have GitHub CLI installed:

```bash
# Navigate to project directory
cd ~/GithubProjects/AeroSky-Prime-Airlines

# Initialize and commit
git init
git add .
git commit -m "Initial commit: Complete AeroSky Prime Airlines website"

# Create repository and push (GitHub CLI will handle everything)
gh repo create AeroSky-Prime-Airlines --public --source=. --remote=origin --push
```

### Creating Remote Repository Explanation

**Method 1: GitHub Web Interface**
1. Go to https://github.com/new
2. Enter repository name: `AeroSky-Prime-Airlines`
3. Add description (optional)
4. Choose Public or Private
5. Click "Create repository"
6. Copy the repository URL
7. Use `git remote add origin <URL>` command

**Method 2: GitHub CLI**
- Install GitHub CLI from https://cli.github.com/
- Authenticate with `gh auth login`
- Use `gh repo create` command (shown above)
- Automatically creates repo and pushes code

## 🌐 Live Demo

**Live Preview:** [https://anointedthedeveloper.github.io/AeroSky-Prime-Airlines/](https://anointedthedeveloper.github.io/AeroSky-Prime-Airlines/)

To enable GitHub Pages:
1. Go to repository Settings
2. Navigate to Pages section
3. Select branch: `main`
4. Select folder: `/ (root)`
5. Click Save
6. Your site will be live at the URL above

## 📝 Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

## 🎯 Future Enhancements

- Backend integration for real booking
- Payment gateway integration
- User authentication system
- Real-time flight tracking
- Email notifications
- Multi-language support
- Dark mode toggle

## 📄 License

This is a fictional project created for demonstration purposes.

## 👨‍💻 Author

Created with ❤️ for AeroSky Prime Airlines

---

**Enjoy your journey with AeroSky Prime! ✈️**
