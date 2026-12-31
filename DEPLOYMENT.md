# Running ApptSmart behind a reverse proxy

Use Docker Compose v2. The production layout uses the external network app_network, an existing SQL Server named my-database, a .NET 10 backend listening on 8080 and a Node 24 Next.js frontend listening on 3000. Only the edge proxy should publish a port.

1. Put MSSQL_SA_PASSWORD, JWT_SECRET and SEED_USER_PASSWORD in a private .env beside docker-compose.yml. Use unique random secrets. Use a long JWT signing key, for example 48 random bytes encoded as hex. Match the SQL login on the server. Do not put secrets in NEXT_PUBLIC variables.
2. Run `docker compose config -q` and `docker compose build --pull`. The build excludes local .env files. The public /app1 prefix is set at build time. Change the frontend Dockerfile, next.config.mjs, Compose settings and upstream route together if moving the app.
3. For empty demo databases only run `docker compose run --rm -T -e INITIALIZE_DEMO_DB=yes ApptSmart-Backend`. The two EF contexts use EnsureCreated for a fresh schema. This does not migrate existing databases. The deployed names are AptSmart and AptSmartAuth with one p after A. Inspect existing database names before upgrading another installation.
4. Run `docker compose up -d --no-build`. Confirm the proxy forwards /app1/ to ApptSmart-Frontend on port 3000 and preserves the path. Check /app1/ and /app1/api/backend/company/apptsmart/exists/ through HTTPS.
5. Inspect `docker compose ps` and `docker compose logs --tail 80 ApptSmart-Backend` locally if a request fails. Confirm the SQL login and JWT settings without printing the environment. Restart after SQL becomes ready if seeding failed.

For dependency work use Node 24, npm ci and npm audit in apptsmart-frontend. Check the PostCSS and minimatch overrides before removing them. Run dotnet build and dotnet list package --vulnerable --include-transitive in ApptSmartBackend. Rebuild images after changing the lockfile or .NET packages. Keep SQL credentials and demo seed accounts separate from real user data.

## GitHub Actions

Only main pushes or manual main dispatch deploy. Set SSH_HOST, SSH_USER and SSH_PRIVATE_KEY as repository secrets. Store the verified public Ed25519 host key (type and base64 fields only) as SSH_HOST_ED25519. Update the pin and SSH_HOST after migrating providers. Confirm the deploy login can run ~/portfolio/scripts/update-apptsmart.sh and that the server tracks main. Never use an unverified key scan in CI.
