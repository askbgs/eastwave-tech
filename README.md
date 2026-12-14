# EastWave Tech website

Static site: `index.html`, `favicon.svg`, `vercel.json`. No build step.

## Deploy on Vercel

**Option A: drag and drop (no tools needed)**
1. Sign in at https://vercel.com
2. Add New → Project → choose to deploy without Git / upload this folder
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy. You get a link like `eastwave-tech.vercel.app`.

**Option B: Vercel CLI**
```
npm i -g vercel
cd eastwave-tech
vercel          # first time: log in and accept the defaults
vercel --prod   # publish to production
```

**Option C: GitHub**
Push this folder to a GitHub repository, then in Vercel choose
Add New → Project → Import that repository → Deploy.
Every push then redeploys automatically.

## Custom domain
Vercel project → Settings → Domains → add `eastwavetech.com` (and `www.eastwavetech.com`),
then add the DNS records Vercel shows you at your domain registrar.

## Contact form
The form posts to the n8n webhook
`https://n8n.srv834342.hstgr.cloud/webhook/eastwave-contact`
(workflow "EastWave Tech - Website Contact Leads", which must stay published).
To lock it to your site only, set the webhook's Allowed Origins in n8n to your
Vercel or custom domain instead of `*`.
