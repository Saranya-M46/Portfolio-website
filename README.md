# Portfolio — Contact Form Setup & Testing

This repository contains `portfolio.html`, a single-page portfolio site with a contact form.

What I implemented for you:
- Safe EmailJS loading and initialization (reads user ID from meta tag).
- Mailto fallback if EmailJS isn't available.
- Stronger client-side validation and improved UI feedback for form status.
- Small CSS helpers to avoid inline styles.

Quick setup
1. Open `portfolio.html` and replace the meta tag `content="YOUR_USER_ID"` with your EmailJS user id:
   <meta name="emailjs-user-id" content="YOUR_REAL_USER_ID">

2. Configure EmailJS:
   - Create an account at https://www.emailjs.com/
   - Create an email service and a template.
   - Note your Service ID (e.g. `service_xxx`) and Template ID (e.g. `template_xxx`).
   - Update the `send` call in the script if you used different IDs (search for `service_3ic94m1` and `template_sde9svm`).

Testing locally
- Open `portfolio.html` in your browser (double-click the file). The form will:
  - Use EmailJS if configured and reachable.
  - Otherwise open the user's email client using `mailto:`.

Test cases
- Success (EmailJS configured): submit a filled form and expect the success message.
- Failure (EmailJS network error): you should either see a helpful error message or the mailto fallback.
- Offline: mailto fallback will open the mail client.

Notes
- The site uses a meta tag to avoid hardcoding secrets into the JS. This still keeps the ID in the HTML, so treat it as public (EmailJS user ID is not a secret but keep templates and service config secure in EmailJS dashboard).
- If you want me to populate your real EmailJS ID and Service/Template IDs directly into the file, paste them here and I will update the file.

If you want, I can also:
- Add visible icons for success/error.
- Replace the mailto fallback with a server-side endpoint (requires a backend).
- Add automated tests (unit tests with a headless browser) to validate behavior.

Deployment (GitHub Pages)
1. I added a GitHub Actions workflow at `.github/workflows/deploy-pages.yml` that will deploy the repository root to the `gh-pages` branch whenever `main` is pushed.
2. To enable Pages:
   - In your repository on GitHub, go to Settings → Pages.
   - Choose the `gh-pages` branch and the `/ (root)` folder.
   - Save and the site will be published after the workflow completes.

Note: The first workflow run will create the `gh-pages` branch and publish the site. You can monitor Actions → Deploy to GitHub Pages for progress.
