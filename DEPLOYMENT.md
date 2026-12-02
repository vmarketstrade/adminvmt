# Admin deployment and provisioning

This application is deployed independently from the client CRM. Point only `admin.vmarketstrade.com` at this application. Do not change the client site's DNS, `SITE_URL`, payment callbacks, webhook URLs, or client auth cookie settings to deploy this panel.

## Required production environment variable names

Set these in the admin host's secret/environment settings. Secret values are intentionally not included in this repository.

- `DATABASE_URL` — server-side pooled Postgres URL for normal app queries.
- `DIRECT_URL` — direct Postgres URL used by Prisma migrations.
- `NEXT_PUBLIC_SUPABASE_URL` — existing Supabase project URL.
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — existing Supabase publishable/anon key; safe for browser use.
- `SUPABASE_SERVICE_ROLE_KEY` — server-only Supabase service-role key, required to verify staff identities and create private document links.
- `ADMIN_APP_URL` — canonical origin, `https://admin.vmarketstrade.com`.
- `KYC_PRIVATE_BUCKET` — name of a **private** Supabase Storage bucket containing KYC objects; the reference CRM uses `kyc-documents`.
- `NODE_ENV` — set to `production` by the deployment platform.

Never set the service-role key, database URLs, or broker/payment credentials as `NEXT_PUBLIC_*`. Do not reuse credentials that were pasted into the task conversation; rotate any production credentials exposed there before deployment.

## Local development

Copy `.env.example` to `.env.local`, fill in the required admin settings locally, and set `ADMIN_APP_URL` to `http://127.0.0.1:3000`. Never commit `.env.local`. The login form stays disabled with a setup message until the database URL and Supabase URL/key are present; restart the dev server after changing environment values.

## Hostname and callbacks

1. Create a separate deployment for this `admin-panel` directory on a Node.js 22+ host compatible with Next.js 15.
2. Add `admin.vmarketstrade.com` as a custom domain in that deployment provider and apply the provider's DNS record (usually a CNAME). Complete its TLS/HTTPS verification.
3. Keep the existing client hostname and its deployment unchanged. This app's session cookie is HTTP-only, secure in production, same-site, and host-only; it does not share or overwrite the client portal's cookies.
4. Keep Supabase's existing client `SITE_URL` and client callback settings intact. Add the admin origin to the Supabase project's allowed redirect/origin list only if your Auth configuration requires it; do not replace the client URL with the admin URL.
5. Set `ADMIN_APP_URL` to the canonical admin origin. API mutations reject requests from other origins.
6. Require multi-factor authentication for staff identities in the Supabase Auth configuration and set an appropriate staff session/refresh-token policy. The admin app cookies are HTTP-only and expire after eight hours.

## Database migration and first Super Admin

The additive `admin_access_audit` migration has been applied to the configured Supabase project through Supabase MCP. It created only `AdminStaff`, `AdminAuditLog`, and `AdminRateLimit`; it did not alter or delete CRM rows. The migration is recorded in Supabase migration history. The local Prisma migration remains idempotent so `npx prisma migrate deploy` can record it in `_prisma_migrations` after the app's database URLs are configured.

Before deploying the app:

1. Take and verify a restorable Postgres backup/snapshot.
2. Review the additive SQL in `prisma/migrations/20261202000000_admin_access_audit/migration.sql`.
3. Configure `DATABASE_URL` and `DIRECT_URL`, then run `npx prisma migrate deploy` from this directory. It will safely no-op the already-created tables and record the migration in Prisma history. Do **not** use `prisma migrate reset`, `db push`, or `migrate dev` against production.
4. Verify the migration is recorded in `_prisma_migrations` and the three tables exist.
5. Create a confirmed Supabase Auth user through the organization's existing secure identity-provisioning workflow. Do not create a default password.
6. Using a trusted database administrator connection, provision exactly that identity as the first Super Admin. Replace all placeholders and verify that one row was inserted:

```sql
INSERT INTO "AdminStaff" ("id", "userId", "email", "role", "active")
SELECT '<unique-row-id>', id, lower(email), 'SUPER_ADMIN', TRUE
FROM auth.users
WHERE id = '<confirmed-supabase-user-uuid>'
  AND lower(email) = lower('<confirmed-staff-email>')
  AND email_confirmed_at IS NOT NULL;
```

The app intentionally has no bootstrap endpoint or default credentials. Once provisioned, Super Admins can add already-confirmed Supabase users by their Supabase user UUID and assign least-privilege roles. Self-role changes and self-deactivation are prohibited, and the final active Super Admin cannot be removed. Use a least-privilege runtime Postgres role for `DATABASE_URL`; keep migration privileges limited to the deployment/migration operator behind `DIRECT_URL`.

## KYC document privacy

Configure `KYC_PRIVATE_BUCKET` as `kyc-documents`. The reference CRM's `supabase/setup-kyc-storage.sql` marks this bucket private and stores user-scoped object paths. The admin document endpoint checks the bucket's privacy at request time, requires KYC read permission, and issues a signed URL valid for 60 seconds. It never includes raw document paths in list/detail payloads. Verify that the reference CRM's KYC storage setup migration was applied to the production Supabase project.

Before enabling document review, verify that existing KYC objects are actually private and that stored CRM document values resolve to object paths in this bucket. If the existing CRM stores files in a public bucket or external URL, this standalone panel cannot make those existing objects private without a separate storage migration and corresponding CRM upload changes. Keep review disabled until that is addressed.

## Role capabilities

- **Super Admin:** staff management, audit history, and all admin functions.
- **Operations:** user profile contact updates, support status, linked MT5 visibility, transaction monitoring.
- **Finance:** transaction monitoring, audited wallet adjustments, withdrawal/transfer status, bank-account review.
- **KYC Reviewer:** KYC review and bank-account review.
- **Support:** user lookup and support status updates.

Internal support notes/assignment and broker-manager mutations are not implemented because the referenced CRM schema does not support them through safe records in this separate app. MT5 credentials and manager-wide client data are never queried or exposed.

## Production verification

1. Confirm the admin app reports a successful health/build, then verify HTTPS and response security headers on `admin.vmarketstrade.com`.
2. Sign in with an authorized staff identity; verify a non-staff Supabase identity is denied and the client portal still signs in at its existing URL.
3. Check every role against its permitted navigation and direct API calls; unauthorized direct requests must return 401/403.
4. Verify search, filters, pagination, empty/error states, and no-cache behavior on user, KYC, ledger, bank, support, MT5, staff, and audit views.
5. Verify KYC documents are only served from the private bucket and links expire; inspect browser/network output for absence of database/service-role credentials and full bank account numbers.
6. Test a balance adjustment with a low-value test account: confirm the balance, append-only transaction row, and audit entry are atomic. Test withdrawal review with a test transaction and require an external settlement reference before `COMPLETED`.
7. Check the client payment webhook, callback URLs, and portal session independently; this admin deployment does not claim or imply that the domain is deployed until verified by the operator.
