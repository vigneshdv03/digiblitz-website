# DigiBlitZ Agency Website

A modern, responsive, and professional website for "DigiBlitZ Agency", a growing digital marketing agency helping businesses increase their online presence, generate leads, and boost sales.

## 🚀 Features

-   **Modern & Professional Design**: Minimalistic layout with a striking blue and deep black color theme.
-   **Fully Responsive**: Optimized for all devices (Desktops, Tablets, and Mobile Phones).
-   **Interactive UI**: Smooth scroll animations, hover effects, and a sticky navigation bar with a glassmorphism effect.
-   **Key Sections**:
    -   **Home/Hero**: Engaging headline with clear call-to-action buttons.
    -   **About Us**: Agency overview, experience, and core values.
    -   **Services**: Details on SEO, Social Media Marketing, and Digital Marketing Solutions.
    -   **Portfolio**: Showcase of past marketing campaigns and social media work.
    -   **Testimonials**: Client feedback and reviews.
    -   **Blog**: Latest articles and SEO guides.
    -   **Contact**: Fully functional UI for a contact form, direct WhatsApp integration, and business details.

## 🛠️ Technologies Used

-   **HTML5**: For semantic structure and content.
-   **CSS3**: Custom styling using CSS variables, Flexbox, CSS Grid, and responsive media queries. No external CSS frameworks were used to maintain full control and lightweight performance.
-   **JavaScript (Vanilla)**: For interactive elements such as the mobile hamburger menu, sticky header transition, and scroll-triggered animations using `IntersectionObserver`.
-   **Fonts & Icons**:
    -   [Google Fonts - Inter](https://fonts.google.com/specimen/Inter) for clean, modern typography.
    -   [FontAwesome (v6.4.0)](https://fontawesome.com/) for scalable vector icons.

## 📂 Project Structure

```text
Digiblitz/
├── index.html     # Main HTML file containing all sections
├── style.css      # Main stylesheet with layout, colors, and animations
├── script.js      # JavaScript for interactivity and scroll animations
└── README.md      # Project documentation
```

## 💻 Getting Started

### Prerequisites

You only need a modern web browser (Chrome, Firefox, Safari, Edge) to view the project. No server setup or build tools are required for the static files.

### Installation & Usage

1.  **Download or Clone** the repository/files to your local machine.
2.  Navigate to the `Digiblitz` project folder.
3.  Double-click the `index.html` file to open it in your default web browser.

### Local Development

If you use VS Code, it is recommended to use the **Live Server** extension to preview the site. This ensures that features like `IntersectionObserver` work properly without any cross-origin restrictions that might occasionally happen with `file:///` protocols locally:
1. Open the project folder in VS Code.
2. Right-click on `index.html`.
3. Select **"Open with Live Server"**.

## ✨ Customization Guide

### Changing Colors
The main color theme is controlled via CSS variables at the top of `style.css`.
```css
:root {
  --primary-color: #0d6efd;       /* Main Branding Blue */
  --primary-color-dark: #0a58ca;  /* Darker shade for hovers */
  --bg-color: #0c0e12;            /* Deep Black Base */
  /* ... */
}
```

### Updating Contact Information
1. Open `index.html`.
2. Locate the `<section id="contact">`.
3. Update the email, phone number, and the WhatsApp link (`href="https://wa.me/1234567890"`).

### Images
Currently, the website uses high-quality placeholder images from Unsplash. To use your own images:
1. Place your images in a folder (e.g., `images/`).
2. Update the `src` attributes of the `<img>` tags in `index.html` to point to your new images.

## 👨‍💻 Author

Created for **DigiBlitZ Agency** by Vignesh (Vignesh.dv03@gmail.com).
