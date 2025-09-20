# CHECKLISTS_v2.md

## Compose (happy path)
- [ ] Skicka prompt i chatten → server svarar med { article?, caption, 4×variants }.
- [ ] Varje variant har unik URL och prompt.
- [ ] UI markerar vald bild.

## Edit
- [ ] Chat‑instruktion “ändra X” → ny bild genereras (i2i).
- [ ] Byter endast det efterfrågade (minimal drift).

## Export/Publish
- [ ] Export (ladda ned bild + kopiera caption) funkar offline.
- [ ] Publish returnerar `ok: true` eller tydligt fel med åtgärdsförslag.

## Robusthet
- [ ] Zod blockerar felaktiga requests.
- [ ] Fallback‑sökning triggas när primär sök saknar träffar.
- [ ] Logger visar varje steg med ms.
