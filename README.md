# Nebula AI - Landing Page

A modern, high-performance landing page for early-stage AI startups. Built with pure HTML/CSS/JS and Three.js for stunning 3D visuals.

## Features
- **3D Hero Background**: Interactive Three.js animation.
- **Smooth Scrolling**: Powered by Lenis.
- **Tilt Effects**: Interactive card animations with Vanilla Tilt.
- **Responsive Design**: Fully mobile-optimized.
- **Micro-animations**: Intersection Observer based reveal effects.

## Deployment on Netlify

### Option 1: Drag and Drop (Easiest)
1. Go to [Netlify App](https://app.netlify.com/).
2. Drag the folder containing this project into the "Sites" area.
3. Your site will be live instantly!

### Option 2: Build & Deploy with Git (Recommended)
1. Initialize a git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```
2. Push to GitHub, GitLab, or Bitbucket.
3. Connect your repository to Netlify.
4. Set the **Publish Directory** to `.` (the current directory).
5. Netlify will automatically use the `netlify.toml` configuration.

## Local Development
To run this project locally, you can use any static file server. 

If you have Node.js installed:
```bash
npm install
npm run dev
```

## Optimization
This project is configured to use Netlify's built-in asset optimization (minification of HTML, CSS, and JS) via `netlify.toml`.
