# greenthicks

## Deploying Backend To Vercel

### 1. Required Environment Variables (Vercel Project Settings)

Add these in Vercel: Project -> Settings -> Environment Variables.

- `MONGO_URI` (or `MONGODB_URI`)
- `JWT_SECRET` (if your auth controllers require it)
- `FRONTEND_URL`
- `SECOND_FRONTEND_URL` (optional)
- `RAZORPAY_KEY_ID` (optional, needed for payments)
- `RAZORPAY_KEY_SECRET` (optional, needed for payments)
- `EMAIL_USER` (optional, needed for mail)
- `EMAIL_PASS` (optional, needed for mail)
- `WHATSAPP_ACCESS_TOKEN` (optional)
- `TWILIO_ACCOUNT_SID` (optional)
- Any other variables referenced in controllers/services

### 2. Vercel Build/Runtime Config

This repository uses `vercel.json` and deploys `server.js` using `@vercel/node`.

### 3. GitHub Actions Secrets For Auto Deploy

If you use the Vercel workflow, set these GitHub repository secrets:

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

Workflow file: `.github/workflows/vercel-deploy.yml`

### 4. Notes

- Vercel runs on Linux, so import path casing must match file names exactly.
- The API is exported from `server.js` for serverless runtime compatibility.
- Local `node server.js` still works for development.