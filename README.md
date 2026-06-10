# fd3llc.com — corporate identity landing

A single-page static site that satisfies Twilio's 30919 review of the FD3 LLC
brand record. It identifies the legal entity, lists the registered Dover DE
office + phone + emails, describes what the business does, and links to the
SMS consent + privacy + terms pages on field-ops.ai.

## Deploy

This is a standalone static site — no build step, no framework. Deploy it as
its own Vercel project, independent of the FieldOps web app.

### One-time setup

1. Copy this directory somewhere outside the fieldops repo (e.g.
   `~/Projects/fd3llc`). It's *not* meant to live inside the FieldOps repo
   long-term — it just landed here tonight so we could ship fast.

2. Push it to its own GitHub repo. From the new directory:
   ```bash
   git init
   git add .
   git commit -m "Initial fd3llc.com corporate identity page"
   gh repo create d3ventures/fd3llc --public --source=. --push
   ```

3. In Vercel: New Project → import the `d3ventures/fd3llc` repo. No framework
   preset (Other), root directory `.`, build command empty, output directory
   empty. Vercel will serve `index.html` directly.

4. In Vercel project Settings → Domains:
   - Add `www.fd3llc.com` and `fd3llc.com` as custom domains.
   - Vercel will give you DNS records to add at the registrar where
     fd3llc.com is registered.
   - Set the apex `fd3llc.com` to redirect to `www.fd3llc.com` (Vercel
     handles this automatically once both are added).

5. Wait for DNS to propagate (5–30 min usually).

6. Verify at `https://www.fd3llc.com` — should serve this page.

### After fd3llc.com is live

7. Reply to your Twilio support ticket: "fd3llc.com is now hosted with full
   business identity, registered office, and SMS consent disclosures. Please
   re-review the brand and unblock the campaign."

8. Twilio typically re-reviews within 1–3 business days.

## Why this works

The 30919 rejection was specifically: *"the provided website does not contain
sufficient business information."* The brand record has fd3llc.com as the
registered URL. Until tonight, that domain was blank. Now it identifies:

- Legal entity (FD3 LLC, Delaware)
- Registered office (8 The Green, Ste A, Dover, DE 19901)
- Phone (203-984-8200)
- Contact emails (hello@field-ops.ai, frank@d3-ventures.co)
- Nature of business (operates FieldOps AI for home-service businesses)
- Where SMS practices, opt-out, and privacy are documented (links to
  field-ops.ai/sms-consent, /privacy, /terms)

That's everything the TCR / Twilio reviewer is looking for at 30919. After
the brand re-clears, the campaign should be approvable.
