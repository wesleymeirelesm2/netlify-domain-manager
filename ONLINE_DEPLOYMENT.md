# Deploy online na Vercel

Esta versão já inclui uma configuração inicial para Vercel.

## Como publicar

1. Envie este projeto para um repositório GitHub.
2. Na Vercel, importe o repositório.
3. Configure as variáveis de ambiente:

```env
NODE_ENV=production
VERCEL=1
SESSION_SECRET=troque-por-um-segredo-forte
APP_SECRET=troque-por-um-segredo-com-32-caracteres-ou-mais
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=0000
NETLIFY_SITE_GENERATION_DELAY_MS=3000
NETLIFY_SITE_GENERATION_RETRY_ATTEMPTS=4
```

4. Deploy.

## Fluxo online

No modo online, não use caminho local `C:\...`, porque a Vercel não consegue ler arquivos do seu computador.

Use:

- **Anexar ZIP** para enviar a pasta compactada do site.
- **Gerar sites** para criar os sites na Netlify.

## Observação importante sobre persistência

Esta configuração roda na Vercel como serverless function. O SQLite usa `/tmp`, que pode ser limpo pela plataforma. Para operação permanente com histórico confiável, o próximo passo é trocar SQLite por Postgres.

Funciona para uso online e testes, mas para produção com histórico durável recomendo adicionar Postgres.
