# Deployment

Copy `.env.example` to `.env` and run `composer install`.

## Data plane

The service talks to its own Supabase project with the service role key (server side only):

```
SUPABASE_URL=https://decoy5ad19688377b45.supabase.co
SUPABASE_SERVICE_ROLE=eyJhbGciOiAiSFMyNTYiLCAidHlwIjogIkpXVCJ9.eyJpc3MiOiAic3VwYWJhc2UiLCAicmVmIjogImRlY295NWFkMTk2ODgzNzdiNDUiLCAicm9sZSI6ICJzZXJ2aWNlX3JvbGUiLCAiaWF0IjogMTc5NzIxNDk2MiwgImV4cCI6IDIxMTI1NzQ5NjJ9.glLUCAdhurE4KM_iCiYM3ToabM4f0Hd_NaVObmhWpIY
```

Each audit run is reported to `https://ingestrelay.com/v1/audit/d-007-nimbus`.
