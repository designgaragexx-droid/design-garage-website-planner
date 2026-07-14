# Design Garage Website Planning Quiz

A 7-step, single-page website planning quiz for Design Garage. Built as a
static React app (no build step) with one small serverless function for
submissions — deploy the whole folder as-is.

## Files

- `index.html` — the entire quiz (also mirrored as `Design Garage Website
  Planner.dc.html`, the source file — keep both in sync, or just deploy
  `index.html`).
- `api/submit.js` — serverless function that emails a submission via
  Resend when the client clicks "Submit My Website Plan."
- `support.js` — small runtime the app depends on. Required, do not remove.
- `colors_and_type.css` — Design Garage brand tokens (colors, type).
- `fonts/` — brand font files.
- `assets/` — logo/star-mark images.

## How submission works

The client never leaves this page and never sees any third-party form.
Clicking "Submit My Website Plan" sends every answer in the background to
`/api/submit` (your own serverless function), which uses Resend to email
the full plan to you. On success, the quiz shows its existing Thank You
step. On failure, it shows a friendly error and lets the client try again
without losing anything they entered.

Uploaded files under 4MB are attached to the email itself; larger files
are still listed by name in the email (flagged as not attached), since
Vercel serverless functions cap request bodies at roughly 4.5MB.

---

## Full setup walkthrough (assumes zero prior experience)

### 1. Create a Resend account

1. Go to **resend.com** and click **Sign Up**. Use whatever email you want
   your quote notifications sent to (or any email — you'll set the
   destination separately in step 4).
2. Verify your email address (Resend emails you a confirmation link).
3. You'll land on the Resend dashboard.

### 2. Get your Resend API key

1. In the Resend dashboard, go to **API Keys** in the left sidebar.
2. Click **Create API Key**. Give it any name, e.g. "Design Garage Planner."
3. Leave permissions as the default (full access is fine).
4. Click **Create**. Resend shows you the key **once** — copy it
   immediately and paste it somewhere safe (you'll paste it into Vercel in
   step 5). It looks like `re_xxxxxxxxxxxxxxxxxxxxxxxx`.

You do not need to verify a domain to get started — Resend's shared test
sender (`onboarding@resend.dev`) works out of the box for sending to your
own inbox. If you later want emails to arrive "from" your own domain
(e.g. `noreply@designgarage.com`), come back to Resend's **Domains** tab
and follow their DNS verification steps, then set `FROM_EMAIL` (step 4)
to an address on that domain.

### 3. Push this project to GitHub (if you haven't already)

1. Create a new repository on **github.com** (or reuse one you already
   have for this project).
2. Upload/push everything in this folder to that repository, keeping the
   folder structure intact (`index.html`, `api/submit.js`, `support.js`,
   `colors_and_type.css`, `fonts/`, `assets/` all at the same level).

### 4. Create the Vercel project

1. Go to **vercel.com**, sign in (or sign up — you can use your GitHub
   account to sign in directly).
2. Click **Add New… → Project**.
3. Select the GitHub repository you just created/pushed to.
4. Framework Preset: choose **Other**. Leave Build Command and Output
   Directory blank — this project has no build step.
5. Before clicking Deploy, open **Environment Variables** on this same
   screen and add:
   - `RESEND_API_KEY` → paste the key you copied in step 2.
   - *(optional)* `TO_EMAIL` → website plans are already set to email
     **design.garage.xx@gmail.com** by default. Only add this variable if
     you want to send somewhere else instead.
   - *(optional)* `FROM_EMAIL` → only add this once you've verified a
     domain in Resend; otherwise leave it out and it will default to
     Resend's test sender.
6. Click **Deploy**. Vercel will build and give you a live URL like
   `https://your-project.vercel.app`.

If you already deployed before adding the environment variables: go to
**Project → Settings → Environment Variables**, add them there instead,
then redeploy (step 6 below).

### 5. Redeploying after any change

Any time you (or I) push a code change to the connected GitHub repo,
Vercel redeploys automatically — no action needed. If you only changed an
environment variable and didn't change code, go to the **Deployments**
tab of your Vercel project, open the most recent deployment, and click
**Redeploy** (top-right "..." menu → Redeploy) so the function picks up
the new value.

### 6. Test it

1. Open your live Vercel URL in a browser.
2. Click through the quiz: pick a package, an add-on or two, fill in the
   timeline step, and on the review step fill in your name, business
   name, and email.
3. Click **Submit My Website Plan**.
4. You should land on the Thank You step within a couple seconds, and an
   email should arrive at the `TO_EMAIL` address within a minute or two
   (check spam the first time).
5. If you see the error message instead: open your Vercel project →
   **Deployments** → the latest deployment → **Functions** tab → click
   `api/submit` to view its logs. The error there will usually say
   exactly what's missing (e.g. a typo'd environment variable name).

### 7. Embedding in Showit

Add an **Embed Code** block in Showit and use:

```html
<iframe
  src="https://your-project.vercel.app"
  style="width:100%; height:100vh; border:0;"
  title="Design Garage Website Planner"
></iframe>
```

Set the block's height to fill the viewport (or a fixed height like
`900px`) since the quiz doesn't manage its own iframe height.

---

## Editing copy, pricing, and add-ons

Everything editable — package names, includes, pricing, add-on categories
and items, branding options, and the "how it works" steps — lives in one
`DG_CONFIG` object at the top of the component's logic in `index.html` /
`Design Garage Website Planner.dc.html`. Edit values there; no other file
needs to change.

## Editing the email itself

The email's layout and copy live in `api/submit.js`. Look for the `html =`
block near the middle of the file.
