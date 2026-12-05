# Pradeep Jadhav — Personal Portfolio

A personal portfolio website showcasing my technical skills, Java development projects, education, achievements, certifications and professional contact information.

**Live site:** [https://pradeepjadhav80.github.io/portfolio-main/](https://pradeepjadhav80.github.io/portfolio-main/)

## Developer

**Pradeep Jadhav** — Java Developer, Pune, Maharashtra, India

- GitHub: [pradeepjadhav80](https://github.com/pradeepjadhav80)
- LinkedIn: [pradeep-jadhav-889746289](https://www.linkedin.com/in/pradeep-jadhav-889746289/)
- LeetCode: [pradeep_jadhav](https://leetcode.com/u/pradeep_jadhav/)
- HackerRank: [pradeepjadhav901](https://www.hackerrank.com/profile/pradeepjadhav901)
- Email: [jadhavpradeep9080@gmail.com](mailto:jadhavpradeep9080@gmail.com)

## Technologies

HTML, CSS and JavaScript (no build step, no framework), together with the animation and UI libraries already used by the template:

- **Bootstrap 5** — grid and layout utilities
- **AOS** — scroll reveal animations
- **GSAP** — 3D project carousel
- **Vanilla Tilt** — image hover tilt effect
- **SweetAlert** — contact form dialogs
- **Typewriter (Typewriter.js)** — hero and preloader typing effect
- **Lottie Player** — contact section illustration
- **Font Awesome** — icons

## Project structure

```
index.html                     Single-page site (all sections)
css/main.css                   Theme, layout, section and icon styles
css/projects.css               3D carousel and project card styles
js/main.js                     Navigation, typing effects, project data, form handling
js/tilt.js                     Vanilla Tilt (third-party, unmodified)
js/counter.min.js              jQuery CounterUp (third-party, unmodified)
img/                           Profile images, project thumbnails, skill icons
img/thumbnails/                Project card screenshots
assets/                        Resume PDF (Pradeep_Jadhav_Resume.pdf)
```

## Running locally

This is a static site — there is no install or build step.

```bash
# from the repository root
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly in a browser, or use the VS Code "Live Server" extension.

An internet connection is required for the CDN-hosted libraries and fonts (Bootstrap, AOS, GSAP, Font Awesome, Google Fonts).

## Deployment (GitHub Pages)

The site deploys automatically through `.github/workflows/deploy.yml` on every push to `main`:

1. Push the repository to GitHub.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Push to `main`; the workflow publishes the site.
4. To use a custom domain, add a `CNAME` file containing your domain and configure it under **Settings → Pages**.

The canonical URL and Open Graph URLs in `index.html` are already set to the live GitHub Pages URL above.

## Resume

The "Resume" buttons link to `assets/Pradeep_Jadhav_Resume.pdf`. Place your PDF at that exact path.

## Contact form

The form submits to Formspree. The endpoint is configured in `js/main.js` via `FORMSPREE_ENDPOINT`. Messages are delivered to the mailbox set for that form in the Formspree dashboard (free plan). If the constant is ever emptied, the form stops sending and visitors are directed to email instead.

## License

Released under the [MIT License](/LICENSE) by Pradeep Jadhav.

## Attribution

This portfolio is built on an original MIT-licensed portfolio template by [Omkar Kshirsagar](https://github.com/kshirsagar-omkar). The original copyright notice is retained in [LICENSE](/LICENSE) as required by the MIT License. All personal content (name, biography, skills, projects, achievements, certifications, contact details and images) has been replaced.
