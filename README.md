# Wasla (وصلة) — Supabase Database Foundation

This repository contains the database and Supabase setup collected from the two Claude conversations available as of 2026-12-10. It is a database/backend foundation, **not a complete runnable application**. No frontend or application API code was present in the supplied conversations.

## Repository structure

```text
wasla-github-ready/
├── README.md
├── supabase/
│   ├── migrations/
│   │   ├── 01_schema_as_run.sql
│   │   ├── 02_alter_profiles.sql
│   │   └── 03_auth_trigger.sql
│   │   └── 04_storage_buckets_and_policies.sql
│   ├── schema.sql
│   └── reference/account1/
│       ├── storage_policies_executed.sql
│       ├── storage_policies_v1_original.sql
│       └── handle_new_user_INCOMPLETE.sql
├── docs/
│   ├── schema_map_v1.mmd
│   ├── schema_map_v2.mmd
│   ├── wasla_schema_map.pdf
│   └── account1_supabase_summary.pdf
└── tools/
    └── make_schema_pdf.py
```

## SQL execution order

For a **new, empty Supabase project**, the collected execution order documented by the source material is:

1. `supabase/migrations/01_schema_as_run.sql`
2. `supabase/migrations/02_alter_profiles.sql`
3. `supabase/migrations/03_auth_trigger.sql`
4. `supabase/migrations/04_storage_buckets_and_policies.sql`

`supabase/schema.sql` is an alternative consolidated schema for documentation or a new empty database. Do **not** run it after steps 1 and 2, because it creates the same tables and includes the added profile columns already.

Do not run the archived account-1 Storage policy files in addition to migration 04. They define overlapping policies and are kept only to preserve the original material. The archived `handle_new_user_INCOMPLETE.sql` is explicitly incomplete and must not be run; use migration 03 instead.

These files were collected from conversation exports. Before applying them to an existing/production Supabase project, inspect the current database state and back it up. SQL migrations may fail if objects already exist or have been changed.

## What is included

- Five tables: `profiles`, `ecosystem_directory`, `posts`, `conversations`, `messages`.
- Additional profile fields: `governorate`, `city`, `university`, `faculty`, `phone`.
- `handle_new_user()` function and `on_auth_user_created` trigger.
- Three Storage buckets: `avatars`, `post-images`, `portfolio-assets`.
- Four Storage policies for public read and authenticated owner upload/update/delete.
- Schema map source files and generated PDF documentation.

## Known gaps in the collected work

According to the supplied README and SQL files, the following were not present in either conversation export at this stage:

- Frontend application code.
- Application backend/API or Edge Functions.
- Row Level Security enablement and RLS policies for the five public tables.
- Database indexes and additional constraints.
- A written security plan.

The Storage policies do not replace table-level RLS policies. Review and design table RLS before using real user data or deploying the application publicly.

## Supabase Auth configuration notes

The source README records that Google OAuth credentials were configured in the Supabase dashboard and were not included in the conversation. Keep Client Secrets and service-role keys out of Git. Configure provider credentials and redirect URLs through the Supabase dashboard or secure environment configuration.

## Secrets

Never commit `.env`, passwords, Google Client Secrets, Supabase `service_role` keys, or other private credentials. If environment variables are needed later, add a sanitized `.env.example` containing variable names only, with placeholder values.

## Collaboration

Team members can clone this repository and review the SQL/docs. Coordinate migration application so the same migration is not independently re-run against the shared Supabase project. Use branches and pull requests for changes.
