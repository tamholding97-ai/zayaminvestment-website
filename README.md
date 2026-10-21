# Zayam Investment: website

The official website of Zayam Investment (زيام للاستثمار), the investment arm of Tam Holding Group, Lusail, Qatar.
It is a static website (plain HTML, CSS and JavaScript). There is nothing to install or build, and it runs on any web hosting.

- English: `index.html` → `https://zayaminvestment.com/`
- Arabic (right-to-left): `ar/index.html` → `https://zayaminvestment.com/ar/`
- Each of the 7 services opens its own detail view (for example `/#/service/strategic-investment`) in both languages.

---

## 1. Run it on your computer

**Quickest:** open the folder and double-click `index.html`. It opens in your browser. The العربية button opens the Arabic page.
You need an internet connection for the fonts.

**Like a real server (optional):** open a terminal in this folder and run one of these:

```
python -m http.server 8000
```
or, if you have Node.js:
```
npx serve .
```
Then open http://localhost:8000 (or the address `serve` prints).

> On your computer the contact form may open your email app instead of sending directly.
> That is normal. Direct sending starts working once the site is on its real domain (see section 4).

---

## 2. What's in the folder

```
index.html            English page
ar/index.html         Arabic page
404.html              "Page not found" page (English + Arabic)
assets/css/style.css  all styles (colours, fonts, layout, animations)
assets/js/main.js     loader, scroll effects, service pages, contact form, language switch
assets/img/           photos, partner logos, background, share-preview image
assets/icons/         browser-tab and phone icons
favicon.ico           browser-tab icon for older browsers
site.webmanifest      app icon settings for phones
sitemap.xml           list of pages for Google
robots.txt            tells search engines the site may be indexed
.htaccess             hosting settings (404 page, speed, caching, optional https redirect)
```

---

## 3. Changing text, images or contact details

| What | Where |
|---|---|
| English text on the main page | `index.html` |
| Arabic text on the main page | `ar/index.html` |
| Service detail pages (descriptions, "Key focus" points) and form messages | `assets/js/main.js`: the `var D=` block at the top. Every text has an `"en"` and an `"ar"` version. |
| Contact email | `index.html`, `ar/index.html` (the `mailto:` links) and `FORM_TO` in `assets/js/main.js` |
| A photo | Replace the file in `assets/img/` with a new one **using the same file name** |

After changing `style.css` or `main.js`, change `?v=1` to `?v=2` (then `?v=3`, …) where those files are linked near the top and bottom of **both** `index.html` and `ar/index.html`. That makes visitors' browsers load the new version.

**Different domain?** The site is set up for `https://zayaminvestment.com`. If it goes on another domain, search and replace `https://zayaminvestment.com` in `index.html`, `ar/index.html`, `sitemap.xml` and `robots.txt`. Replace only the `https://` address, not the email address.

---

## 4. Put it online (Hostinger, cPanel or any similar hosting)

1. Log in to your hosting panel → **File Manager** → open **`public_html`**.
2. Delete the host's default page if there is one (`default.php`, `index.php` or a placeholder `index.html`).
3. **Upload** `zayam-website.zip` → right-click → **Extract**.
   Make sure `index.html` ends up **directly inside `public_html`**. If it landed in `public_html/zayam-website/`, select everything inside that folder and **Move** it up into `public_html`.
   `.htaccess` is a hidden file. Turn on "Show hidden files" in File Manager settings to see it.
4. Turn on free SSL (the padlock):
   - Hostinger: **Security → SSL → Install**
   - cPanel: **SSL/TLS Status → Run AutoSSL**

   Then open `.htaccess` and remove the `#` from the three lines under "Send every visitor to the secure https:// address".
5. Open your domain and check the English page and `/ar/`.
6. **Activate the contact form (one time only):**
   - Send a test message from the website's form.
   - Check the inbox of **info@zayamrock.com** (and the spam folder) for an email from **FormSubmit** titled "Activate Form" and click **Activate**.
   - From then on every message from the website arrives in that inbox. If sending ever fails, the visitor's email app opens instead, so no enquiry is lost.
7. Optional: in Google Search Console, add the domain and submit `https://zayaminvestment.com/sitemap.xml` so Google finds both language pages.

---

## 5. Put it on GitHub

1. On github.com click **New repository** (https://github.com/new).
   - Name: `zayam-website`
   - Choose **Private** (or Public)
   - **Do not** tick "Add a README", ".gitignore" or "license". The folder already has them.
   - Click **Create repository**.
2. Open a terminal **inside this folder**:
   - Windows: open the folder, right-click an empty area → **Open Git Bash here** (or **Open in Terminal**)
   - Mac: right-click the folder → **New Terminal at Folder**
3. Copy-paste these lines. Replace `YOUR-USERNAME` with your GitHub username:

```
git init
git add .
git commit -m "Zayam Investment website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/zayam-website.git
git push -u origin main
```

If git says it doesn't know who you are, run these once with your own details, then run the `git commit` line again and continue:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Saving changes later:**

```
git add .
git commit -m "Describe what you changed"
git push
```

---

Made by [Sayndtech](https://sayndtech.com) · © 2026 Zayam Investment
