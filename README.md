# Netlify Domain Manager

Painel interno para adicionar vários domínios ou subdomínios como aliases de um mesmo site base da Netlify, com fila simples, histórico, logs, validação e verificação de DNS.

## O que o projeto entrega

- Frontend em React + TailwindCSS.
- Backend em Node.js + Express.
- Banco SQLite local.
- Login simples com email e senha.
- Token da Netlify salvo apenas no backend, criptografado com `APP_SECRET`.
- Chamadas para a API da Netlify sempre feitas pelo backend.
- Upload de pasta ou ZIP do site base com `index.html` e deploy por ZIP na Netlify.
- Geração em massa de sites novos na Netlify usando a mesma pasta base, com subdomínios aleatórios `.netlify.app`.
- Importação em massa por textarea ou CSV.
- Bloqueio de duplicidade.
- Fila com concorrência configurável.
- Retentativas automáticas para rate limit e falhas temporárias.
- Logs de sucesso, erro e eventos operacionais.

## Referências da Netlify usadas

A API oficial permite atualizar um site com `PATCH /api/v1/sites/{site_id}` e campos como `custom_domain` e `domain_aliases`. Para subdomínios que exigem verificação, a Netlify documenta o uso opcional de `txt_record_value`.

Na prática, este projeto preserva os aliases atuais do site, adiciona o novo domínio em `domain_aliases` e envia a lista atualizada para a Netlify.

## Como rodar localmente

1. Instale as dependências:

```bash
npm install
npm run install:all
```

2. Crie o arquivo de ambiente do backend:

```bash
cp backend/.env.example backend/.env
```

3. Edite `backend/.env`:

```env
PORT=4000
FRONTEND_ORIGIN=http://localhost:5173
DATABASE_PATH=./data/app.db
SESSION_SECRET=troque-este-segredo
APP_SECRET=troque-este-segredo-com-32-caracteres-ou-mais
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=uma-senha-forte
QUEUE_CONCURRENCY=1
NETLIFY_RETRY_ATTEMPTS=3
NETLIFY_RETRY_BASE_MS=1500
NETLIFY_SITE_GENERATION_DELAY_MS=3000
NETLIFY_SITE_GENERATION_RETRY_ATTEMPTS=4
```

4. Rode backend e frontend:

```bash
npm run dev
```

5. Acesse:

```text
http://localhost:5173
```

## Deploy online

Veja [ONLINE_DEPLOYMENT.md](./ONLINE_DEPLOYMENT.md) para publicar na Vercel.

O usuário inicial é criado automaticamente na primeira execução usando `ADMIN_EMAIL` e `ADMIN_PASSWORD`.

## Configuração no painel

Na tela **Configurações**, preencha:

- Token da API da Netlify.
- Site base, que pode ser o `site_id` ou o domínio `meusite.netlify.app`.
- Nome para criar site base, caso você ainda não tenha um site criado na Netlify.
- Subdomínio `.netlify.app` esperado no DNS, por exemplo `meusite.netlify.app`.
- Valor TXT opcional para `netlify-challenge`, quando a Netlify exigir verificação de subdomínio.

Use **Testar API** antes de enviar domínios em massa.

## Publicar o site base por pasta

Na tela **Configurações**, use preferencialmente **Caminho local da pasta do site**. O backend lê a pasta inteira diretamente do computador onde o painel está rodando, incluindo CSS, JS, imagens e subpastas.

Se precisar de alternativas:

- Compacte a pasta em `.zip` e use **Anexar ZIP**.
- Use **Anexar index.html** apenas para páginas que sejam um HTML único.

A pasta ou o ZIP precisa conter um `index.html`.

O backend recebe os arquivos, cria um ZIP em memória e publica na Netlify:

- Se `Site base` estiver preenchido, o deploy atualiza esse site.
- Se `Site base` estiver vazio, o backend cria um novo site usando `Nome para criar site base` e depois faz o deploy.

Depois do deploy, o painel salva o `site_id` retornado pela Netlify para os próximos domínios.

## Gerar vários sites com domínios aleatórios da Netlify

Se você não precisa configurar domínios próprios e aceita os subdomínios aleatórios criados pela Netlify:

1. Configure o token da Netlify.
2. Preencha **Caminho local da pasta do site**.
3. Informe **Quantidade de sites**, por exemplo `10`.
4. Opcionalmente, preencha **Nome base dos domínios Netlify**, por exemplo `cliqueaquieacesse1`.
5. Clique em **Gerar sites**.

O sistema cria sites novos na Netlify, um por vez, faz o deploy da mesma pasta em cada um e salva o histórico em **Sites gerados**. A Netlify escolhe os domínios `.netlify.app` automaticamente.

Se você preencher um nome base como `cliqueaquieacesse1`, a aplicação gera nomes numerados:

```text
cliqueaquieacesse1.netlify.app
cliqueaquieacesse2.netlify.app
cliqueaquieacesse3.netlify.app
```

Se deixar em branco, a Netlify escolhe nomes aleatórios.

Depois da geração, os links aparecem em uma caixa de texto, um por linha, prontos para copiar.

Por segurança, a interface limita a geração a 50 sites por solicitação.

Para reduzir erros de rate limit da Netlify, a geração de sites usa intervalo entre cada site e retentativas automáticas. Ajuste `NETLIFY_SITE_GENERATION_DELAY_MS` se precisar deixar mais lento.

## Status dos domínios

- `pendente`: entrou na fila.
- `adicionado na Netlify`: foi enviado como alias para o site.
- `aguardando DNS`: a Netlify recebeu o domínio, mas o CNAME ainda não aponta para o `.netlify.app` configurado.
- `ativo`: o CNAME já aponta para o subdomínio `.netlify.app`.
- `erro`: a API retornou erro definitivo ou as retentativas acabaram.

## Observação sobre DNS

Para subdomínios, crie um registro `CNAME` apontando para o subdomínio `.netlify.app` do site base. Domínios apex podem exigir `ALIAS`, `ANAME` ou configuração especial do provedor DNS, porque CNAME no apex nem sempre é aceito.

## Estrutura

```text
backend/
  src/
    auth.js
    crypto.js
    db.js
    netlify.js
    queue.js
    server.js
    validators.js
frontend/
  src/
    api.js
    main.jsx
    styles.css
```

## Próximos passos naturais

- Trocar `express-session` em memória por um session store persistente.
- Adicionar papéis de usuário.
- Criar remoção de alias.
- Adicionar integração direta com provedores DNS, se sua operação controlar DNS por API.
