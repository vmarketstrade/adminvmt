# V Markets Trade Admin

Standalone Next.js admin application for `admin.vmarketstrade.com`. The client CRM repository is used only as a read-only schema/API reference; this project does not modify its source or client-domain auth/payment configuration.

## Local development

1. Copy `.env.example` to `.env.local` and fill values in your own secure environment.
2. Install dependencies with `npm ci`.
3. Generate the Prisma client with `npx prisma generate`.
4. Run `npm run dev`.

The app uses verified Supabase Auth identities and the shared CRM Postgres database. Admin role membership is stored separately from CRM customer profiles. There is no demo login, default password, or runtime self-provisioning.

See [DEPLOYMENT.md](./DEPLOYMENT.md) for provisioning, migrations, hostname, private KYC storage, and production verification.

## Validation

```text
npm test
npm run typecheck
npm run lint
npm run build
```
