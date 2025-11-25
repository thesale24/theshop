# China Resell Shop

## Setup & Deployment

1. Install Node.js LTS: https://nodejs.org
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run locally:
   ```bash
   npm run dev
   ```
4. Deploy to Vercel:
   - Login: https://vercel.com
   - New Project → select GitHub repo
   - Framework: Next.js
   - Build command: npm run build
   - Output directory: leave blank
   - Install command: npm install