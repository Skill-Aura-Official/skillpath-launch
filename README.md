<picture><source media="(max-width: 680px)" srcset="assets/guide-mobile.svg"><img src="assets/guide.svg" alt="Skillpath Launch · HIRING PROTOTYPE. React   /   Vite   /   Supabase" width="100%"></picture>

**Skillpath Launch** is a hiring prototype with separate candidate and recruiter experiences. Try the same vacancy from both sides.

[Two perspectives](#two-perspectives) · [Run the prototype](#run-the-prototype) · [Verify the build](#verify-the-build)

## Two perspectives

| Candidate | Recruiter |
| --- | --- |
| Explore sample roles and internships | Explore the job posting form |
| View company details and a profile | Review role-specific dashboard views |

The [job service](src/services/realTimeJobApi.ts) returns sample listings. The [career assistant](src/components/AIAssistant.tsx) uses local keyword responses and a simulated delay. Both are prototype experiences.

## Run the prototype

Use npm with Node.js compatible with Vite 5. Work from the repository root and use a development Supabase project.

1. Install with `npm ci`.
2. Supply `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` locally. Never include a service-role key. Changing `VITE_API_URL` alone leaves the sample job provider in place.
3. Review [database migrations](supabase/migrations) in filename order before applying them to a dedicated development project. Confirm signup settings, redirects and row permissions.
4. Start with `npm run dev -- --host 127.0.0.1`. Check the printed address. Port 8080 is the default.

## Verify the build

```sh
npm run build
npm run lint
npx tsc -p tsconfig.app.json --noEmit
```

Use `npm run preview -- --host 127.0.0.1` to inspect the result. If initialization fails, check the Supabase settings before retrying.

Based on a Lovable starter, with existing contributor and dependency credits preserved. No new license is granted here.

<details><summary>Earlier checks · 7 November 2026</summary>

Clean installation (lifecycle scripts disabled) and build passed on Node 24.3.0. The source repair now passes lint with zero errors and 12 existing warnings, plus `npx tsc -p tsconfig.app.json --noEmit`. Profile consumers use the role already fetched from `user_roles`; generated profile types, explicit icon/prop types and unknown-error narrowing replace unchecked types. Live cloud workflows remain unverified.

</details>
