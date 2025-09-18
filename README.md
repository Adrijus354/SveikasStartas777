# Sveikas Startas — galutinis SPA
- Vite + React + Tailwind + React Router
- Puslapiai: Home, Plans, Questionnaire (vietinė anketa), Contact, Privacy, Terms, FAQ, Success, 404
- Stripe redirect -> /questionnaire?plan=basic|popular|premium
- Formspree integracija (atsakymai į el. paštą): `src/pages/Questionnaire.jsx` – `FORM_ENDPOINT`
- PDF (jsPDF) sugeneruojamas klientui po pateikimo
- Minimalistinis pastelinis dizainas
- Cookie sutikimo juosta

## Deploy į Vercel
- Įkelk šiuos failus į GitHub repo ŠAKNĮ (ne į sub-aplanką)
- Vercel → Add New Project → Import Repo
- Framework: **Vite**
- Build Command: `npm run build`
- Output Directory: `dist`
- `vercel.json` nenaudojamas

## Stripe After payment redirect
- Basic → https://JŪSŲ-DOMENAS/questionnaire?plan=basic
- Popular → https://JŪSŲ-DOMENAS/questionnaire?plan=popular
- Premium → https://JŪSŲ-DOMENAS/questionnaire?plan=premium
