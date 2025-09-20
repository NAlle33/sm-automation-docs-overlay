# DATA_CONTRACTS_v2.md

```ts
export interface Article {
  title: string;
  url: string;
  source: string;
  published?: string;
}

export interface PostVariant {
  id: string;
  prompt: string;
  imageUrl: string;
  seed?: number;
}

export interface ComposeResponse {
  caption: string;
  article?: Article | null;
  variants: PostVariant[]; // 4
}

export interface EditRequest {
  selectedImageUrl: string;
  editInstruction: string;
}

export interface PublishRequest {
  imageUrl: string;
  caption: string;
}
```
