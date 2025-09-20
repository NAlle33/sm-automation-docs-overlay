# MIGRATE_FROM_V1_TO_STARTER.md

Denna fil guidar en AI‑agent att uppgradera starter‑repot med overlay‑förbättringar.

## 1) Förutsättningar
- Repo klonat och körbart lokalt.
- Env‑nycklar satta enligt `docs/SETUP_ENV.md` i startern + `ENV_KEYS_v2.md` (overlay).

## 2) Uppdatera caption
- Öppna serverrouten (t.ex. `app/api/.../route.ts`).
- Sök efter funktionen som skapar caption (stub).
- Ersätt med LLM‑varianten i `PATCH_GUIDE.md` → block “LLM‑caption”.

## 3) Inför Zod‑validering
- Importera `zod` i samma route‑fil.
- Lägg in schemat från `PATCH_GUIDE.md` → block “Zod‑schema”.
- Hantera 400‑svar med `error.format()`.

## 4) Lägg fallback‑sökning
- Öppna util/verktygsfilen som gör nyhetssökning (t.ex. i `lib/`).
- Inkludera `findLatestArticle()` från patch‑guiden.
- Sätt primär = existerande verktyg, fallback = `COMPOSIO_SEARCH_*`.
- Normalisera fälten till `{ title, url, source, published }`.

## 5) ENV‑styrning för bild
- I modulen som skapar **4 bilder**, läs `REPLICATE_OWNER` och `REPLICATE_MODEL` från ENV; ange defaultar i koden.

## 6) Logging
- Lägg in Pino logger i route + utils.
- Logga start/stop + tidsstämplar och ev. `toolSlug` per steg.
- Maskera tokenvärden.

## 7) Tests
- Skapa unit‑tester för validering (schema pass/fail).
- Mocka Composio (returnera deterministiska svar).
- E2E med Playwright enligt overlay‑checklistan.

