# MASTER_PLAN_v2.md — Overlay för `social-automation-starter`

**Syfte:** Uppdatera/komplettera dokumentationen du fick tidigare så att den *matchar och bygger vidare på* det publika starter‑repot: `NAlle33/social-automation-starter`.

> **Varför en overlay?** Startern innehåller redan bra struktur (`app/`, `docs/`, `lib/`) och en förenklad MVP‑pipeline. Den här overlayn behåller det som redan fungerar i startern, och lägger till våra förbättringar: LLM‑caption, validering, fallback‑sökning, logging, testning och deploy.

---

## FAS 0 — Koppla mot starter‑repot
- Klona repot.
- Läs `docs/SETUP_ENV.md` och fyll i nycklar.
- Kör `pnpm dev` och verifiera grundflödet (chat → artikel → caption‑stub → **4 bilder** → redigering → export/publicering).

**Deliverable:** Skärmdump av UI samt en JSON‑logg från första lyckade körningen.

## FAS 1 — Miljö & säkerhet (overlay)
- Lägg till `.env.local` enligt `ENV_KEYS_v2.md` (overlay‑mapp).
- Aktivera *rate‑limit* på API‑routen och maskning av känsliga loggar.
- Säkerställ att inga hemligheter läcker till klienten.

**Deliverable:** `SECURITY_CHECKLIST.md` bockad + testad lokalt.

## FAS 2 — Caption via LLM
- Ersätt caption‑stuben med OpenAI‑generering enligt `PROMPTS_v2.md`.
- Stöd för “nyhet hittad” vs. “ingen nyhet” (olika prompt‑brancher).

**Deliverable:** Mät 3 exempelämnen och spara captionen i `examples/captions.jsonl`.

## FAS 3 — Validering och API‑kontrakt
- Lägg till Zod‑validering för request‑body i serverrouten.
- Standardisera svar (typer enligt `DATA_CONTRACTS_v2.md`).

**Deliverable:** Postman‑samling + grönhet i unit‑tester för schema.

## FAS 4 — Fallback‑sökning
- Om primärt nyhetsverktyg returnerar 0 träffar → använd `COMPOSIO_SEARCH_*` (DuckDuckGo/Exa) eller annan sekundär källa.
- Normalisera svar till gemensam artikel‑modell.

**Deliverable:** E2E‑test där primärt verktyg medvetet “misslyckas”.

## FAS 5 — Bildmodell & parametrar
- Gör modell/params styrbara via ENV (även seeds för **4 varianter**).
- Dokumentera presets (fotorealistiskt/illustration).

**Deliverable:** `docs/IMAGE_PRESETS.md` + skärmdumpar.

## FAS 6 — Logging & observability
- Pino‑logging (server), tidsmätning per steg.
- (Valfritt) Sentry eller annan APM i Next.js server.

**Deliverable:** Loggutdrag + dashboard‑skärmdump.

## FAS 7 — Testning
- Unit: utils/validering.
- Integration: mocka Composio‑anrop.
- E2E: Playwright — compose → välj → edit → export.

**Deliverable:** `pnpm test` grönt + Playwright‑rapport.

## FAS 8 — Deploy
- Vercel deploy + env.
- Minimal driftguide i `DEPLOY_NOTES.md`.

**Deliverable:** Publik demo‑URL.

---

## Dokument i denna overlay
- `MIGRATE_FROM_V1_TO_STARTER.md` — steg‑för‑steg vad som ersätts/läggs till.
- `PATCH_GUIDE.md` — färdiga kodpatchar (LLM‑caption, Zod, fallback‑sök, ENV‑styrning, logging).
- `PROMPTS_v2.md` — förbättrade svenska prompts för caption & edit.
- `DATA_CONTRACTS_v2.md` — exakta typer för request/response.
- `ENV_KEYS_v2.md` — nycklar, mapping och exempel.
- `CHECKLISTS_v2.md` — acceptance per fas.
- `IMAGE_PRESETS.md` — rekommenderade Replicate‑modeller och parametrar.
- `DEPLOY_NOTES.md` — kort guide för Vercel.

