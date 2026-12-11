# Pushing this to GitHub

Run these in Terminal on your Mac. Replace OWNER with your GitHub
username or org (e.g. `marengo165`).

## One time

```bash
cd ~/Sites/cepta-site
git init -b main
git add .
git commit -m "CEPTA site: public page, budget dashboard, staff request forms"

# with the gh CLI:
gh repo create OWNER/cepta --public --source=. --remote=origin --push

# or, if you made the empty repo on github.com first:
git remote add origin https://github.com/OWNER/cepta.git
git push -u origin main
```

## Turn on Pages

```bash
gh api -X POST repos/OWNER/cepta/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

Or in the browser: Settings -> Pages -> Deploy from a branch -> main -> / (root).

Live within about a minute at `https://OWNER.github.io/cepta/`.

## Later changes

```bash
cd ~/Sites/cepta-site
git add -A && git commit -m "describe the change" && git push
```

## Optional: district subdomain

```bash
echo "cepta.marengo165.org" > CNAME
git add CNAME && git commit -m "Custom domain" && git push
```

Then add a DNS CNAME record pointing `cepta.marengo165.org` at
`OWNER.github.io`, and set the custom domain under Settings -> Pages
with Enforce HTTPS ticked.
