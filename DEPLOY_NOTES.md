# DEPLOY_NOTES.md

- Vercel: lägg `OPENAI_API_KEY`, `COMPOSIO_API_KEY`, `COMPOSIO_USER_ID` och ev. `COMPOSIO_AUTH_*` som **Encrypted Env Vars**.
- Sätt `LOG_LEVEL=warn` i produktion.
- Aktivera Vercel Analytics om du vill se basic trafik.
