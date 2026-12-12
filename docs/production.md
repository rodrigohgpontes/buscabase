# Produção do Busca Base

Guia genérico para hospedar o Busca Base num servidor Linux próprio. Os exemplos usam `www.example.com`; troque pelo seu domínio.

A produção usa o mesmo [`docker-compose.yml`](../docker-compose.yml) do ambiente local, com o overlay [`docker-compose.prod.yml`](../docker-compose.prod.yml). Toda a IA em consulta sai pela OpenRouter, então o servidor não precisa de GPU.

Guarde fora do Git o que for específico da sua instalação: endereço do servidor, senhas, limites e anotações. A pasta `deploy.local/` já está no `.gitignore` para isso.

---

## Topologia

```
Internet
  └─ proxy reverso do servidor (80/443, TLS)
       ├─ /api*  → 127.0.0.1:API_PORT → api:8000
       └─ resto  → 127.0.0.1:WEB_PORT → web:3000
                                         │
                                         ├─ web ──API_INTERNAL_URL──► api:8000
                                         └─ api ──► postgres (pgvector) e redis
```

Postgres e Redis não têm porta no servidor. API e site escutam só em `127.0.0.1`.

## Requisitos

- Docker com Compose v2.
- Um proxy reverso com TLS (Caddy, Nginx ou Traefik).
- Um domínio apontado para o servidor.
- Uma chave da [OpenRouter](https://openrouter.ai/keys).
- Cerca de 1 GB de RAM livre para tráfego baixo. Gere as imagens em outra máquina se o servidor for pequeno.

O Postgres precisa da extensão pgvector. A imagem `pgvector/pgvector:pg16` já a traz; um Postgres comum não serve.

---

## Ambiente

Copie `.env.example` para `.env` no servidor, com permissão `0600`. Os nomes são os mesmos do ambiente local.

| Variável | Papel |
|---|---|
| `ORIGIN`, `PUBLIC_ORIGIN` | `https://www.example.com` |
| `API_INTERNAL_URL` | `http://api:8000` (SSR) |
| `IMAGE_TAG` | versão das imagens `buscabase-api` e `buscabase-web` |
| `API_PORT`, `WEB_PORT` | portas em `127.0.0.1` (omissão: 8000 e 3000) |
| `POSTGRES_PASSWORD` | senha longa; só vale na primeira criação do volume. Depois, mude com `ALTER USER` |
| `CACHE_HMAC_SECRET` | 32 caracteres ou mais, por exemplo `openssl rand -hex 32` |
| `USO_USER`, `USO_PASSWORD` | acesso a `/uso`; com a senha vazia, a rota responde 404 |
| `OPENROUTER_API_KEY` | embeddings da consulta, rerank e geração |
| `EMBEDDING_API_KEY`, `RERANK_API_KEY`, `GENERATION_API_KEY` | vazias: usam a chave da OpenRouter |
| `PERGUNTAR_ENABLED` | `false` desliga só a conversa |
| `BNCC_DADOS_TAG` | recorte publicado |

Use letras e números nas senhas: `POSTGRES_PASSWORD` entra numa URL de conexão.

| Uso | Modelo inicial |
|---|---|
| Embeddings | `google/gemini-embedding-001` (3072d) |
| Rerank | `jina/jina-reranker-v3.5` |
| Geração | `deepseek/deepseek-v4-flash`, thinking desligado |

Sem a OpenRouter, a pesquisa por código e a busca lexical continuam. Sem Postgres, o site para.

---

## Imagens

`PUBLIC_ORIGIN` entra no build do site, então gere a imagem com o domínio final:

```bash
export IMAGE_TAG=$(git rev-parse --short HEAD)
export PUBLIC_ORIGIN=https://www.example.com
docker compose -f docker-compose.yml -f docker-compose.prod.yml build api web
docker save buscabase-api:$IMAGE_TAG buscabase-web:$IMAGE_TAG | gzip | ssh SERVIDOR 'gunzip | docker load'
```

No servidor ficam os dois ficheiros Compose, o `.env`, `infra/postgres/init.sql` e `scripts/backup.sh`, nos mesmos caminhos relativos.

## Dados

Faça a ingestão fora do servidor, com `make ingest` e `make extract-prose`. Depois gere um dump com `make backup` e restaure-o num banco vazio:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d postgres redis
gunzip -c buscabase.sql.gz | docker compose -f docker-compose.yml -f docker-compose.prod.yml \
  exec -T postgres psql -v ON_ERROR_STOP=1 -U buscabase -d buscabase
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-build api web
```

Restaure antes de subir a API: o healthcheck lê a tabela `snapshots`, e o site só arranca com a API saudável. A API aplica as migrações ao arrancar.

## Proxy reverso

Exemplo para Caddy, com as portas de omissão:

```
www.example.com {
	encode gzip zstd
	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		X-Frame-Options "DENY"
		Referrer-Policy "strict-origin-when-cross-origin"
	}
	handle /api* {
		reverse_proxy 127.0.0.1:8000
	}
	handle {
		reverse_proxy 127.0.0.1:3000
	}
}

example.com {
	redir https://www.example.com{uri} permanent
}
```

O proxy deve substituir o `X-Forwarded-For` enviado pelo visitante, porque o limite da conversa usa esse endereço. O Caddy já faz isso por omissão.

---

## Verificação

```bash
ORIGIN=https://www.example.com make smoke
```

`/api/health` mostra o recorte, o número de itens e se a conversa está ligada. `/api/codigos/EF05MA03` devolve o texto oficial, um código inexistente devolve 404 e um formato inválido devolve 400.

## Backup

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml --profile backup run --rm backup
```

O dump fica no volume `backup_data`. Agende a execução e copie os ficheiros para fora do servidor: backups do provedor podem desaparecer junto com a máquina.

## Atualização e volta atrás

- **Código:** gere imagens com outro `IMAGE_TAG`, carregue-as, mude a variável no `.env` e rode `up -d --no-build`. Para voltar, restaure o `IMAGE_TAG` anterior. Se houver migração nova, faça um dump antes.
- **Dados:** faça um dump do banco atual, restaure o novo num banco vazio e reinicie a API. `usage_events` e `recados` só existem em produção; preserve-os.
- **Nunca** use `docker compose down -v` em produção: ele apaga os volumes.

Uso alto da conversa: [high-usage.md](./high-usage.md).
