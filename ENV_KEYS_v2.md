# ENV_KEYS_v2.md

Lägg till/uppdatera följande i `.env.local`:

```
OPENAI_API_KEY=sk-...
COMPOSIO_API_KEY=...
COMPOSIO_USER_ID=...
# Om startern använder 'connected accounts', behåll befintliga AUTH-config‑ID:n:
COMPOSIO_AUTH_REPLICATE=ac_...
COMPOSIO_AUTH_NEWS=ac_...   # ex. Zenserp/YouSearch/valfri
COMPOSIO_AUTH_INSTAGRAM=ac_...

# Replicate modell
REPLICATE_OWNER=black-forest-labs
REPLICATE_MODEL=flux-schnell

# Logging
LOG_LEVEL=info
```

Använd exakt de env‑namn som starter‑repot refererar till där det redan finns.
