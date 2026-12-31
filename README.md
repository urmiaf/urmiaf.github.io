# Atika Farzana Urmi, PhD — Website starter

## What is included
- `index.html`: responsive public academic portfolio
- `styles.css` and `script.js`: styling and small-screen navigation
- `assets/Atika_Farzana_Urmi_CV.pdf`: CV download
- `library.html`: preview of the planned private learning library (NOT secure or login-protected yet)

## Hosting recommendation (free)
Use **GitHub Pages** for the public portfolio. It can host this static website at no cost. A custom domain is optional and may cost money.

For the private learning library, use a separate backend such as **Supabase Free** for authentication, database metadata, and private file storage. This requires creating a Supabase project, configuring a private storage bucket and row-level security policies, and connecting its project keys. Those credentials are deliberately not included in this starter. Do not treat `library.html` as protected.

## Publish the public site with GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a new public repository named `yourusername.github.io` (or any repository name).
3. Upload the contents of this folder (not the outer folder) to the repository.
4. In repository Settings → Pages, choose deployment from the `main` branch and `/ (root)`.
5. Wait for GitHub Pages to publish; the site URL will be shown in that settings page.

## Before publishing
- Review the wording and contact details.
- Confirm that you want your phone number publicly displayed. It is currently included because it appears in the supplied CV.
- Confirm that all publication citations and links are correct.
- Replace or remove any content you do not want public.

## Important privacy note
Do not upload private learning materials or confidential research data to the public GitHub repository. The private library must be implemented separately with authenticated access and private storage rules before use.
