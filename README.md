# Kumowiz Technologies website

The company website for **kumowiz.com**. It is a single static page, so it needs no build tools, no server and no database.

```
kumowiz-website/
├── public/               # ← the website: only this folder is deployed
│   ├── index.html        # the whole site: content, styles and scripts
│   └── assets/
│       ├── kumowiz-logo.png
│       └── kumowiz-icon.png
├── README.md             # this file (kept in the repository, never deployed)
└── .gitignore
```

**Hosting plan:** the site is hosted on **Cloudflare Pages** at `www.kumowiz.com`. The bare domain `kumowiz.com` forwards to `www`. Only the website DNS records change. The **MX records and email are not touched**, so email keeps working exactly as before.

---

## 1. Edit and preview locally

Most content lives in plain lists near the bottom of `public/index.html`, inside the `<script>` block:

| What to change | Look for |
| --- | --- |
| Services | `const services=[` |
| Case studies | `const cases=[` |
| Tech stack | `const tech={` |
| Blog cards (Resources → Blogs) | `const blogs=[` |

To add a blog post, add an entry to `blogs` and set `url` to the LinkedIn article link. If `url` is left empty, the card shows "Coming soon".

To preview, either open `public/index.html` in a browser, or run a local server:

```bash
python3 -m http.server 8080 --directory public
# then visit http://localhost:8080
```

## 2. Build

There is **no build step**. The files in `public/` are deployed as they are.

| Cloudflare Pages setting | Value |
| --- | --- |
| Framework preset | None |
| Build command | *(leave empty)* |
| Build output directory | `public` |

> Only `public/` is published. Everything else in the repository (this README, notes, future tooling) stays private to the repository. Never put private files inside `public/`.

## 3. Put the project on GitHub

The folder is already a Git repository with a first commit. To put it on GitHub:

1. On <https://github.com/new>, create a repository named `kumowiz-website`. Choose **Private**. Don't add a README, .gitignore or licence (the project already has them).
2. In the project folder, run (replace `<account>` with the GitHub user or organisation):

```bash
git remote add origin https://github.com/<account>/kumowiz-website.git
git push -u origin main
```

Day-to-day after that:

```bash
git add -A
git commit -m "Describe the change"
git push
```

## 4. First deployment to Cloudflare Pages

You need a Cloudflare account (the free plan is enough). The domain's DNS does **not** need to move to Cloudflare.

### Option A: Connect the GitHub repository (recommended)

Every push to `main` then deploys automatically.

1. Sign in at <https://dash.cloudflare.com>, then go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Authorise GitHub and pick the `kumowiz-website` repository. Cloudflare only needs access to this one repository.
3. Project name: `kumowiz-website`. This becomes the address `kumowiz-website.pages.dev`.
4. Production branch: `main`. Use the build settings from section 2: no framework, empty build command, output directory `public`.
5. Click **Save and Deploy**.
6. Open `https://kumowiz-website.pages.dev` and check that the page, logo and icon load.

Pushes to other branches get their own preview address, which is handy for reviewing a change before it goes to `main`.

### Option B: Upload from the dashboard

**Workers & Pages → Create → Pages → Upload assets**, name it `kumowiz-website`, and upload the **contents of `public/`** (`index.html` and `assets/`), not the whole project folder.

### Option C: Deploy from the command line

Needs Node.js 18 or later.

```bash
cd kumowiz-website
npx wrangler login                                               # one-time browser sign-in
npx wrangler pages deploy public --project-name=kumowiz-website
```

A project created with Option B or C can't be switched to Git later. Pick Option A if you plan to deploy from GitHub.

## 5. Connect www.kumowiz.com

### 5.1 Save a copy of the current DNS records

Before changing anything, sign in where the kumowiz.com DNS is managed (usually the domain registrar). Take a screenshot or export of **all** records. If anything goes wrong, this copy is what you roll back to.

### 5.2 Add the custom domain in Cloudflare

1. In the Pages project, open **Custom domains → Set up a custom domain**.
2. Enter `www.kumowiz.com` and continue.
3. Cloudflare shows the record to create. It will look like this:

