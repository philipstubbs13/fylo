# Fylo Landing Page (Dark/Light Mode)

A responsive landing page for **Fylo**, built with **HTML**, **CSS (TailwindCSS)**, and **vanilla JavaScript**. It features a modern layout with sections for features, testimonials, call-to-action, and footer. The project also includes a **dark/light mode toggle** powered by TailwindCSS and local storage.

<image src="./images/fylo-landing-page.png" />

## Live Site URL

- <https://fylo-kappa-one.vercel.app/>

## 🚀 Features

- Responsive design (mobile-first with TailwindCSS)
- Dark/Light mode toggle with local storage persistence
- Smooth scrolling navigation
- Hero section with call-to-action
- Features and productivity showcase
- Customer testimonials
- Email input for early access
- Footer with links and social media icons

## 🛠️ Tech Stack

- **HTML5**
- **TailwindCSS**
- **Vanilla JavaScript**
- **Google Fonts** (`Open Sans`, `Raleway`)

## 🎨 Customization

- Update fonts via Google Fonts in the `head`.
- Replace icons and images in the images/ folder.
- Adjust Tailwind classes in index.html for layout tweaks.
- Modify dark mode colors in your Tailwind config if you’re using a build setup.

## 📜 License

- This project is for educational/demo purposes.
- Feel free to fork and customize it for personal use.

## Usage

Install dependencies

```
npm install
```

Run Tailwind CLI in watch mode

```
npm run dev
```

You can use tailwind classes in any .html files in the root directory

Put any custom CSS that you may have in the **src/input.css** file

Add any config values to the **tailwind.config.js** file

To build once, run

```
npm run build
```

You only need to deploy your html files and css/style.css

👨‍💻 Built with ❤️ using HTML, TailwindCSS, and JavaScript.
