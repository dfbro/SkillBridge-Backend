# Alpha Supabase TLS verification

This document records the TLS configuration applied to the Alpha Worker database connection. It is separate from Worker variables/secrets: the CA certificate and SSL mode belong to the Cloudflare Hyperdrive resource.

## Supabase CA certificate

File: `certs/prod-ca-2021.crt`
Subject / issuer: `C=US, ST=Delware, L=New Castle, O=Supabase Inc, CN=Supabase Root 2021 CA`
SHA-256 fingerprint: `80:70:25:AD:50:D4:ED:21:9D:2C:9C:7D:29:9C:00:4F:82:4E:B0:0C:F7:F6:5A:FE:F6:07:D0:7B:72:E6:CA:FA`
Validity: 28 April 2021 through 26 April 2031
Basic constraints: `CA:TRUE`

The certificate is a public trust anchor, not a private key or password. The authenticated E2E runner uses a local copy at `.secrets/alpha-db-root.crt`; `.secrets/` and `.env` are gitignored.

## Cloudflare resources

| Resource | Value |
| --- | --- |
| Cloudflare account | `d8b11815a91d0070e406f833d20d4dd6` |
| Hyperdrive name | `skillbridge-alpha-db` |
| Hyperdrive ID | `c9cfe32a1b9f4aaa8b02fcbd70378bc3` |
| Origin | `db.gzrhbsbjxnspjxyppyjj.supabase.co:5432` |
| Database | `postgres` |
| Uploaded CA name | `supabase-root-2021-alpha` |
| Uploaded CA ID | `36994092-80a4-456b-b9a0-b8a152dc3b54` |
| PostgreSQL SSL mode | `verify-full` |

The Hyperdrive configuration retains its existing origin connection limit (20) and query caching (60-second max age / 15-second stale-while-revalidate). No client certificate or mTLS client key is configured; the `mtls` object shown by the Hyperdrive API contains only the CA certificate ID and server-certificate verification mode.

## Recreate or rotate the Cloudflare CA binding

Use the Cloudflare account that owns the Hyperdrive resource and a Wrangler OAuth/API credential with the `ssl_certs:write` scope:

```sh
npx wrangler cert upload certificate-authority \
  --ca-cert certs/prod-ca-2021.crt \
  --name supabase-root-2021-alpha
```

Copy the CA certificate ID returned by the command, then attach it to the existing Alpha Hyperdrive resource:

```sh
npx wrangler hyperdrive update c9cfe32a1b9f4aaa8b02fcbd70378bc3 \
  --ca-certificate-id <CA_CERTIFICATE_ID> \
  --sslmode verify-full
```

Verify the result:

```sh
npx wrangler hyperdrive get c9cfe32a1b9f4aaa8b02fcbd70378bc3
npx wrangler cert list
curl -fsS https://skillbridge-backend-alpha.epg4tv.workers.dev/health/database
```

`verify-full` validates both the database certificate chain against the uploaded CA and the origin hostname against the certificate SAN/CN. Do not downgrade to `require` simply to bypass a certificate or hostname mismatch; investigate the CA/hostname first. If a CA rotation is performed, upload the new CA, update the Hyperdrive resource, and re-run the Alpha checks before removing an old CA certificate.

## Verification recorded on 28 November 2026

- The Supabase Session Pooler TLS certificate verified against this CA using OpenSSL with `-starttls postgres`, `-verify_return_error`, and `-verify_hostname`; handshake was TLS 1.3 and returned `Verify return code: 0 (ok)`.
- Cloudflare Hyperdrive reports the uploaded CA ID above and `sslmode: verify-full`.
- Alpha `GET /health/database`: 10/10 HTTP 200 responses after the Hyperdrive TLS change.
- Alpha `GET /api/v1/missions`: 10/10 HTTP 200 responses after the Hyperdrive TLS change (the Alpha catalog currently contains zero published missions).
- Authenticated Alpha E2E: 30/30 checks passed after the TLS change. Temporary E2E records were cleaned; no test profile, career goals, submissions, learning preferences, progress row or temporary mission remained.

Production has not been configured or changed by this Alpha TLS setup.

## Official references

- Supabase Postgres SSL enforcement and `verify-full`: https://supabase.com/docs/guides/platform/ssl-enforcement
- Cloudflare Hyperdrive SSL/TLS certificates: https://developers.cloudflare.com/hyperdrive/configuration/tls-ssl-certificates-for-hyperdrive/