| Type | Name | Target / Value | TTL |
| --- | --- | --- | --- |
| CNAME | `www` | `kumowiz-website.pages.dev` | Auto or 300 |

### 5.3 Add the www record at your DNS provider

1. If a `www` record already exists (an A or CNAME pointing to the old host), **edit it** to the CNAME above. Don't add a second one.
2. Save, then go back to Cloudflare and click **Check DNS records** / **Activate domain**.
3. Cloudflare verifies the record and issues the HTTPS certificate automatically. This usually takes a few minutes, but can take up to 24 hours.

### 5.4 Forward kumowiz.com to www

At the registrar, set up **domain / URL forwarding**:

| Setting | Value |
| --- | --- |
| From | `kumowiz.com` |
| To | `https://www.kumowiz.com` |
| Type | Permanent (301) |
| Forward path | On, if offered (so `kumowiz.com/x` goes to `www.kumowiz.com/x`) |
| Masking / framing | Off |

The registrar may change the bare domain's A record to point to its forwarding server. That is expected: it is a website record, not an email record.

> Check whether the registrar's forwarding works over **HTTPS**. Some only forward `http://kumowiz.com`, so visitors who type `https://kumowiz.com` see a certificate warning. If that happens, ask the registrar for an HTTPS-capable redirect, or bring it up before going further.

### 5.5 Records that must NOT change

Leave these exactly as they are:

- **MX** records (mail delivery)
- **TXT** records for SPF, DKIM, DMARC and domain verification (Google, Microsoft and so on)
- Email-related **CNAME**s, such as `autodiscover`, `mail`, `webmail` or the DKIM selectors
- Any other subdomain that isn't the website

The only records that change are `www` and the bare domain's forwarding.

## 6. Check it's live

```bash
dig +short www.kumowiz.com CNAME   # expect: kumowiz-website.pages.dev.
curl -sI https://www.kumowiz.com | head -1          # expect: HTTP/2 200
curl -sI http://kumowiz.com | grep -i '^location'   # expect: https://www.kumowiz.com/
dig +short kumowiz.com MX          # must be the same as your saved copy
```

Then check by hand:

- [ ] `https://www.kumowiz.com` loads with a padlock, the logo and the favicon.
- [ ] `kumowiz.com` and `https://kumowiz.com` both end up at `https://www.kumowiz.com`.
- [ ] Every menu item scrolls to its section, and the Resources dropdown works.
- [ ] Case study pop-ups open and close.
- [ ] On a phone, the ☰ menu opens and the page doesn't scroll sideways.
- [ ] The contact form opens an email to reachus@kumowiz.com.
- [ ] **Email:** send a test email to reachus@kumowiz.com from an outside address (e.g. Gmail), and reply to it. Both directions should work.

DNS changes can take from a few minutes up to 48 hours to reach everyone, depending on the old records' TTL.

## 7. Updating the site

1. Edit `public/index.html` (or the files in `public/assets/`), then preview locally.
2. Deploy again:
   - **GitHub (Option A):** commit and `git push`. Cloudflare deploys `main` automatically.
   - **Dashboard (Option B):** Pages project → **Create deployment** → upload the contents of `public/`.
   - **Command line (Option C):** `npx wrangler pages deploy public --project-name=kumowiz-website`
3. The change is live within a minute or two. DNS doesn't change again.

To undo a bad update, open the Pages project → **Deployments**, choose the previous deployment, then **Rollback to this deployment**.

## 8. Rolling back the domain

If something goes wrong with the domain itself:

1. At the DNS provider, set the `www` record and the bare-domain forwarding back to the values in your saved copy (step 5.1).
2. In Cloudflare Pages → **Custom domains**, remove `www.kumowiz.com`.

Email isn't affected either way, because its records were never changed.

## Notes

- **Contact form:** it opens the visitor's email app with a message to reachus@kumowiz.com. It doesn't send anything from a server, so no backend or API keys are needed. To collect enquiries without the email app, it needs a form service or a Cloudflare Pages Function. That's a separate change.
- **Fonts** load from Google Fonts. Everything else is in `public/`.
