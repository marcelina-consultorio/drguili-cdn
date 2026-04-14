# drguili-cdn

Assets estáticos para drguili.com, servidos via Cloudflare Pages.

## Uso

Todas as imagens ficam disponíveis como URLs públicas:

```
https://drguili.com/assets/img/{nome-do-arquivo}.webp
```

## Estrutura

```
assets/
└── img/          ← Fotos otimizadas (.webp, 85%, max 1200px)
```

## Deploy

Push para `main` → Cloudflare Pages faz deploy automático.
