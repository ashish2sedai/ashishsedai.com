# Ashish Sedai — personal blog

A small Jekyll site. GitHub Pages builds it for free; no software to install.

## 1. Put it online (GitHub Pages, free)
1. On github.com, create a new **public** repository (e.g. `blog`).
2. Click **Add file → Upload files**, drag in everything in this folder, and commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. In a minute the site is live at `https://ashish2sedai.github.io/blog/`.
   (If you use a project repo like `blog` *before* adding a domain, set `baseurl: "/blog"` in `_config.yml`; set it back to `""` once the custom domain is on.)

## 2. Buy and connect a domain
1. Buy the domain at a registrar such as Cloudflare Registrar, Porkbun or Namecheap (a .com is about $10–12 a year).
2. In the registrar's DNS settings add:
   - four **A** records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - one **CNAME** record: `www` → `ashish2sedai.github.io`
3. In GitHub **Settings → Pages → Custom domain**, type your domain (e.g. `ashishsedai.com`) and Save. Tick **Enforce HTTPS** once it's offered (can take up to a day).
4. In `_config.yml` set `url: "https://yourdomain.com"` and `email:` if you want an email shown.

## 3. Write a new post
1. In the repo, open the `_posts` folder → **Add file → Create new file**.
2. Name it `YYYY-MM-DD-short-title.md`, e.g. `2027-01-05-grid-and-data-centers.md`.
3. Start it with:
   ```
   ---
   layout: post
   title: "Your title here"
   description: "One sentence shown on the home page."
   tags: [energy, AI]
   ---
   ```
   then write the post below in plain text. Blank line = new paragraph, `## Heading`, `**bold**`, `*italic*`, `[link](https://...)`, `![photo](/assets/photo.jpg)`.
4. Commit. The post appears on the site in about a minute.

Images: upload them to the `assets` folder and reference them as `/assets/name.jpg`.

## Edit the basics
- Name, tagline, email: `_config.yml`
- Contact page: `contact.md`
- Colors and fonts: `assets/style.css`
