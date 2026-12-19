# MRCR — artist site

Static site (plain HTML/CSS/JS, no build step). Pages: Home, Music, Videos, Shop, Contact.

## Local preview

Just open `index.html` in a browser, or run a tiny server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Status / what's left

Done: transparent logo (hero + favicon), social + streaming links, live Spotify
player, contact emails, "coming soon" shop.

Still open:
- **Contact form** — create a free form at [formspree.io](https://formspree.io)
  and replace `YOUR_FORM_ID` in `contact.html` (see below). The email links
  already work regardless.
- **Videos** — paste specific YouTube embeds (or `VIDEO_ID`s) into `videos.html`.
- **Shop** — currently "coming soon"; add a store (e.g. Fourthwall) later.
- **Optional polish** — `--accent` color in `styles.css` (hero background photo is set).

## Contact form (Formspree)

The form posts to Formspree, which emails you each submission — no backend needed.
1. Sign up free at [formspree.io](https://formspree.io) using the inbox that
   should receive messages (his Gmail, or `mrcr@mrcrmusic.com` once forwarding
   is set up — see "Email on the domain" below).
2. Create a new form — it gives you an endpoint like `https://formspree.io/f/abcwxyz`.
3. In `contact.html`, replace `YOUR_FORM_ID` with that id (`abcwxyz`).

Free tier is 50 submissions/month. Alternative: AWS Lambda + SES to keep it all in AWS.

## Shop (print-on-demand)

Use **[Fourthwall](https://fourthwall.com)** — free, built for musicians, handles payments/shipping/tax/printing.
1. Create the store and add products (print-on-demand).
2. Set it up on a subdomain like `shop.mrcr.xx` (Fourthwall supports custom domains).
3. Either link the Shop page to it, or embed individual product snippets.

## AWS account & domain registration

The site lives in a **standalone AWS account in mrcr's own name, with his own
payment method** — NOT under Dexter's AWS Organization. Reason: an Organization
consolidates billing onto the management account, so his usage would land on
Dexter's bill. A standalone account means mrcr pays AWS directly ($0 cost to
Dexter), and he owns it outright from day one.

Dexter can still be the builder/admin without paying anything — mrcr grants him
access via an IAM user or IAM Identity Center.

Cost to mrcr: ~**$13/yr** domain + **~$0–2/mo** hosting (static site is within
Free Tier). Email forwarding is free.

Steps:

1. **mrcr creates the account** at [aws.amazon.com](https://aws.amazon.com) →
   his email as root user, **his own debit/credit card**, phone verification.
2. **Secure root:** IAM → enable MFA on the root user → do NOT create root
   access keys.
3. **Grant Dexter access:** IAM → create a user with `AdministratorAccess` (or
   set up IAM Identity Center). Dexter signs in there to build/deploy; charges
   stay on mrcr's card.
4. **Budget alert (optional):** Billing → Budgets → ~$10/mo with email alert.
5. **Register the domain:** Route 53 → Domains → Register domains →
   `mrcrmusic.com` (~$13/yr), Privacy protection enabled → purchase. A hosted
   zone is created automatically. Verify the registrant email when AWS emails
   (ICANN requirement).

Everything below (email forwarding, deploy) happens inside this account.

## Email on the domain (mrcr@mrcrmusic.com)

The contact address `mrcr@mrcrmusic.com` is **free forwarding** to his existing
Gmail — do this after the domain is registered:
1. Create a free account at [improvmx.com](https://improvmx.com) (or use
   Cloudflare Email Routing) and add `mrcrmusic.com`.
2. Add the **MX** (and SPF `TXT`) records it gives you into the Route 53 hosted
   zone for `mrcrmusic.com`.
3. Create the forward: `mrcr@mrcrmusic.com` → his Gmail.
4. (Optional) In Gmail, add "Send mail as" `mrcr@mrcrmusic.com` so replies come
   from the branded address.

No mailbox to host; mail just lands in his normal inbox. Upgrade to a real
mailbox later (Zoho free, or Google Workspace) if wanted.

## Deploy on AWS

Domain: **mrcrmusic.com** — register it in Route 53 first, then connect it below.

### Option A — AWS Amplify Hosting (recommended, simplest)

1. Push this folder to a Git repo (GitHub/CodeCommit).
2. AWS Console → **Amplify** → **Host web app** → connect the repo.
3. No build settings needed (static site) — set the output/root to this folder.
4. Amplify gives you a URL + free SSL + CDN. Add the custom domain under
   **Domain management**; since the domain is in **Route 53**, Amplify wires the
   DNS records automatically.

### Option B — S3 + CloudFront + Route 53 (manual)

1. Create an S3 bucket, enable **Static website hosting**, upload these files.
2. Create a **CloudFront** distribution in front of the bucket (set
   `index.html` as the default root object).
3. Request a certificate in **ACM** (us-east-1) for the domain.
4. In **Route 53**, add an **A / Alias** record pointing the domain at the
   CloudFront distribution.

Cost on either path is roughly $1–5/month plus the domain.
