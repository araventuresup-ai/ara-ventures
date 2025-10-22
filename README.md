# ARA Ventures — Pro (Vite + React + Tailwind)

This is the Pro version of the ARA Ventures website, ready for local development and Vercel deployment.

## What’s included
- WhatsApp 'Order Now' integration (number: +91 88586 80556)
- Contact form integrated with Formspree (you must provide a Formspree form ID)
- SEO meta tags, favicon, and Open Graph tags
- Vercel config (`vercel.json`) for easy deployment

## Quick start (local)
1. Install dependencies:
```bash
npm install
```

2. Run dev server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
npm run preview
```

## Formspree setup (one-time)
1. Go to https://formspree.io and sign up (free tier available).
2. Create a new form and set the destination email to: **araventuresup@gmail.com**
3. Copy the generated **form ID** (it looks like `f/abcdefg` or a short token).
4. In `src/App.jsx` replace the form action URL placeholder `https://formspree.io/f/{FORM_ID}` with the real URL (e.g. `https://formspree.io/f/abcdefg`).
5. Re-deploy to Vercel (or just use local dev).

## Vercel deploy
1. Create a Vercel account and connect your GitHub repo.
2. Push this project to a GitHub repository.
3. In Vercel, import the repo — Vercel will detect the Vite project.
4. (Optional) Set any environment variables in Vercel (not required for Formspree).

## Notes
- Replace `public/logo.jpeg` and `public/favicon.png` if you want different images.
- The Order Now button opens WhatsApp chat with a prefilled message.
- If you want, I can also (for a small extra step) set up the GitHub repo and connect Vercel for you — you'll need to grant access to your GitHub/Vercel account.
