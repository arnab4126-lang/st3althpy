# st3alth.py — personal website

A lightweight, responsive static website for Alif Ibn Zaman Arnab (st3alth.py).
No build step or package installation is required.

## Before publishing

1. Choose your final Vercel project name. The resulting URL will look like `https://your-project-name.vercel.app`.
2. Open `index.html`, `robots.txt`, and `sitemap.xml`.
3. Replace every instance of `https://YOUR-VERCEL-DOMAIN.vercel.app` with your actual deployed URL.
4. In `index.html`, replace `ADD-YOUR-PUBLIC-EMAIL@example.com` with an email address you are comfortable making public.
5. Add only real, active social-profile links. The current site intentionally does not invent profile URLs.
6. Review the project descriptions and remove anything you do not want public.

## Deploy on Vercel (free Hobby plan)

This is a plain static HTML/CSS/JS website.

1. Create or sign in to GitHub: https://github.com
2. Create a new public repository named `st3althpy`.
3. Upload the contents of this folder (not the outer folder itself) to the repository.
4. Visit https://vercel.com/new and sign in with GitHub.
5. Import the `st3althpy` repository.
6. Choose **Other** if asked for a framework. Leave the build command empty. Set the output directory to `.` if Vercel asks for one.
7. Deploy. Vercel will assign a URL ending in `.vercel.app`.
8. Update the three URL placeholders in the files, commit the changes to GitHub, and Vercel will redeploy automatically.

Vercel Hobby is intended for personal, non-commercial use. Review its current terms if this site becomes part of a commercial business workflow.

## Google indexing

1. Open https://search.google.com/search-console/
2. Add a **URL-prefix property** for your exact live Vercel URL, including `https://`.
3. Verify ownership using the HTML file or meta-tag method offered by Search Console. If using a meta tag, add the exact tag Google provides inside the `<head>` of `index.html`, then redeploy.
4. In Search Console, open **Sitemaps** and submit `sitemap.xml`.
5. Open **URL Inspection**, enter your homepage URL and select **Request indexing**.
6. Repeat URL Inspection after meaningful updates. Indexing and ranking are not guaranteed and may take time.

## Before requesting indexing

- Make sure the site loads publicly without a login.
- Check that `robots.txt` and `sitemap.xml` use your actual live URL.
- Confirm the canonical URL and JSON-LD URL match the live domain.
- Add a real profile photo only if you want one publicly associated with this identity.
- Add real social links to the Person JSON-LD `sameAs` array and the visible page once confirmed.
- Keep your name, alias and short biography consistent across public profiles.

## Files

- `index.html` — website content, metadata and Person/ProfilePage structured data
- `styles.css` — responsive dark visual system
- `script.js` — mobile navigation and footer year
- `favicon.svg` — simple brand icon
- `robots.txt` — crawler access and sitemap location
- `sitemap.xml` — homepage sitemap

## Important

This site presents you as a student and independent digital creator who is actively exploring several fields. It deliberately avoids unverified credentials, client results, follower counts, certifications or claims of professional mastery.
