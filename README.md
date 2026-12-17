# Liberia Easy Loans

A starter loan-application intake site with a protected staff dashboard. It is a technical starter, not a licensed lending platform or a credit decision engine.

## Included
- Mobile-friendly public application form for applicants in Liberia
- County, contact, employment, income, requested amount and purpose fields
- Random application reference
- PostgreSQL storage
- Admin login and application review/status workflow
- Password hashing, session cookies, basic rate limiting, security headers and CSRF checks

## Important before real launch
1. Confirm the business is legally authorized to offer the intended lending product in Liberia. Check current requirements with the Central Bank of Liberia and qualified Liberian counsel.
2. Publish clear loan terms: APR/interest, all fees, repayment schedule, late charges, eligibility, complaints process, and privacy notice. Do not advertise an approval or rate that is not actually available.
3. Have a Liberian lawyer review privacy, consumer-credit, record-retention and data-protection obligations.
4. This starter does not collect identity-document images, mobile-money PINs, passwords or SMS OTPs. Do not add those fields.
5. Use a paid/production PostgreSQL database with backups before collecting real customer data. Do not rely on ephemeral local files.
6. Set a unique strong admin password and keep all secrets private. Change the initial requested admin code/identifier; it is not used as authentication.

## Run locally
Requires Node.js 20+ and PostgreSQL.

```bash
npm install
# Create a PostgreSQL database, then set DATABASE_URL.
export DATABASE_URL='postgres://...'
export SESSION_SECRET="$(node -e "console.log(require('crypto').randomBytes(48).toString('hex'))")"
export ADMIN_USERNAME='admin'
export ADMIN_PASSWORD_HASH="$(node make-admin-hash.js 'Use-a-unique-password-of-14-chars-or-more')"
npm start
```
Open http://localhost:10000

## Deploy on Render
1. Create a private GitHub repository and upload these project files.
2. In Render, create a PostgreSQL database. Choose a production-appropriate plan and region; retain the internal connection string.
3. In Render, choose **New → Web Service**, connect your GitHub repository, and set:
   - Runtime: Node
   - Build command: `npm install`
   - Start command: `npm start`
4. Add these environment variables in the Render service:
   - `DATABASE_URL`: Internal Database URL from your Render PostgreSQL instance
   - `SESSION_SECRET`: a long random secret (generate locally; do not reuse the admin password)
   - `ADMIN_USERNAME`: your chosen admin username
   - `ADMIN_PASSWORD_HASH`: output of `node make-admin-hash.js 'your unique strong password'`
5. Deploy. Visit the generated `https://<service-name>.onrender.com` address.
6. Test a sample application and admin review before sharing the site. Delete test data before launch.
7. Keep the repository private. Never put secrets in source code or commit a `.env` file.

Render's free web services can spin down after inactivity. Database pricing, backup and retention vary by plan; check the current Render dashboard/pricing before choosing a plan. For real customer records, choose a database configuration with suitable backups and retention.

## Routes
- `/` public application
- `/admin/login` staff sign-in
- `/admin` protected dashboard
- `/health` health check

## Admin access
The admin dashboard uses `ADMIN_USERNAME` and `ADMIN_PASSWORD_HASH`. The requested code `ADMIN5522` is a project identifier only; it is deliberately not a URL password or a substitute for authentication.
