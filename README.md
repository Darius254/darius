# Darius Kibagendi Portfolio

A modern, responsive portfolio website for Darius Kibagendi, showcasing his work as a web developer, ICT trainer in training, and legal transcriptionist.

## Features

- **Responsive Design**: Mobile-first design using Bootstrap 5.
- **Dark/Light Theme Toggle**: Persists user preference in localStorage.
- **SEO Optimized**: Includes meta tags, Open Graph, and structured data.
- **Accessible**: WCAG AA compliant with semantic HTML and ARIA attributes.
- **Interactive Elements**: Smooth scrolling, reveal-on-scroll animations, project modals.
- **Contact Form**: Integrated with Formspree for easy email handling.

## Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── assets/
│   ├── css/
│   │   └── custom.css  # Custom styles
│   ├── js/
│   │   └── script.js   # JavaScript for interactivity
│   ├── img/            # Images (portrait, project screenshots)
│   └── cv/             # CV PDF
└── README.md           # This file
```

## How to Run Locally

1. Clone or download the repository.
2. Open `index.html` in a web browser.
3. For a local server, use VS Code Live Server extension or Python:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Deployment to GitHub Pages

1. Create a new repository on GitHub (e.g., `darius-kibagendi/portfolio`).
2. Push the code to the repository.
3. Go to Settings > Pages, select "Deploy from a branch", choose `main` branch.
4. The site will be live at `https://darius-kibagendi.github.io/portfolio`.

## Customization

- **Content**: Edit text in `index.html`. Update projects, skills, etc.
- **Images**: Replace placeholders in `assets/img/` with actual images.
- **CV**: Replace `assets/cv/darius-cv.pdf` with your CV.
- **Contact Form**: Sign up at Formspree.io, get your form ID, and replace `your-form-id` in the form action.
- **Colors/Themes**: Modify `assets/css/custom.css`.
- **Scripts**: Update `assets/js/script.js` for additional functionality.

## Technologies Used

- HTML5
- CSS3
- Bootstrap 5
- JavaScript (Vanilla)
- Font Awesome (Icons)

## Accessibility Notes

- Tested for color contrast (AA level).
- Keyboard navigation supported.
- Screen reader friendly with proper headings and labels.

## Performance

- Optimized images (use WebP or responsive images).
- Minified CSS/JS for production.
- Lazy loading for images.

## License

This project is open source. Feel free to use as a template.
