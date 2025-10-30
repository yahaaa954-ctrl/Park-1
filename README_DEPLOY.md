Park - Ready for Vercel
=======================

What I changed
--------------
- Removed deprecated 'crypto' npm package if present.
- Updated 'supertest' to '^7.1.3' in devDependencies.
- Ensured package.json scripts: dev, build, start, test.
- Added 'engines.node' >=18 suggestion.
- Added .env.example with required environment variables.
- Added vercel.json with build env placeholders.

Next steps to run locally
-------------------------
1. Install dependencies:
   npm install

2. Create .env.local using .env.example values and set your MongoDB URI and secrets.

3. Run dev:
   npm run dev
   Open http://localhost:3000

Deploying to Vercel
-------------------
1. Push this repo to GitHub.
2. On Vercel, import the GitHub repo.
3. Add the environment variables in Vercel dashboard (Settings -> Environment Variables).
   Use the actual secret values (do NOT commit .env.local).
4. Deploy. Vercel will run 'npm install' and 'npm run build'.

Notes
-----
- I did not run 'npm install' in this environment. After pulling the repo locally, run npm install.
- If you used 'crypto' APIs in code, ensure imports use the built-in Node 'crypto' (import crypto from 'crypto').

