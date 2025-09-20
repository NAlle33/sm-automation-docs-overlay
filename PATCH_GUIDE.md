# PATCH_GUIDE.md

> **Kopiera in dessa block i starter‑repot på angivna ställen.**

## 1) LLM‑caption (ersätt stubben)
```ts
import OpenAI from "openai";
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY! });

async function makeCaptionLLM(article: any, topic: string) {
  const hasNews = !!article?.title;
  const sys = `Du skriver Instagram-bildtexter på svenska. Kort hook (1–2 meningar), max 8 hashtags.
Om nyhet finns: nämn källa i texten (utan länk).`;
  const user = hasNews
    ? `Ämne: ${topic}. Nyhet: ${article.title} via ${article.source}.`
    : `Ämne: ${topic}. Ingen nyhet hittad.`;

  const r = await openai.chat.completions.create({
    model: "gpt-4o",
    messages: [
      { role: "system", content: sys },
      { role: "user", content: user },
    ],
    temperature: 0.7,
  });
  return r.choices[0]?.message?.content?.trim() || `Inlägg om ${topic}.`;
}
```

## 2) Zod‑schema i API‑routen
```ts
import { z } from "zod";

const schema = z.object({
  action: z.enum(["compose","edit","publish"]),
  message: z.string().min(2).optional(),
  selectedImageUrl: z.string().url().optional(),
  editInstruction: z.string().min(2).optional(),
});

// I handlern:
const body = await req.json();
const parsed = schema.safeParse(body);
if (!parsed.success) {
  return NextResponse.json({ error: parsed.error.format() }, { status: 400 });
}
const { action, message, selectedImageUrl, editInstruction } = parsed.data;
```

## 3) Fallback‑sökning (utils)
```ts
export async function findLatestArticle(topic: string) {
  // Primärt verktyg (behåll starterns befintliga anrop här):
  try {
    const res = await composio.tools.execute("PRIMARY_NEWS_TOOL_SLUG", {
      user_id: USER_ID,
      arguments: { q: topic, num: 5 }
    });
    const items = res?.data?.data?.news_results ?? [];
    if (items[0]) return {
      title: items[0].title,
      url: items[0].link,
      source: items[0].source,
      published: items[0].date
    };
  } catch {}

  // Fallback: Composio Search
  try {
    const res = await composio.tools.execute("COMPOSIO_SEARCH_DUCK_DUCK_GO_SEARCH", {
      user_id: USER_ID,
      arguments: { query: topic, max_results: 5 }
    });
    const first = res?.data?.results?.[0];
    if (first) return {
      title: first.title, url: first.url, source: "DuckDuckGo", published: first.published_at || ""
    };
  } catch {}

  return null;
}
```

## 4) ENV‑styrning för Replicate
```ts
const owner = process.env.REPLICATE_OWNER ?? "black-forest-labs";
const name  = process.env.REPLICATE_MODEL ?? "flux-schnell";

// använd i composio.tools.execute(...) som deployment_owner / deployment_name
```

## 5) Grund‑logging (Pino)
```ts
import pino from "pino";
export const log = pino({ level: process.env.LOG_LEVEL ?? "info" });

const t0 = Date.now();
// ... kör steg
log.info({ step: "search", ms: Date.now() - t0 });
```
