# Aldor Web Designs — site source

Static site: `index.html`, `styles.css`, `script.js`, `favicon.svg`. No build step,
no framework — just open `index.html` in a browser to preview locally.

## Before you launch — things to edit

Search the files for `EDIT ME` comments. Right now that's:

- `index.html` → the contact email (`hello@aldorwebdesigns.com`)
- `index.html` → the three "starting at" prices in the Packages section

The "Why Aldor" and process copy is real copy, not placeholder — edit freely,
but it's ready to ship as-is.

Since GitHub Pages is static hosting only, the `mailto:` link is the simplest
working contact method with zero setup. If you want an actual contact **form**
later, a service like Formspree or Web3Forms can post a form's data to your
email with a couple lines of HTML — no backend needed. Happy to wire that up
whenever you're ready.

## 1. Create the GitHub repo (PowerShell, gh CLI)

From inside this folder:

```powershell
cd path\to\aldor-site
git init
git add .
git commit -m "Initial site"
gh repo create aldor-web-designs --public --source=. --remote=origin --push
```

`gh repo create` with `--source=. --push` creates the GitHub repo and pushes
your existing local commit in one step — no separate `git remote add` needed.

If you'd rather keep it private until launch, swap `--public` for `--private`
(GitHub Pages works on private repos too, but only on paid plans — switch it
to public before enabling Pages if you're on a free personal account).

## 2. Turn on GitHub Pages

```powershell
gh api -X POST repos/:owner/aldor-web-designs/pages `
  -f "source[branch]=main" -f "source[path]=/"
```

Or via the web UI: repo → **Settings → Pages** → Source: `Deploy from a branch`
→ Branch: `main`, folder: `/ (root)` → Save.

Your site will be live at:

```
https://<your-github-username>.github.io/aldor-web-designs/
```

within a minute or two.

## 3. Point your domain at it (once you've bought one)

**a. Add a `CNAME` file to the repo** containing just your domain, e.g.:

```
aldorwebdesigns.com
```

```powershell
"aldorwebdesigns.com" | Out-File -FilePath CNAME -NoNewline -Encoding ascii
git add CNAME
git commit -m "Add custom domain"
git push
```

**b. Set DNS records with your domain registrar:**

For an apex domain (`aldorwebdesigns.com`), add **A records** pointing to
GitHub's four Pages IPs:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

For a `www` subdomain, add a **CNAME record**:

```
www   →   <your-github-username>.github.io
```

Most people do both — apex + www — and let one redirect to the other. You can
set that preference in **Settings → Pages** once the domain shows as verified
(DNS can take anywhere from a few minutes to a few hours to propagate).

**c. Enforce HTTPS.** Once GitHub finishes provisioning the certificate
(usually well under an hour after DNS resolves), check **Enforce HTTPS** in
**Settings → Pages**.

## Updating the site later

```powershell
git add .
git commit -m "Update copy"
git push
```

Pages redeploys automatically on every push to `main`, usually within a minute.
