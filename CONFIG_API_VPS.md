# Runbook: Subir Nova API na VPS

Passo a passo para adicionar um novo produto/API a uma VPS já configurada (com Postgres, Caddy e estrutura de diretórios prontos).

> **Pré-requisitos:** VPS já configurada seguindo o guia principal. Postgres rodando, Caddy rodando, rede `stack-network` criada, usuário `deploy` com acesso SSH e Docker.

## Sumário

- [Visão geral do processo](#visão-geral-do-processo)
- [Pré-requisitos e informações necessárias](#pré-requisitos-e-informações-necessárias)
- [Passo 1 — Criar database e usuário no Postgres](#passo-1--criar-database-e-usuário-no-postgres)
- [Passo 2 — Preparar o projeto](#passo-2--preparar-o-projeto)
- [Passo 3 — Preparar a VPS para receber o produto](#passo-3--preparar-a-vps-para-receber-o-produto)
- [Passo 4 — Configurar autenticação no GHCR](#passo-4--configurar-autenticação-no-ghcr)
- [Passo 5 — Configurar GitHub Actions](#passo-5--configurar-github-actions)
- [Passo 6 — Configurar DNS e Caddyfile](#passo-6--configurar-dns-e-caddyfile)
- [Passo 7 — Primeiro deploy](#passo-7--primeiro-deploy)
- [Passo 8 — Validação final](#passo-8--validação-final)
- [Checklist rápido](#checklist-rápido)
- [Troubleshooting](#troubleshooting)

---

## Visão geral do processo

Para subir uma nova API, o fluxo é:

1. **Banco:** criar database e usuário isolados no Postgres compartilhado
2. **Projeto:** adicionar Dockerfile, `.dockerignore`, workflow de GitHub Actions ao repositório
3. **VPS:** criar diretório do produto com `.env` e `docker-compose.yml`
4. **Autenticação:** garantir que a VPS consegue baixar imagem do GHCR
5. **GitHub:** configurar secrets do repositório para deploy SSH
6. **DNS + Caddy:** apontar domínio e adicionar bloco no Caddyfile
7. **Deploy:** abrir PR, mergear e validar
8. **Teste:** confirmar que responde publicamente via HTTPS

**Tempo estimado:** 1-2 horas para produto padrão (NestJS + Prisma).

---

## Pré-requisitos e informações necessárias

Antes de começar, tenha em mãos:

### Informações do produto

- [ ] **Nome curto do produto** (ex: `ex-prompt`) — usado em nomes de diretório, container, database
- [ ] **Repositório GitHub** no formato `usuario/nome-repo`
- [ ] **Porta da aplicação** (ex: 3333)
- [ ] **Script de start em produção** (ex: `yarn start:prod`, `npm start`)
- [ ] **Stack** (Node/NestJS, Python/FastAPI, Go, etc.)
- [ ] **Domínio ou subdomínio** para a API (ex: `api.produto.com.br`)
- [ ] **Lista de variáveis de ambiente** que a aplicação precisa

### Acesso e credenciais

- [ ] Acesso SSH à VPS como usuário `deploy`
- [ ] Acesso de admin ao repositório no GitHub
- [ ] Acesso ao registrador do domínio para configurar DNS
- [ ] Personal Access Token do GitHub para GHCR (criado no setup inicial da VPS)

---

## Passo 1 — Criar database e usuário no Postgres

### 1.1 Gerar senha do usuário do banco

No seu computador local:

```bash
openssl rand -hex 24
```

Copia a senha gerada e guarda no gerenciador de senhas como "Postgres VPS — `nome_do_produto`".

> **Importante:** usar `-hex` e não `-base64`. O formato hex evita caracteres especiais (`+`, `/`, `=`) que causam problemas em URLs de conexão.

### 1.2 Criar database e usuário

Conecta à VPS e executa:

```bash
docker exec -it postgres psql -U postgres
```

No prompt do `psql`, substitua `nome_produto` pelo nome real e cole a senha gerada:

```sql
CREATE USER nome_produto WITH PASSWORD 'senha_hex_gerada_aqui';
CREATE DATABASE nome_produto_db OWNER nome_produto;
GRANT ALL PRIVILEGES ON DATABASE nome_produto_db TO nome_produto;

\c nome_produto_db
REVOKE ALL ON SCHEMA public FROM public;
GRANT ALL ON SCHEMA public TO nome_produto;

\q
```

### 1.3 Validar criação

```bash
docker exec postgres psql -U postgres -c "\l" | grep nome_produto
docker exec postgres psql -U postgres -c "\du" | grep nome_produto
```

Ambos devem retornar resultados. Testa a conexão:

```bash
docker run --rm -it --network stack-network postgres:16-alpine \
  psql -h postgres -U nome_produto -d nome_produto_db
```

Cola a senha quando pedir. Deve conectar. Sai com `\q`.

### 1.4 Montar string de conexão

Formato:

```
postgresql://nome_produto:SENHA_HEX@postgres:5432/nome_produto_db?schema=public
```

Guarda essa string — vai ser usada no `.env` do produto.

> **Atenção:** usar `postgres` (nome do container) e não `localhost` nem IP.

---

## Passo 2 — Preparar o projeto

### 2.1 Dockerfile

Se o projeto ainda não tem, adicione um `Dockerfile` na raiz. Exemplo para **NestJS + Prisma + Yarn**:

```dockerfile
# ===== Estágio 1: Dependências =====
FROM node:24-alpine AS deps

RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile

# ===== Estágio 2: Build =====
FROM node:24-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN yarn prisma generate
RUN yarn build

# ===== Estágio 3: Dependências de Produção =====
FROM node:24-alpine AS prod-deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile --production

COPY prisma ./prisma
RUN yarn prisma generate

# ===== Estágio 4: Runtime =====
FROM node:24-alpine AS runner
WORKDIR /app

RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

COPY --from=prod-deps --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/prisma ./prisma
COPY --chown=nodejs:nodejs prisma.config.ts ./
COPY --chown=nodejs:nodejs tsconfig.json ./
COPY --chown=nodejs:nodejs package.json yarn.lock ./

USER nodejs
EXPOSE 3333
ENV NODE_ENV=production

CMD ["yarn", "start:prod"]
```

**Adaptações necessárias:**

- Versão do Node (`node:24-alpine`, `node:22-alpine` ou outro)
- Porta (`EXPOSE 3333`)
- Comando de start (`CMD`)
- Caminho do main compilado (`dist/main` ou `dist/src/main`)
- Se não usa Prisma, remover linhas de `prisma generate`
- Se não usa TypeScript, simplificar (remover estágio de build)

### 2.2 Garantir migrations no start (para Prisma)

No `package.json`, ajustar script:

```json
"start:prod": "prisma migrate deploy && node dist/main"
```

Confirma que `dotenv` está em `dependencies` (não `devDependencies`).

### 2.3 .dockerignore

Cria `.dockerignore` na raiz:

```
node_modules
npm-debug.log
yarn-debug.log
yarn-error.log
.env
.env.*
!.env.example
.git
.gitignore
.vscode
.idea
dist
build
coverage
*.log
README.md
.DS_Store
Dockerfile
docker-compose.yml
.github
test/
*.spec.ts
*.test.ts
```

### 2.4 .env.example

Arquivo de referência (vai pro git, sem valores reais):

```env
NODE_ENV=production
PORT=3333
DATABASE_URL="postgresql://user:password@host:5432/database?schema=public"

# Outras variáveis que a aplicação usa
# JWT_SECRET=
# SENTRY_DSN=
# ...
```

### 2.5 Workflow de GitHub Actions

Cria `.github/workflows/deploy.yml`:

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    name: Build and Push Docker Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata for Docker
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=raw,value=latest
            type=sha,prefix=,format=short

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    name: Deploy to VPS
    runs-on: ubuntu-latest
    needs: build-and-push

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd ${{ secrets.VPS_PROJECT_PATH }}
            docker compose pull
            docker compose up -d
            docker image prune -f
```

### 2.6 Commit local (sem push ainda)

Cria branch e commita, mas **não faz push ainda** — vamos configurar o resto antes:

```bash
git checkout -b chore/setup-deploy
git add Dockerfile .dockerignore .env.example .github/workflows/deploy.yml package.json
git commit -m "chore: configura CI/CD com GitHub Actions e Docker"
```

---

## Passo 3 — Preparar a VPS para receber o produto

### 3.1 Criar estrutura de diretórios

Na VPS, como `deploy`:

```bash
cd /opt/stack/produtos
mkdir nome-do-produto
cd nome-do-produto
```

### 3.2 Criar arquivo .env

```bash
nano /opt/stack/produtos/nome-do-produto/.env
```

Preencher com as variáveis reais:

```env
# Database (use a string montada no Passo 1.4)
DATABASE_URL=postgresql://nome_produto:SENHA_HEX@postgres:5432/nome_produto_db?schema=public

# Aplicação
PORT=3333
NODE_ENV=production

# Outras variáveis específicas do produto
# JWT_SECRET=...
# API_KEY_EXTERNA=...
```

Proteger o arquivo:

```bash
chmod 600 /opt/stack/produtos/nome-do-produto/.env
```

### 3.3 Criar docker-compose.yml

```bash
nano /opt/stack/produtos/nome-do-produto/docker-compose.yml
```

Conteúdo:

```yaml
services:
  api:
    image: ghcr.io/SEU_USUARIO/NOME_REPO:latest
    container_name: nome-do-produto-api
    restart: unless-stopped
    env_file:
      - .env
    networks:
      - stack-network
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 128M

networks:
  stack-network:
    external: true
```

**Adaptações:**

- `ghcr.io/SEU_USUARIO/NOME_REPO:latest` — substitui pelo caminho real da imagem
- `container_name` — padronizar como `nome-do-produto-api`
- `memory: 512M` — ajustar conforme tamanho da aplicação

---

## Passo 4 — Configurar autenticação no GHCR

> **Pular este passo** se a VPS já está autenticada (normalmente está, se foi configurada seguindo o guia inicial).

### 4.1 Verificar autenticação existente

```bash
cat ~/.docker/config.json
```

Se houver entrada para `ghcr.io`, a autenticação já existe. Pula para o Passo 5.

### 4.2 Caso precise autenticar

Usa o Personal Access Token criado na configuração inicial da VPS (scope `read:packages`):

```bash
echo "SEU_PAT" | docker login ghcr.io -u SEU_USUARIO --password-stdin
```

Deve retornar `Login Succeeded`.

### 4.3 Se o PAT expirou ou foi perdido

1. Vai ao GitHub: **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. Gera novo token com scope `read:packages`
3. Executa o comando acima com o novo token

---

## Passo 5 — Configurar GitHub Actions

### 5.1 Gerar chave SSH dedicada (recomendado por produto)

Dá para reusar uma chave SSH compartilhada entre produtos, mas ter uma por produto facilita rotação e auditoria.

No computador local:

```bash
ssh-keygen -t ed25519 -C "github-actions-nome-produto" -f ~/.ssh/github_actions_nome_produto
```

**Deixar passphrase em branco** (Enter direto).

### 5.2 Adicionar chave pública na VPS

Conteúdo da pública:

```bash
cat ~/.ssh/github_actions_nome_produto.pub
```

Na VPS, como `deploy`:

```bash
echo "COLA_A_CHAVE_PUBLICA_AQUI" >> ~/.ssh/authorized_keys
```

Verifica:

```bash
tail -5 ~/.ssh/authorized_keys
```

A chave nova deve aparecer ao final.

### 5.3 Configurar secrets no GitHub

No repositório do projeto: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret             | Valor                                                                                                                  |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `VPS_HOST`         | IP da VPS (ex: `178.104.254.120`)                                                                                      |
| `VPS_USER`         | `deploy`                                                                                                               |
| `VPS_SSH_KEY`      | Conteúdo **completo** da chave privada (`cat ~/.ssh/github_actions_nome_produto`), incluindo `-----BEGIN` e `-----END` |
| `VPS_PROJECT_PATH` | `/opt/stack/produtos/nome-do-produto`                                                                                  |

### 5.4 Configurar branch protection (se for repo novo)

**Settings** → **Branches** → **Add rule** aplicado em `main`:

- [x] Require a pull request before merging
- [x] Require approvals: 1
- [x] Dismiss stale pull request approvals when new commits are pushed
- [x] Require conversation resolution before merging
- [x] Do not allow bypassing the above settings

---

## Passo 6 — Configurar DNS e Caddyfile

### 6.1 Criar registro DNS

No registrador do domínio (Cloudflare, Namecheap, Registro.br, etc.):

- **Tipo:** A
- **Nome:** `api` (para `api.produto.com.br`) ou o subdomínio desejado
- **Valor:** IP da VPS
- **TTL:** automático ou 300

> **Cloudflare:** se usa Cloudflare, **desativa o proxy** (nuvem cinza) temporariamente para Caddy conseguir gerar certificado Let's Encrypt na primeira vez. Depois pode reativar.

### 6.2 Aguardar propagação DNS

```bash
dig api.seudominio.com.br +short
```

Deve retornar o IP da VPS. Propagação geralmente leva alguns minutos, mas pode levar até algumas horas.

### 6.3 Adicionar bloco no Caddyfile

Na VPS:

```bash
nano /opt/stack/proxy/Caddyfile
```

Adicionar bloco ao final:

```
api.seudominio.com.br {
    reverse_proxy nome-do-produto-api:3333
}
```

**Importante:**

- `nome-do-produto-api` deve corresponder ao `container_name` do docker-compose
- Porta deve ser a mesma do `EXPOSE` do Dockerfile
- DNS precisa estar propagado antes de recarregar Caddy (senão o Let's Encrypt falha)

### 6.4 Recarregar Caddy (sem restart)

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Acompanhar logs para validar emissão do certificado:

```bash
docker logs -f caddy
```

Deve aparecer: `certificate obtained successfully`. Ctrl+C para sair.

> **Se falhar o certificado:** DNS ainda não propagou, ou Cloudflare com proxy ativo, ou porta 80 bloqueada. Veja seção Troubleshooting.

---

## Passo 7 — Primeiro deploy

### 7.1 Push da branch e abertura de PR

No computador local:

```bash
git push origin chore/setup-deploy
```

No GitHub, abre PR dessa branch para `main`.

### 7.2 Revisar e mergear

- Revisar se Dockerfile, workflow e `.env.example` estão corretos
- Mergear PR na main

### 7.3 Acompanhar workflow

Na aba **Actions** do repositório, acompanhar a execução:

- **Job `build-and-push`:** builda imagem e envia ao GHCR (5-10 min no primeiro, depois 1-3 min com cache)
- **Job `deploy`:** conecta via SSH na VPS e executa `docker compose pull && up -d`

### 7.4 Verificar na VPS

```bash
docker ps --filter "name=nome-do-produto"
docker logs nome-do-produto-api
```

A aplicação deve estar rodando. Se usa Prisma com migrations no start, os logs devem mostrar:

```
Prisma schema loaded from prisma/schema.prisma.
Datasource "db": PostgreSQL database...
Applying migration ...
(ou)
No pending migrations to apply.
```

Seguido do start da aplicação.

---

## Passo 8 — Validação final

### 8.1 Testar internamente (rede Docker)

```bash
docker exec caddy wget -qO- http://nome-do-produto-api:3333/
```

Deve retornar alguma resposta da API (mesmo que 404, confirma que está acessível).

### 8.2 Testar externamente (HTTPS)

Do computador local:

```bash
curl https://api.seudominio.com.br/
```

Ou abrir no navegador. Deve retornar resposta da API com HTTPS válido (cadeado verde).

### 8.3 Verificar tabelas no banco (se usa Prisma)

```bash
docker exec -it postgres psql -U nome_produto -d nome_produto_db
```

```sql
\dt
```

Deve listar as tabelas criadas pelas migrations. `\q` para sair.

### 8.4 Verificar logs estão limpos

```bash
docker logs --tail 50 nome-do-produto-api
```

Não deve ter erros recorrentes.

### 8.5 Testar endpoints principais

Testa pelo menos um endpoint de cada rota principal (registro, login, rota autenticada, etc.) — com Postman, Insomnia, ou `curl`:

```bash
curl -X POST https://api.seudominio.com.br/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"test"}'
```

---

## Checklist rápido

Use para novos produtos sem precisar reler o documento todo:

### Banco de dados

- [ ] Gerar senha hex (`openssl rand -hex 24`)
- [ ] Criar user, database e grants no Postgres
- [ ] Testar conexão com novo usuário
- [ ] Montar `DATABASE_URL`

### Projeto (GitHub)

- [ ] Adicionar `Dockerfile` adaptado à stack
- [ ] Adicionar `.dockerignore`
- [ ] Adicionar `.env.example`
- [ ] Ajustar `start:prod` com migrations (Prisma)
- [ ] Adicionar `.github/workflows/deploy.yml`
- [ ] Commit em branch `chore/setup-deploy`

### VPS

- [ ] `mkdir /opt/stack/produtos/nome-do-produto`
- [ ] Criar `.env` com `chmod 600`
- [ ] Criar `docker-compose.yml` apontando para imagem GHCR
- [ ] Confirmar autenticação no GHCR (ou refazer login se expirou)

### GitHub Actions

- [ ] Gerar chave SSH dedicada (ou usar existente)
- [ ] Adicionar pública no `authorized_keys` da VPS
- [ ] Configurar secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `VPS_PROJECT_PATH`
- [ ] Configurar branch protection na main

### DNS e Caddy

- [ ] Criar registro A no DNS apontando para VPS
- [ ] Aguardar propagação (`dig dominio +short`)
- [ ] Adicionar bloco no Caddyfile
- [ ] `caddy reload` e validar certificado

### Deploy e validação

- [ ] Push da branch, abrir PR, aprovar, mergear
- [ ] Acompanhar workflow verde
- [ ] Validar container rodando na VPS
- [ ] Testar interno (`wget` do Caddy)
- [ ] Testar externo (HTTPS via navegador ou curl)
- [ ] Verificar tabelas criadas no banco
- [ ] Testar endpoints principais

---

## Troubleshooting

### Workflow falha no build

**Erro típico:** `ERROR: failed to solve` ou similar.

**Investigação:**

1. Ver log completo do step "Build and push"
2. Tentar buildar localmente: `docker build -t teste .`
3. Se builda local mas falha no Actions, geralmente é problema de permissão ou cache

**Causas comuns:**

- `Dockerfile` com erro de sintaxe
- Dependência nativa que não builda no Alpine (adicionar `apk add` necessários)
- Arquivo necessário não copiado (ex: `prisma.config.ts`)
- Falta de `libc6-compat` para dependências que precisam de glibc

### Workflow falha no deploy SSH

**Erro típico:** `Permission denied (publickey)` ou timeout.

**Investigação:**

1. Confirmar `VPS_HOST` está correto
2. Confirmar chave privada em `VPS_SSH_KEY` está completa (com BEGIN/END)
3. Confirmar chave pública foi adicionada em `~/.ssh/authorized_keys` do `deploy` na VPS
4. Testar manualmente: `ssh -i ~/.ssh/chave_local deploy@IP_VPS`

### `docker compose pull` falha no deploy

**Erro:** `unauthorized` ou `manifest not found`.

**Causa mais comum:** VPS não está autenticada no GHCR ou PAT expirou.

**Solução:** executar novamente `docker login ghcr.io` na VPS com PAT válido (veja Passo 4).

### Container sobe mas dá erro de conexão com banco

**Erro típico:** `Can't reach database server` ou `ECONNREFUSED`.

**Investigação:**

1. Verificar `.env` na VPS tem `DATABASE_URL` correta
2. Confirmar que o hostname é `postgres` (nome do container), não `localhost`
3. Confirmar que container está na rede `stack-network`:
   ```bash
   docker inspect nome-do-produto-api --format '{{json .NetworkSettings.Networks}}'
   ```

### Migrations do Prisma falham

**Erro:** `The datasource.url property is required in your Prisma config file`.

**Causa:** Prisma 6 com `prisma.config.ts` exige que `dotenv` seja carregado explicitamente.

**Solução:**

1. Confirmar `prisma.config.ts` tem `import 'dotenv/config';` no topo
2. Confirmar `dotenv` está em `dependencies` (não `devDependencies`)
3. Confirmar `prisma.config.ts` está sendo copiado para a imagem final (verificar Dockerfile)

### Caddy não gera certificado HTTPS

**Erro nos logs:** `could not obtain certificate` ou similar.

**Investigação:**

1. Confirmar DNS propagou: `dig dominio +short`
2. Se usa Cloudflare, **desativar proxy** (nuvem cinza) temporariamente
3. Confirmar porta 80 está acessível publicamente: `curl http://seu_ip`
4. Verificar rate limit do Let's Encrypt (5 erros por hora, 50 certificados por semana)

### Domínio responde 502 Bad Gateway

**Causa:** Caddy não consegue alcançar o container backend.

**Investigação:**

1. Container da API está rodando? `docker ps`
2. Nome do container no Caddyfile bate com `container_name` do docker-compose?
3. Porta no Caddyfile bate com `EXPOSE` e `PORT` da aplicação?
4. Container e Caddy estão na mesma rede? `docker network inspect stack-network`

### Domínio responde lento ou com timeout

**Causas possíveis:**

- Falta de recursos na VPS (verificar `htop`, `free -h`, `df -h`)
- Query lenta no banco (verificar logs do Postgres)
- Aplicação travada (verificar logs do container)

**Investigação:**

```bash
# Uso geral
htop
free -h
df -h

# Logs do container
docker logs --tail 100 nome-do-produto-api

# Queries ativas no Postgres
docker exec postgres psql -U postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE state != 'idle';"
```

---

## Comandos úteis durante operação

### Ver todos os containers da stack

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### Reiniciar um produto específico

```bash
cd /opt/stack/produtos/nome-do-produto
docker compose restart
```

### Forçar pull de imagem nova (sem GitHub Actions)

```bash
cd /opt/stack/produtos/nome-do-produto
docker compose pull
docker compose up -d
```

### Ver logs ao vivo

```bash
docker logs -f nome-do-produto-api
```

### Entrar no container para debug

```bash
docker exec -it nome-do-produto-api sh
```

### Acessar banco de um produto

```bash
docker exec -it postgres psql -U nome_produto -d nome_produto_db
```

### Ver uso de recursos por container

```bash
docker stats
```

### Limpar imagens antigas (sobra após updates)

```bash
docker image prune -f
```

---

## Padrão de nomes recomendado

Manter consistência entre produtos facilita operação. Padronizar:

| Item                  | Padrão                      | Exemplo                         |
| --------------------- | --------------------------- | ------------------------------- |
| Nome curto do produto | kebab-case                  | `ex-prompt`                     |
| Diretório na VPS      | kebab-case                  | `/opt/stack/produtos/ex-prompt` |
| Container da API      | `<produto>-api`             | `ex-prompt-api`                 |
| Usuário do banco      | snake_case                  | `ex_prompt`                     |
| Database              | `<produto>_db` (snake_case) | `ex_prompt_db`                  |
| Subdomínio            | `api.produto.com.br`        | `api.exprompt.com.br`           |
| Branch de setup       | `chore/setup-deploy`        | —                               |

---

## Após subir o produto — próximos passos recomendados

Depois que o produto está no ar e estável, considere:

1. **Adicionar Sentry** para rastreamento de erros
2. **Adicionar monitoramento** no Uptime Kuma / UptimeRobot
3. **Incluir backup** no script centralizado do Postgres (adicionar o novo database)
4. **Revisar variáveis de ambiente** — nada sensível commitado? `.env` está no `.gitignore`?
5. **Documentar endpoints** (Swagger/Scalar) e disponibilizar
6. **Configurar alerta** se container reiniciar muitas vezes (indica loop de crash)

---

**Tempo total médio para subir produto novo usando este runbook:** 60-90 minutos para quem já fez antes, 2-3 horas na primeira vez.
