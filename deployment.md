# Deployment Instructions — OrthoNow Landing Page

This is a static HTML file with no build step required. It can be deployed to any static hosting provider in under 5 minutes.

---

## Option 1 — Netlify (Recommended)

Netlify provides free HTTPS, automatic Brotli compression, global CDN, and instant deploys.

### Method A: Drag and Drop (fastest)
1. Go to [app.netlify.com](https://app.netlify.com)
2. Log in or sign up (free)
3. Drag the `orthonow/` folder onto the "Deploy manually" dropzone
4. Netlify assigns a URL like `https://random-name.netlify.app`
5. Optionally set a custom domain under **Domain Settings**

### Method B: CLI Deploy
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Authenticate
netlify login

# Deploy from the orthonow directory
cd /path/to/orthonow
netlify deploy --dir . --prod

# Output: Live URL
```

### Netlify Configuration (optional — create `netlify.toml`)
```toml
[build]
  publish = "."

[[headers]]
  for = "/index.html"
  [headers.values]
    Cache-Control = "no-cache, no-store, must-revalidate"
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Content-Security-Policy = "default-src 'self'; script-src 'self' 'unsafe-inline' https://www.googletagmanager.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self' https://api.hubapi.com https://api.karix.io https://www.google-analytics.com;"
```

---

## Option 2 — Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd /path/to/orthonow
vercel

# Follow prompts — select "no framework"
# Output: Live URL (e.g. https://orthonow-xxx.vercel.app)

# Production deploy
vercel --prod
```

### Vercel Configuration (`vercel.json`)
```json
{
  "version": 2,
  "builds": [{ "src": "index.html", "use": "@vercel/static" }],
  "routes": [{ "src": "/(.*)", "dest": "/index.html" }],
  "headers": [
    {
      "source": "/index.html",
      "headers": [
        { "key": "Cache-Control", "value": "no-cache" },
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" }
      ]
    }
  ]
}
```

---

## Option 3 — AWS S3 + CloudFront

For production deployments requiring maximum control and Indian CDN edge nodes.

### Setup
```bash
# Install AWS CLI
pip install awscli
aws configure  # Enter access key, secret, region: ap-south-1 (Mumbai)

# Create S3 bucket
aws s3 mb s3://orthonow-landing --region ap-south-1

# Enable static website hosting
aws s3 website s3://orthonow-landing \
  --index-document index.html \
  --error-document index.html

# Upload files
aws s3 sync . s3://orthonow-landing \
  --exclude "*.md" \
  --exclude "*.json" \
  --cache-control "no-cache"

# (Or with max-age for versioned assets)
aws s3 cp index.html s3://orthonow-landing/ \
  --cache-control "no-cache, no-store, must-revalidate" \
  --content-type "text/html"
```

### CloudFront Distribution
1. AWS Console → CloudFront → Create Distribution
2. Origin domain: `orthonow-landing.s3-website.ap-south-1.amazonaws.com`
3. Viewer protocol policy: **Redirect HTTP to HTTPS**
4. Compress objects automatically: **Yes**
5. Price class: **Use only North America, Europe, Asia, Middle East, Africa** (includes Mumbai PoP)
6. Alternate domain name: `orthonow.in` (add SSL cert via ACM)

---

## Pre-Deployment Checklist

Before going live, complete these steps:

```
[ ] Replace GTM-XXXXXXX with real GTM Container ID (uncomment GTM snippet in <head>)
[ ] Replace the simulated API call in simulateApiCall() with real fetch() to /api/consultation
[ ] Replace placeholder phone +91 80 4567 8900 with real OrthoNow number
[ ] Replace wa.me/918045678900 with real WhatsApp Business number
[ ] Add real doctor photos — compress to WebP, max 80KB each, add loading="lazy"
[ ] Add real favicon.ico and apple-touch-icon.png
[ ] Update canonical URL from orthonow.in to actual production domain
[ ] Update Schema.org @type data with real clinic addresses
[ ] Set up Google Search Console and verify the domain
[ ] Configure GA4 property and link to GTM container
[ ] Configure Google Ads conversion action using booking_confirmed event
[ ] Test form submission end-to-end in staging before go-live
[ ] Run Lighthouse Mobile audit — confirm 90+ score
[ ] Test on real Android device (Chrome) and iOS device (Safari)
[ ] Check all links — no broken hrefs
[ ] Verify CSP headers don't block GTM or GA4
```

---

## Custom Domain (Netlify example)

```
1. Netlify → Site Settings → Domain Management → Add Custom Domain
2. Enter: orthonow.in
3. Update DNS at your registrar:
   Type  Name    Value
   A     @       75.2.60.5       (Netlify load balancer)
   CNAME www     your-site.netlify.app
4. Wait 10–60 minutes for DNS propagation
5. Netlify auto-provisions Let's Encrypt SSL certificate
```

---

## Backend API Deployment (for form submission)

The landing page form posts to `/api/consultation`. Deploy this separately as a Node.js Lambda function.

```bash
# Install Serverless Framework
npm install -g serverless

# Create Lambda function
serverless create --template aws-nodejs --path orthonow-api
cd orthonow-api

# Install dependencies
npm install node-fetch dotenv

# Configure environment variables in AWS Systems Manager Parameter Store:
# /orthonow/hubspot_api_key
# /orthonow/karix_api_key
# /orthonow/karix_sender_id

# Deploy
serverless deploy --stage production --region ap-south-1
```

The API endpoint URL returned by Serverless replace the `simulateApiCall()` function in `index.html`:

```js
// Replace simulateApiCall with:
const response = await fetch('https://your-api-id.execute-api.ap-south-1.amazonaws.com/production/consultation', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name, phone: phoneHash, city })
});

if (!response.ok) {
  const err = new Error('API error');
  err.status = response.status;
  throw err;
}
```
