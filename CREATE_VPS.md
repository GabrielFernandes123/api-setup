# Guia Completo: Configuração de VPS para Múltiplos Produtos

Guia passo a passo para configurar uma VPS na Hetzner para hospedar múltiplos produtos Node/NestJS com Postgres compartilhado, Caddy como reverse proxy, e CI/CD via GitHub Actions.

## Sumário

1. [Criação da VPS na Hetzner](#1-criação-da-vps-na-hetzner)
2. [Hardening de segurança](#2-hardening-de-segurança)
3. [Instalação do Docker e estrutura de diretórios](#3-instalação-do-docker-e-estrutura-de-diretórios)
4. [Reverse proxy com Caddy](#4-reverse-proxy-com-caddy)
5. [Postgres compartilhado](#5-postgres-compartilhado)
6. [Deploy do primeiro produto com CI/CD](#6-deploy-do-primeiro-produto-com-cicd)
7. [Adicionar novos produtos](#7-adicionar-novos-produtos)
8. [Referência rápida de comandos](#8-referência-rápida-de-comandos)

---

## 1. Criação da VPS na Hetzner

### 1.1 Criar conta

1. Acessar [hetzner.com](https://hetzner.com) e criar conta
2. Completar validação de identidade (documento + cartão de crédito)
3. Ativar **autenticação em dois fatores (2FA)** em Settings → Security

### 1.2 Criar projeto

1. No Hetzner Cloud Console, clicar em **New Project**
2. Dar um nome identificável (ex: `produtos-principal`)

### 1.3 Provisionar servidor

No projeto, clicar em **Add Server** e configurar:

| Campo    | Valor                                     |
| -------- | ----------------------------------------- |
| Location | Falkenstein (FSN1) ou similar             |
| Image    | Ubuntu 24.04                              |
| Type     | CPX42 (8 vCPU AMD, 16GB RAM, 240GB NVMe)  |
| Volume   | Nenhum                                    |
| Network  | Nenhuma rede privada                      |
| Firewall | Pular (configurado no sistema)            |
| Backups  | Desativado (faremos backup externo)       |
| SSH Keys | Adicionar chave pública (veja 1.4)        |
| Name     | Nome identificável (ex: `vps-production`) |

### 1.4 Gerar chave SSH (no computador local)

```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
```

- Aceitar caminho padrão `~/.ssh/id_ed25519`
- Definir passphrase forte
- Copiar conteúdo da chave pública: `cat ~/.ssh/id_ed25519.pub`
- Adicionar ao Hetzner na criação do servidor

### 1.5 Primeiro acesso

```bash
ssh root@SEU_IP_DA_VPS
```

Confirmar fingerprint com `yes` na primeira conexão.

---

## 2. Hardening de Segurança

> **IMPORTANTE**: manter sessão SSH original aberta até testar novo acesso funcionar.

### 2.1 Atualizar sistema

```bash
apt update && apt upgrade -y
reboot
```

Reconectar após ~30 segundos.

### 2.2 Criar usuário não-root

```bash
adduser deploy
usermod -aG sudo deploy
```

Definir senha forte para o usuário `deploy` e guardar em gerenciador de senhas.

### 2.3 Copiar chave SSH para o novo usuário

```bash
mkdir -p /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
chown -R deploy:deploy /home/deploy/.ssh
```

### 2.4 Testar acesso com novo usuário

**Em outra janela** (mantendo a do root aberta):

```bash
ssh deploy@SEU_IP_DA_VPS
sudo whoami  # deve retornar "root"
```

### 2.5 Reforçar configuração SSH

```bash
sudo nano /etc/ssh/sshd_config
```

Ajustar/adicionar:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

Verificar também `/etc/ssh/sshd_config.d/50-cloud-init.conf` (pode sobrescrever):

```bash
sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
# Se contiver PasswordAuthentication yes, alterar para no ou remover o arquivo:
sudo rm /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Testar sintaxe e aplicar:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

**Testar em nova janela**: deploy deve conectar, root deve ser recusado.

### 2.6 Configurar firewall (UFW)

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
```

Confirmar com `y`.

### 2.7 Instalar fail2ban

```bash
sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
```

Conteúdo:

```ini
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 ::1

[sshd]
enabled = true
port = 22
```

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

### 2.8 Atualizações automáticas de segurança

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Selecionar **Yes**.

### 2.9 Hostname e timezone

```bash
sudo hostnamectl set-hostname vps-production
sudo timedatectl set-timezone America/Sao_Paulo
```

---

## 3. Instalação do Docker e Estrutura de Diretórios

### 3.1 Instalar Docker (repositório oficial)

```bash
# Dependências
sudo apt install -y ca-certificates curl gnupg

# Chave GPG oficial
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Adicionar repositório
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update

# Instalar
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 3.2 Permitir Docker sem sudo

```bash
sudo usermod -aG docker deploy
exit
```

Reconectar via SSH para aplicar.

### 3.3 Resolver UFW + Docker

```bash
sudo nano /etc/ufw/after.rules
```

Adicionar no final do arquivo:

```
# BEGIN UFW AND DOCKER
*filter
:ufw-user-forward - [0:0]
:ufw-docker-logging-deny - [0:0]
:DOCKER-USER - [0:0]
-A DOCKER-USER -j ufw-user-forward

-A DOCKER-USER -j RETURN -s 10.0.0.0/8
-A DOCKER-USER -j RETURN -s 172.16.0.0/12
-A DOCKER-USER -j RETURN -s 192.168.0.0/16

-A DOCKER-USER -p udp -m udp --sport 53 --dport 1024:65535 -j RETURN

-A DOCKER-USER -j ufw-docker-logging-deny -p tcp -m conntrack --ctorigsrc 0.0.0.0/0 --ctstate NEW
-A DOCKER-USER -j ufw-docker-logging-deny -p udp -m conntrack --ctorigsrc 0.0.0.0/0 --ctstate NEW

-A DOCKER-USER -j RETURN

-A ufw-docker-logging-deny -m limit --limit 3/min --limit-burst 10 -j LOG --log-prefix "[UFW DOCKER BLOCK] "
-A ufw-docker-logging-deny -j DROP

COMMIT
# END UFW AND DOCKER
```

```bash
sudo ufw reload
sudo systemctl restart docker
```

Liberar tráfego para portas 80 e 443:

```bash
sudo ufw route allow proto tcp from any to any port 80
sudo ufw route allow proto tcp from any to any port 443
```

### 3.4 Configurar rotação de logs do Docker

```bash
sudo nano /etc/docker/daemon.json
```

Conteúdo:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

```bash
sudo systemctl restart docker
```

### 3.5 Estrutura de diretórios

```bash
sudo mkdir -p /opt/stack
sudo chown deploy:deploy /opt/stack
mkdir -p /opt/stack/proxy
mkdir -p /opt/stack/postgres
mkdir -p /opt/stack/produtos
mkdir -p /opt/stack/backups
```

Estrutura final:

```
/opt/stack/
├── proxy/          # Caddy (reverse proxy)
├── postgres/       # Postgres compartilhado
├── produtos/       # Um subdiretório por produto
└── backups/        # Scripts de backup
```

### 3.6 Rede Docker compartilhada

```bash
docker network create stack-network
```

---

## 4. Reverse Proxy com Caddy

### 4.1 Estrutura do diretório

```bash
cd /opt/stack/proxy
mkdir -p data config
```

### 4.2 Caddyfile

```bash
nano /opt/stack/proxy/Caddyfile
```

Configuração inicial (placeholder):

```
{
    email seu-email@exemplo.com
    log {
        output stdout
        format json
    }
}

:80 {
    respond "Caddy funcionando!"
}
```

### 4.3 docker-compose.yml do Caddy

```bash
nano /opt/stack/proxy/docker-compose.yml
```

```yaml
services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./data:/data
      - ./config:/config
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

### 4.4 Subir Caddy

```bash
cd /opt/stack/proxy
docker compose up -d
docker compose logs caddy
```

### 4.5 Testar

Na VPS:

```bash
curl http://localhost
```

No computador local:

```bash
curl http://SEU_IP_DA_VPS
```

### 4.6 Adicionar domínios (quando disponíveis)

Para cada produto, criar registro A no DNS do domínio apontando para IP da VPS.

Editar Caddyfile:

```bash
nano /opt/stack/proxy/Caddyfile
```

Adicionar bloco por domínio:

```
api.produto.com.br {
    reverse_proxy nome-do-container:PORTA
}
```

Recarregar sem reiniciar:

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

---

## 5. Postgres Compartilhado

### 5.1 Estrutura

```bash
cd /opt/stack/postgres
mkdir -p init
touch .env
```

### 5.2 Gerar senha do superuser

```bash
openssl rand -hex 24
```

Guardar em gerenciador de senhas.

### 5.3 Configurar .env

```bash
nano /opt/stack/postgres/.env
```

```env
POSTGRES_SUPERUSER_PASSWORD=senha-gerada-aqui
```

```bash
chmod 600 /opt/stack/postgres/.env
```

### 5.4 docker-compose.yml do Postgres

```bash
nano /opt/stack/postgres/docker-compose.yml
```

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_SUPERUSER_PASSWORD}
      POSTGRES_DB: postgres
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - stack-network
    deploy:
      resources:
        limits:
          memory: 4G
        reservations:
          memory: 1G
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    command:
      - "postgres"
      - "-c"
      - "max_connections=200"
      - "-c"
      - "shared_buffers=2GB"
      - "-c"
      - "effective_cache_size=6GB"
      - "-c"
      - "work_mem=16MB"
      - "-c"
      - "maintenance_work_mem=256MB"
      - "-c"
      - "wal_buffers=16MB"
      - "-c"
      - "checkpoint_completion_target=0.9"

volumes:
  postgres-data:
    name: postgres-data

networks:
  stack-network:
    external: true
```

### 5.5 Script de inicialização (databases e usuários)

Gerar senhas (uma por produto):

```bash
openssl rand -hex 24
openssl rand -hex 24
```

> **Importante**: usar `-hex` em vez de `-base64` para evitar caracteres especiais em URLs.

Criar o script:

```bash
nano /opt/stack/postgres/init/01-create-databases.sql
```

```sql
-- Produto A
CREATE USER produto_a WITH PASSWORD 'SENHA_HEX_PRODUTO_A';
CREATE DATABASE produto_a_db OWNER produto_a;
GRANT ALL PRIVILEGES ON DATABASE produto_a_db TO produto_a;

-- Produto B
CREATE USER produto_b WITH PASSWORD 'SENHA_HEX_PRODUTO_B';
CREATE DATABASE produto_b_db OWNER produto_b;
GRANT ALL PRIVILEGES ON DATABASE produto_b_db TO produto_b;

-- Isolamento de schema
\c produto_a_db
REVOKE ALL ON SCHEMA public FROM public;
GRANT ALL ON SCHEMA public TO produto_a;

\c produto_b_db
REVOKE ALL ON SCHEMA public FROM public;
GRANT ALL ON SCHEMA public TO produto_b;
```

**CRÍTICO**: permissões do arquivo devem permitir leitura pelo container:

```bash
chmod 644 /opt/stack/postgres/init/01-create-databases.sql
```

### 5.6 Subir Postgres

```bash
cd /opt/stack/postgres
docker compose up -d
docker compose logs -f postgres
```

Aguardar aparecer `running /docker-entrypoint-initdb.d/01-create-databases.sql` e `database system is ready`.

### 5.7 Validar

```bash
docker exec -it postgres psql -U postgres -c "\l"
docker exec -it postgres psql -U postgres -c "\du"
```

Deve listar os databases e usuários criados.

### 5.8 Testar conexão de produto

```bash
docker run --rm -it --network stack-network postgres:16-alpine \
  psql -h postgres -U produto_a -d produto_a_db
```

Deve pedir senha e conectar com a senha correta.

### 5.9 Adicionar novos produtos depois

Quando já houver Postgres rodando:

```bash
docker exec -it postgres psql -U postgres
```

```sql
CREATE USER produto_novo WITH PASSWORD 'senha-gerada';
CREATE DATABASE produto_novo_db OWNER produto_novo;
GRANT ALL PRIVILEGES ON DATABASE produto_novo_db TO produto_novo;

\c produto_novo_db
REVOKE ALL ON SCHEMA public FROM public;
GRANT ALL ON SCHEMA public TO produto_novo;
\q
```

### 5.10 String de conexão para APIs

Formato (dentro da rede Docker):

```
postgresql://USUARIO:SENHA@postgres:5432/DATABASE?schema=public
```

Exemplo:

```
postgresql://produto_a:SENHA_HEX@postgres:5432/produto_a_db?schema=public
```

> Usar `postgres` (nome do container), não `localhost` ou IP.

---

## 6. Deploy do Primeiro Produto com CI/CD

### 6.1 Preparação do projeto (local)

#### 6.1.1 Dockerfile para NestJS + Prisma

Criar `Dockerfile` na raiz do projeto:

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

#### 6.1.2 .dockerignore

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

#### 6.1.3 .env.example

```env
NODE_ENV=production
PORT=3333
DATABASE_URL="postgresql://user:password@host:5432/database?schema=public"
# Demais variáveis...
```

#### 6.1.4 Migrations automáticas no start

No `package.json`, ajustar:

```json
"start:prod": "prisma migrate deploy && node dist/main"
```

Confirmar que `dotenv` está em `dependencies` (não `devDependencies`).

### 6.2 Preparação na VPS

#### 6.2.1 Estrutura do produto

```bash
cd /opt/stack/produtos
mkdir nome-do-produto
cd nome-do-produto
```

#### 6.2.2 Arquivo .env

```bash
nano /opt/stack/produtos/nome-do-produto/.env
```

```env
DATABASE_URL=postgresql://usuario:SENHA@postgres:5432/database_do_produto?schema=public
PORT=3333
NODE_ENV=production
# Demais variáveis...
```

```bash
chmod 600 /opt/stack/produtos/nome-do-produto/.env
```

#### 6.2.3 docker-compose.yml

```bash
nano /opt/stack/produtos/nome-do-produto/docker-compose.yml
```

```yaml
services:
  api:
    image: ghcr.io/SEU_USUARIO/NOME_DO_REPO:latest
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

### 6.3 Autenticar VPS no GitHub Container Registry

#### 6.3.1 Criar Personal Access Token

No GitHub:

1. **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. **Generate new token (classic)**
3. Scope: apenas `read:packages`
4. Copiar token gerado

#### 6.3.2 Login na VPS

```bash
echo "TOKEN_GERADO" | docker login ghcr.io -u SEU_USUARIO --password-stdin
```

Deve retornar `Login Succeeded`.

### 6.4 Configurar GitHub Actions

#### 6.4.1 Criar chave SSH dedicada (local)

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_actions_deploy
```

**Sem passphrase** (Enter direto).

#### 6.4.2 Adicionar chave pública na VPS

Conteúdo da pública:

```bash
cat ~/.ssh/github_actions_deploy.pub
```

Na VPS, como `deploy`:

```bash
echo "COLA_A_CHAVE_PUBLICA" >> ~/.ssh/authorized_keys
```

#### 6.4.3 Configurar secrets no GitHub

No repositório do projeto: **Settings** → **Secrets and variables** → **Actions**

| Secret             | Valor                                                  |
| ------------------ | ------------------------------------------------------ |
| `VPS_HOST`         | IP da VPS                                              |
| `VPS_USER`         | `deploy`                                               |
| `VPS_SSH_KEY`      | Conteúdo da **chave privada** (inteiro, com BEGIN/END) |
| `VPS_PROJECT_PATH` | `/opt/stack/produtos/nome-do-produto`                  |

#### 6.4.4 Workflow de deploy

Criar `.github/workflows/deploy.yml`:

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

### 6.5 Branch protection da main

No repositório: **Settings** → **Branches** → **Add rule** aplicado a `main`:

- Require a pull request before merging
- Require conversation resolution before merging
- Do not allow bypassing the above settings

### 6.6 Primeiro deploy

```bash
git checkout -b chore/setup-deploy
git add Dockerfile .dockerignore .env.example .github/workflows/deploy.yml
git commit -m "chore: configura CI/CD com GitHub Actions"
git push origin chore/setup-deploy
```

Abrir PR no GitHub, aprovar e mergear. Workflow dispara automaticamente.

### 6.7 Validar deploy

Na VPS:

```bash
docker ps --filter "name=nome-do-produto"
docker logs nome-do-produto-api
```

### 6.8 Testar API internamente

```bash
docker exec caddy wget -qO- http://nome-do-produto-api:3333/
```

### 6.9 Adicionar domínio no Caddyfile

Criar registro A no DNS: `api.seudominio.com.br` → IP da VPS.

```bash
nano /opt/stack/proxy/Caddyfile
```

Adicionar:

```
api.seudominio.com.br {
    reverse_proxy nome-do-produto-api:3333
}
```

Recarregar Caddy:

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
docker logs -f caddy
```

Aguardar `certificate obtained successfully`.

### 6.10 Teste end-to-end

```bash
curl https://api.seudominio.com.br/
```

---

## 7. Adicionar Novos Produtos

Para cada produto novo, o fluxo é:

### 7.1 Criar database e usuário no Postgres

```bash
docker exec -it postgres psql -U postgres
```

```sql
CREATE USER novo_produto WITH PASSWORD 'senha-hex-gerada';
CREATE DATABASE novo_produto_db OWNER novo_produto;
GRANT ALL PRIVILEGES ON DATABASE novo_produto_db TO novo_produto;
\c novo_produto_db
REVOKE ALL ON SCHEMA public FROM public;
GRANT ALL ON SCHEMA public TO novo_produto;
\q
```

### 7.2 Criar estrutura na VPS

```bash
cd /opt/stack/produtos
mkdir novo-produto
cd novo-produto
```

Criar `.env` e `docker-compose.yml` (seguir modelo do 6.2).

### 7.3 Preparar projeto no GitHub

- Adicionar `Dockerfile`, `.dockerignore`, `.env.example`
- Configurar secrets no repositório (VPS_HOST, VPS_USER, VPS_SSH_KEY, VPS_PROJECT_PATH apontando para `/opt/stack/produtos/novo-produto`)
- Adicionar workflow `.github/workflows/deploy.yml`

### 7.4 Configurar branch protection

Settings → Branches → Add rule para `main`.

### 7.5 Primeiro deploy

Via PR para main.

### 7.6 Adicionar ao Caddyfile

```
api.novoproduto.com.br {
    reverse_proxy novo-produto-api:PORTA
}
```

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

---

## 8. Referência Rápida de Comandos

### Status geral

```bash
# Containers rodando
docker ps

# Logs de um container
docker logs -f NOME_DO_CONTAINER

# Recursos da máquina
free -h
df -h
htop
```

### Postgres

```bash
# Acessar como superuser
docker exec -it postgres psql -U postgres

# Acessar como usuário de produto
docker exec -it postgres psql -U usuario -d database

# Listar databases
docker exec postgres psql -U postgres -c "\l"

# Listar usuários
docker exec postgres psql -U postgres -c "\du"
```

### Deploy manual (sem Actions)

```bash
cd /opt/stack/produtos/nome-do-produto
docker compose pull
docker compose up -d
```

### Restart de serviço

```bash
cd /opt/stack/produtos/nome-do-produto
docker compose restart
```

### Ver logs do Caddy

```bash
docker logs -f caddy
```

### Recarregar Caddyfile sem restart

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

### Testar API internamente

```bash
docker exec caddy wget -qO- http://NOME_CONTAINER:PORTA/
```

### Firewall

```bash
sudo ufw status
sudo ufw reload
```

### Fail2ban

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

### Verificar espaço em disco do Docker

```bash
docker system df
```

### Limpar imagens/containers antigos

```bash
docker system prune -a
```

---

## Próximos passos sugeridos

- **Backup automatizado** do Postgres para storage externo (Backblaze B2, S3)
- **Monitoramento** com Uptime Kuma, Sentry ou similar
- **VPS de staging** separada para testes antes de produção
- **Logs centralizados** com Loki + Grafana ou serviço SaaS
- **Rotação de secrets** periódica (senhas do banco, PATs do GitHub)

---

## Observações de segurança

- Nunca commitar arquivos `.env` com senhas reais
- Manter arquivo `.env.example` atualizado no repositório como referência
- Rotacionar Personal Access Tokens periodicamente
- Monitorar `fail2ban` para ver tentativas de invasão
- Aplicar atualizações manuais fora das de segurança automáticas (kernel updates, major versions)
- Fazer backup antes de qualquer migração estrutural do banco
