# Unified Mixed Depression – Interactive Tool (Vercel Bundle)

**Platform:** Vite + React  
**Purpose:** Client-side interactive tool to assist clinicians in identifying mixed depression subtypes (AgMD, IDMD, AxMD) using a Koukopoulos-informed, ACE-dimensional approach.

---

## Quick Deploy to Vercel

1. Create a new GitHub repo and upload this folder, or drag this folder directly into Vercel.
2. Go to https://vercel.com → New Project → Import your repo (framework preset: **Vite**).
3. Click **Deploy**. You’ll get a live URL like:

   ```
   https://mxd-interactive.vercel.app
   ```

No environment variables or server required (100% static).

---

## Local Development

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

---

## Embed in Squarespace (or any site)

Add an **Embed → Code** block with:

```html
<iframe
  src="https://mxd-interactive.vercel.app"
  width="100%"
  height="1000"
  style="border:none; border-radius:12px;"
  title="Unified Mixed Depression Tool"
></iframe>
```

Adjust the `height` to fit your page (e.g., 900–1200).

---

## Clinical Notes

- Educational prototype only. Not a medical device.
- No PHI stored; everything runs in the browser.
- Avoid SSRIs in states of pronounced activation (agitation, insomnia, impulsivity).

---

## Customization

- Accent color (blue) is set in `src/styles.css` via CSS variables.
- No branding is displayed in the UI, per request.

---

## Credits

Conceptual framework based on Koukopoulos, Perugi, and Malhi (ACE). Built for clinician education.
