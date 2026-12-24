# Progress

## 2026-12-23 — npm audit fix --force cleanup

- Outcome: `npm audit fix --force` bumped electron 26→45, electron-builder 24→26, vitest/@vitest/* 3→5, jsdom 26→29, puppeteer-core 21→26, prisma 6→8. Kept everything except prisma; prisma CLI pinned back to `^6` to match `@prisma/client` 6.19.3.
- Root cause: Prisma 8 removed `prisma generate` (and `prisma/build/index.js` export), breaking `scripts/prepare-db.js` / prebuild.
- Changed files: `package.json`, `package-lock.json` (npm also added an `allowScripts` block).
- Verification: vitest 57 passed / 1 skipped (on vitest 5). Prebuild failed on prisma 8 before pin. After pin: `npm run dev` confirmed working by Rob; full `npm run build` not re-run.
- Follow-up: `allowScripts` lists `electron@26.6.10` — stale vs installed 45.8.2; update on next install if electron postinstall gets blocked. 13 audit vulns remain (8 moderate, 5 high).
