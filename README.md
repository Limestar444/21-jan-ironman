# 21JanIronman (21jan.org)

One-page site for the fundraiser. It is plain HTML, so there is nothing to install.

## Before you push

1. Open `index.html` and replace the two placeholders:
   - `PASTE_GOFUNDME_LINK_HERE` (appears twice) with your GoFundMe link
   - `PASTE_INSTAGRAM_LINK_HERE` with your Instagram link
2. Read the "Why I'm doing it" section and rewrite it in your own words.
3. Keep personal details out of this repo. It has to be public for free hosting. First name only, no school, no address, no phone number.

If a `PASTE_` placeholder is still in `index.html`, the deploy action stops on purpose, so a broken link never goes live.

## Set up the repo and hosting (one time)

1. Create a new **public** repo on GitHub (for example `21jan-site`).
2. Put these files in it and push to the `main` branch.
3. On GitHub go to **Settings > Pages**. Under **Source**, choose **GitHub Actions**.
4. Still on that page, type `21jan.org` under **Custom domain** and save.
5. At the place where you bought the domain, open the DNS settings (a parent will need to help) and add:
   - Four **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `YOUR-GITHUB-USERNAME.github.io`
6. Wait anywhere from a few minutes to a few hours, then tick **Enforce HTTPS** on the Pages settings page.

After that, every push to `main` updates the site in about a minute.

## When headspace replies

- Add the headspace logo only if the Approval Form says you may, and only the way they say.
- Update the footer wording to match what they tell you to say.
- If they ask for changes to any wording, edit `index.html` and push.
