# DIGITAL MARKET PH

A Filipino digital-products marketplace starter built with React, TypeScript, Vite, and Firebase.

## Project separation
This is a separate project. Use a new Firebase project with project ID `digital-market-ph`. Do not reuse GAMEVERSE PH's Firebase project, database, storage bucket, or credentials.

## Local setup
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local` and add the web app configuration from the new Firebase project.
4. Run `npm run dev`.
5. Run `npm run build` to check the production build.

Without Firebase configuration the homepage runs in preview mode. Authentication, checkout, payments, downloads, rewards and seller onboarding are not live yet.

## Included
- Responsive green-and-white marketplace landing page
- English / Filipino toggle
- Product search and category filters
- Product detail modal and sample listings
- Firebase client placeholders
- Firestore and Storage deny-by-default starter rules
- Firebase Hosting configuration

## Before public launch
Implement verified authentication, admin custom claims, seller verification, moderation, private download authorization, payment-provider webhook signature checks, idempotent orders, refunds, settlements, audit logs, App Check, rate limits, backups, and security tests. Obtain adult legal/business oversight and Philippine legal/accounting review before accepting payments or entering contracts.

## Business rules
- Platform commission target: 10% of eligible successful sales, calculated on the trusted backend.
- Resale rights only apply when explicitly granted by the product creator in a valid license.
- Points and referral rewards are promotional and must be based on eligible completed sales, not registration or recruitment.
- Sample products shown in the starter are illustrative only.
