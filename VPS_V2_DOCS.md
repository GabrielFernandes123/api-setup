# Roadmap de Melhorias — VPS de Produção

Próximos passos para evoluir a infraestrutura, organizados por prioridade e retorno.

## Sumário

- [Contexto atual](#contexto-atual)
- [Tier 1 — Essenciais](#tier-1--essenciais)
- [Tier 2 — Importantes conforme cresce](#tier-2--importantes-conforme-cresce)
- [Tier 3 — Refinamentos e resiliência](#tier-3--refinamentos-e-resiliência)
- [Tier 4 — Alto nível e futuro](#tier-4--alto-nível-e-futuro)
- [Ordem de execução recomendada](#ordem-de-execução-recomendada)

---

## Contexto atual

**O que já está configurado:**

- VPS Hetzner CPX42 com Ubuntu 24.04
- Hardening de segurança (SSH por chave, firewall UFW, fail2ban, atualizações automáticas)
- Docker + Docker Compose com UFW compatível
- Caddy como reverse proxy com HTTPS automático (Let's Encrypt)
- Postgres 16 compartilhado com databases/usuários isolados por produto
- Pipeline CI/CD via GitHub Actions (build → push GHCR → deploy SSH)
- Branch protection na main exigindo PR

**O que falta para ser "produção séria":**

Os três itens do Tier 1 são o mínimo antes de ter clientes pagantes. Os demais são evoluções conforme o negócio cresce.

---

## Tier 1 — Essenciais

Devem ser implementados antes de colocar dados reais de clientes na infra.

### 1.1 Backup automatizado do Postgres

**Problema que resolve:** hoje, se o Postgres corromper ou a VPS sumir, perde-se todos os dados. Backup é obrigatório antes de ter dados reais de clientes.

**Estratégia recomendada:**

- Script bash executando `pg_dump` diário de cada database separadamente
- Compressão (gzip) e cifragem com senha (gpg ou openssl)
- Upload para storage externo (fora da Hetzner)
- Retenção escalonada: últimos 7 diários + 4 semanais + 6 mensais
- Execução via cron (diário, ~3h da manhã)
- **Teste de restore mensal** — backup não testado não conta como backup

**Storage recomendado:**

- **Backblaze B2** — $0.006/GB/mês, API compatível com S3, sem egress cost até 3x do armazenado
- **Cloudflare R2** — $0.015/GB/mês, zero egress cost
- **AWS S3 Glacier** — mais barato a longo prazo mas restore demora horas

**Custo estimado:** $1-3/mês para volume típico de 5 produtos iniciais.

**Complexidade:** baixa. 2-3 horas de trabalho incluindo teste de restore.

**Pontos importantes:**

- Backup deve estar fora da VPS (se VPS cair, backup precisa sobreviver)
- Senha de cifragem guardada em gerenciador de senhas, **não na VPS**
- Script deve enviar alerta por email/Telegram se backup falhar
- Documentar processo de restore passo a passo

**Comando base para o pg_dump:**

```bash
docker exec postgres pg_dump -U postgres -d DATABASE_NAME | gzip > backup_$(date +%Y%m%d).sql.gz
```

---

### 1.2 Monitoramento de uptime e alertas

**Problema que resolve:** hoje você só descobre que um produto caiu quando o cliente reclama.

**Estratégia recomendada — usar dois monitores (interno + externo):**

**Uptime Kuma (self-hosted, na própria VPS):**

- Sobe como container em `/opt/stack/monitoring/`
- Monitora endpoints de todos os produtos (HTTP check a cada 1-5 min)
- Monitora o próprio Postgres e Caddy
- Dashboard visual mostrando status histórico
- Alertas via Telegram, Discord, Slack, email, webhooks

**UptimeRobot (SaaS externo, tier free):**

- 50 monitores grátis, checks a cada 5 min
- Roda fora da sua infra (se VPS cair, ainda alerta)
- Status page pública opcional

**Por que dois:** se a VPS cair, Uptime Kuma cai junto e não manda alerta. UptimeRobot externo garante notificação mesmo nesse caso.

**Alertas recomendados:**

- Produto fora do ar por mais de 2 min
- Certificado HTTPS vencendo em menos de 7 dias
- Uso de disco acima de 80%
- Uso de memória acima de 85%

**Complexidade:** baixa. 1-2 horas de setup.

---

### 1.3 Sentry para rastreamento de erros

**Problema que resolve:** hoje, quando um usuário tem erro na API, a única forma de descobrir é lendo logs manualmente. Muitos erros passam despercebidos.

**O que Sentry faz:**

- Captura automática de exceptions não tratadas
- Contexto completo em cada erro: stack trace, request, usuário, variáveis de ambiente relevantes
- Agrupamento inteligente (erros parecidos viram 1 issue, não floodam)
- Alertas por email/Slack quando erro novo aparece
- Tendências: "esse erro tá ficando mais frequente"
- Source maps para ver erro no código original (não no compilado)

**Tier free:** 5.000 eventos/mês, 1 projeto. Suficiente pra começar em cada produto.

**Integração NestJS:**

```bash
yarn add @sentry/nestjs @sentry/profiling-node
```

Configuração em `main.ts`:

```typescript
import * as Sentry from "@sentry/nestjs";
import { nodeProfilingIntegration } from "@sentry/profiling-node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  integrations: [nodeProfilingIntegration()],
  tracesSampleRate: 0.1, // 10% das requests pra performance monitoring
  profilesSampleRate: 0.1,
});
```

**Complexidade:** baixa. 1 hora por produto.

**Variável a adicionar no `.env`:** `SENTRY_DSN`

---

## Tier 2 — Importantes conforme cresce

Implementar quando os produtos ganharem usuários pagantes e volume relevante.

### 2.1 VPS de staging separada

**Problema que resolve:** hoje o fluxo é PR → merge → produção. Se algo quebrar, quebra com cliente vendo.

**Solução:** VPS menor e barata rodando cópia da infra de produção.

**Recomendação de máquina:** Hetzner CPX21 (~€7,50/mês, 3 vCPU, 4GB RAM, 80GB NVMe). Aguenta staging de 10-12 produtos confortavelmente.

**Fluxo de branches revisado:**

```
feature/xyz → develop → main
             ↓          ↓
          staging    produção
```

- Merge em `develop` dispara deploy automático em staging
- Merge em `main` dispara deploy em produção
- PR de `develop` para `main` é o "release" (testado em staging)

**Ou fluxo simplificado (trunk-based):**

- Staging sempre roda uma versão de `main` atrasada (ex: 24h)
- Ou todo PR cria um ambiente de preview temporário

**Setup:** basicamente replicar o processo do guia principal, mas em máquina menor, com nome de containers prefixados com `staging-`.

**Complexidade:** média. 1 dia de trabalho.

---

### 2.2 CI completo (testes e qualidade)

**Problema que resolve:** pipeline atual só builda e deploya. Erros chegam em produção.

**Adicionar ao workflow do GitHub Actions:**

**Antes do build:**

- Linter (ESLint + Prettier)
- Type-check (`tsc --noEmit`)
- Testes unitários (`jest`)
- Build de validação do Docker (sem push)

**Code review automático:**

- **CodeRabbit** — revisão de IA em todo PR, aponta bugs/segurança/melhorias. ~$15/dev/mês
- **GitHub Copilot Code Review** — nativo do GitHub, menos profundo mas integrado
- **Claude Code Review** via workflow custom — controle total do prompt, pago por uso da API

**Branch protection revisada:**

- Exigir CI verde antes de mergear
- Exigir 1 aprovação humana
- Exigir resolução de todos os comentários

**Testes prioritários para começar (não precisa 100% de cobertura):**

1. Rotas de autenticação (login, register, refresh token)
2. Rotas de pagamento (checkout, webhooks)
3. Lógica de negócio crítica (cálculos, regras de domínio)

Cobertura vem depois; começar pelas rotas que se quebrarem geram ligação do cliente.

**Complexidade:** média. 1-2 dias distribuídos.

---

### 2.3 Logs centralizados

**Problema que resolve:** com 5+ produtos, `docker logs` individual não escala. Investigar um bug cross-produto vira arqueologia.

**Opções:**

**Self-hosted — Grafana Loki + Promtail:**

- Tudo na própria VPS
- Busca com linguagem LogQL (similar a PromQL)
- Integração com Grafana para dashboards
- Sem custo mensal, mas consome RAM/disco da VPS

**SaaS:**

- **Axiom** — 500GB/mês grátis, UI excelente, queries SQL-like
- **Better Stack Logs** — free tier, ingestão fácil
- **Datadog** — caro mas referência de mercado
- **Papertrail** — simples, bom pra começar

**Recomendação:** **Axiom free tier** — setup mais rápido, volume generoso, não onera a VPS.

**Integração:** agent Vector ou Fluent Bit rodando como container, coletando stdout de todos os containers e enviando para o serviço escolhido.

**O que centralizar:**

- Logs de aplicação (stdout/stderr dos containers)
- Logs de acesso do Caddy (requests HTTP)
- Logs do Postgres (slow queries, conexões)
- Logs de sistema (fail2ban, auth, systemd)

**Alertas úteis baseados em logs:**

- Spike de 500s em alguma API
- Rate de login failures anormal
- Query lenta no Postgres acima de N ms
- Nova mensagem de erro que nunca apareceu antes

**Complexidade:** média. 1 dia.

---

### 2.4 Redis compartilhado

**Problema que resolve:** algumas funcionalidades pedem Redis (cache, filas, sessões distribuídas, rate limiting stateful).

**Estratégia:** mesmo padrão do Postgres — um Redis compartilhado, namespacing por prefixo de key (`produto_a:session:123`, `produto_b:cache:abc`).

**docker-compose básico:**

```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: redis
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD} --maxmemory 1gb --maxmemory-policy allkeys-lru
    volumes:
      - redis-data:/data
    networks:
      - stack-network
    deploy:
      resources:
        limits:
          memory: 1.5G

volumes:
  redis-data:

networks:
  stack-network:
    external: true
```

**Quando subir:** só quando algum produto realmente precisar. Não vale preventivamente.

**Complexidade:** baixa. 1-2 horas.

---

### 2.5 PgBouncer (connection pooling)

**Problema que resolve:** quando passar de 5-6 produtos, o número de conexões abertas ao Postgres começa a ficar alto. Cada conexão ociosa consome ~10MB de RAM.

**O que PgBouncer faz:**

- Fica entre as APIs e o Postgres
- APIs abrem muitas conexões ao PgBouncer (barato)
- PgBouncer mantém pool pequeno ao Postgres real
- Economia significativa de RAM no Postgres

**Exemplo prático:**

- Sem PgBouncer: 8 APIs × 15 conexões = 120 conexões = ~1.2GB de RAM no Postgres
- Com PgBouncer: 8 APIs × 15 conexões ao PgBouncer + 20 conexões reais ao Postgres = ~200MB

**Modos de pooling:**

- **Session** — conexão dedicada enquanto cliente está ativo. Compatível com tudo.
- **Transaction** — conexão liberada após cada transação. Mais eficiente, mas quebra features como `SET` persistente, prepared statements.
- **Statement** — conexão liberada após cada query. Muito restritivo, raramente usado.

**Recomendação:** modo `transaction`, ciente das limitações (Prisma funciona bem em transaction mode).

**Quando subir:** 6+ produtos ou quando `max_connections` começar a saturar.

**Complexidade:** baixa (container extra) mas requer ajuste de cada DATABASE_URL para apontar ao PgBouncer.

---

## Tier 3 — Refinamentos e resiliência

### 3.1 Métricas e dashboards

**Problema que resolve:** visibilidade de performance e recursos. Hoje você sabe que tá no ar, não sabe se tá bem.

**Opções:**

**Beszel** — ferramenta nova e leve, focada em monitoramento de VPS:

- Dashboard visual com CPU, RAM, disco, rede
- Métricas de containers individuais
- Alertas configuráveis
- Setup em 5 minutos

**Grafana + Prometheus** — stack clássica:

- Mais completo e flexível
- Métricas customizadas da aplicação (RPS, latência por endpoint, erros)
- Integra com Loki (logs) e Tempo (traces)
- Mais complexo de configurar

**Netdata** — meio-termo:

- Auto-instrumentação de quase tudo
- Dashboard rico out-of-the-box
- Cloud tier gratuito

**Recomendação inicial:** **Beszel** para monitoramento de infra + métricas nativas do Sentry para aplicação.

**Métricas importantes a monitorar:**

- CPU, RAM, disco, rede da VPS
- Uso de recursos por container
- Postgres: conexões abertas, cache hit ratio, queries lentas
- APIs: request rate, latência P95/P99, error rate

**Complexidade:** média para Beszel, alta para Grafana+Prometheus.

---

### 3.2 Cloudflare como CDN/WAF

**Problema que resolve:** VPS exposta diretamente à internet é alvo fácil. Não há proteção contra ataques de camada 7 (DDoS, bots, SQL injection, XSS).

**O que Cloudflare grátis oferece:**

- Proxy reverso na frente da VPS (oculta IP real)
- Proteção DDoS automática (inclusive camada 3/4 e 7)
- WAF básico (bloqueia ataques comuns)
- Rate limiting por IP
- Cache de assets estáticos
- Analytics de tráfego
- Certificados SSL extras (além do Let's Encrypt da Caddy)

**Como funciona:**

```
Usuário → Cloudflare (filtra/cacheia) → VPS (Caddy) → API
```

**Configuração:**

1. Adicionar domínio ao Cloudflare
2. Atualizar nameservers no registrador
3. Ativar proxy (nuvem laranja) nos registros A dos domínios
4. Configurar "Full (strict)" SSL no Cloudflare
5. Restringir firewall da VPS para aceitar apenas IPs do Cloudflare (opcional, máxima segurança)

**Benefício colateral importante:** IP da VPS fica oculto. Ataques direto no IP ficam impossíveis sem descobrir o IP real (que não é trivial se você esconder direito).

**Complexidade:** baixa. 1-2 horas incluindo mudança de nameserver.

---

### 3.3 Rotação automática de credenciais

**Problema que resolve:** hoje as senhas e tokens estão configurados e ficam para sempre. Boa prática de segurança exige rotação periódica.

**Credenciais que devem rotacionar:**

- Senhas dos usuários do Postgres (cada 6 meses)
- Personal Access Tokens do GitHub (cada 3-6 meses)
- Chaves SSH dedicadas (cada 12 meses)
- API keys de serviços externos (conforme política de cada um)

**Processo documentado (manual para começar):**

1. Gerar nova credencial
2. Adicionar a nova sem remover a antiga (onde suportado)
3. Atualizar arquivos `.env` e secrets do GitHub
4. Redeploy dos serviços afetados
5. Validar que nova credencial funciona
6. Remover credencial antiga

**Ferramentas para automação avançada (overkill para tamanho atual):**

- HashiCorp Vault
- AWS Secrets Manager
- Infisical (open source)
- 1Password Secrets Automation

**Recomendação:** documentar processo manual agora, automatizar só se time crescer.

**Complexidade:** baixa (manual), alta (automação).

---

### 3.4 Automação de migrations pesadas

**Problema que resolve:** migrations em tabelas grandes (milhões de registros) podem travar produção por minutos ou horas.

**Estratégias:**

**Migrations não-bloqueantes:**

- `ALTER TABLE ... ADD COLUMN` sem DEFAULT é rápido
- Adicionar índices com `CREATE INDEX CONCURRENTLY`
- Evitar `ALTER COLUMN` em tabelas grandes
- Usar `NOT VALID` + `VALIDATE CONSTRAINT` para constraints

**Ferramentas:**

- `pg-online-schema-change` (ex-Braintree)
- `pg_repack` para reorganizar tabelas sem lock

**Feature flags para mudanças estruturais:**

1. Migration adiciona coluna opcional
2. Deploy com código que escreve em ambos (antigo + novo)
3. Backfill dos dados existentes
4. Deploy com código que lê do novo
5. Migration remove coluna antiga

**Testes de migration em staging:**

- Restaurar dump de produção em staging
- Rodar migration nova
- Medir tempo e impacto
- Só mergear para main se validado

**Complexidade:** alta. Só preocupa quando volume de dados exigir.

---

## Tier 4 — Alto nível e futuro

### 4.1 Alta disponibilidade (HA)

**Quando considerar:** quando 5 min de downtime custar mais que o custo extra de infra (2-3x).

**Arquitetura mínima de HA:**

- 2 VPS em datacenters diferentes (ex: FSN1 e NBG1 da Hetzner)
- Load balancer na frente (Hetzner LB gerenciado, ~€5/mês)
- Postgres com replicação streaming (primary + replica)
- Failover automático com `pg_auto_failover` ou `Patroni`
- Redis com sentinel ou cluster
- DNS com health checks (Cloudflare, Route53)

**Custo estimado:** 2.5x a 3x o custo atual.

**Complexidade:** muito alta.

**Alternativa pragmática:** aceitar downtime raro e manter backup impecável + processo de restore rápido documentado.

---

### 4.2 Migração para ARM (CAX)

**Quando:** depois de 6+ meses de operação estável em x86, para economizar custos.

**Ganho:** ~30% mais barato pelo mesmo perfil de recursos.

**Trabalho:**

- Builds multi-arch no GitHub Actions (`docker buildx`)
- Testar cada produto em ARM antes de migrar
- Validar que todas as dependências nativas têm versões ARM

**Imagens que funcionam nativamente em ARM:**

- Postgres, Redis, Caddy: sim
- Node.js: sim
- Prisma: sim, mas requer build correto

**Complexidade:** média. Principalmente testes.

---

### 4.3 Infrastructure as Code (IaC)

**Quando:** quando tiver múltiplos ambientes (prod, staging, dev) e precisar de reprodutibilidade perfeita.

**Stack recomendada:**

**Terraform** para provisionar:

- VPS na Hetzner
- Registros DNS
- Firewalls
- Volumes, redes, etc.

**Ansible** para configurar:

- Hardening do sistema
- Instalação de Docker
- Deploy de configurações (Caddyfile, etc.)

**Resultado:** VPS inteira reconstruível em 30 minutos com 1 comando.

**Benefícios:**

- Documentação viva da infra
- Versionamento de mudanças
- Rollback fácil
- Setup de ambiente novo padronizado

**Contras:**

- Curva de aprendizado alta
- Overhead para time pequeno
- Valor aparece só com múltiplos ambientes

**Complexidade:** alta. Investimento de 1-2 semanas iniciais.

---

### 4.4 Feature flags

**Problema que resolve:** deploy e release ficam acoplados. Toda mudança vai para 100% dos usuários imediatamente. Impossível fazer rollback seletivo sem redeploy.

**Solução:** feature flags desacoplam código de ativação.

**Ferramentas:**

- **Unleash** — open source, self-hosted, ~$0
- **PostHog** — open source + cloud, tem analytics junto
- **LaunchDarkly** — referência de mercado, pago
- **Flagsmith** — open source + cloud

**Benefícios:**

- Deploy com feature desligada, ativa gradualmente (1% → 10% → 50% → 100%)
- A/B testing fácil
- Kill switch instantâneo se feature quebrar
- Release independente de deploy

**Quando faz diferença real:** a partir de 10+ devs ou funcionalidades de alto impacto.

**Complexidade:** média.

---

## Ordem de execução recomendada

### Próximas 2 semanas — Essenciais (Tier 1)

1. **Backup automatizado do Postgres** — crítico, não deveria esperar
2. **Monitoramento de uptime** (Uptime Kuma + UptimeRobot) — 1 tarde resolve
3. **Sentry nas APIs** — adicionar em cada produto conforme sobe

Com esses três, a infra deixa de ser "protótipo funcional" e vira "produção respeitável".

### Próximas 4-6 semanas — Qualidade

4. **CI completo** (linter, type-check, tests, CodeRabbit) — aumenta muito a qualidade
5. **VPS de staging** — quando houver clientes pagantes

### Conforme necessidade — Crescimento

6. **Logs centralizados** quando chegar em 3+ produtos em produção
7. **Cloudflare WAF** quando começar a receber ataques ou bots agressivos (geralmente 2-3 meses após ir ao ar)
8. **Redis** quando algum produto precisar de cache/filas
9. **PgBouncer** quando chegar em 6-8 produtos ou conexões saturarem

### Médio prazo — Maturidade

10. **Métricas/dashboards** (Beszel) quando sentir falta de visibilidade
11. **Rotação de credenciais** documentada
12. **Migrations em staging** automatizadas

### Futuro distante — Só se o negócio crescer muito

13. Alta disponibilidade (HA)
14. Infrastructure as Code
15. Migração para ARM
16. Feature flags

---

## Checklist rápido de prontidão para produção

Marcar conforme for implementando:

### Infraestrutura base (já feito)

- [x] VPS com hardening de segurança
- [x] Docker + Compose configurados
- [x] Reverse proxy com HTTPS automático
- [x] Postgres com isolamento por produto
- [x] CI/CD automatizado via GitHub Actions
- [x] Branch protection na main

### Tier 1 — Essenciais

- [ ] Backup automatizado para storage externo
- [ ] Teste de restore documentado e validado
- [ ] Monitoramento interno (Uptime Kuma)
- [ ] Monitoramento externo (UptimeRobot ou similar)
- [ ] Alertas configurados (Telegram/Discord/email)
- [ ] Sentry integrado em cada produto

### Tier 2 — Crescimento

- [ ] Ambiente de staging separado
- [ ] CI rodando lint + tests + type-check
- [ ] Code review automatizado (CodeRabbit ou similar)
- [ ] Logs centralizados
- [ ] Redis compartilhado (se necessário)
- [ ] PgBouncer (se necessário)

### Tier 3 — Refinamentos

- [ ] Dashboard de métricas (Beszel ou Grafana)
- [ ] Cloudflare na frente dos domínios
- [ ] Processo de rotação de credenciais documentado
- [ ] Processo de migration pesada documentado

### Tier 4 — Maturidade

- [ ] Infrastructure as Code (Terraform + Ansible)
- [ ] Alta disponibilidade multi-VPS
- [ ] Feature flags implementadas
- [ ] Migração para ARM (se aplicável)

---

## Recursos úteis

**Documentação de referência:**

- Backup PostgreSQL: https://www.postgresql.org/docs/current/backup.html
- Uptime Kuma: https://github.com/louislam/uptime-kuma
- Sentry NestJS: https://docs.sentry.io/platforms/javascript/guides/nestjs/
- Cloudflare proxy: https://developers.cloudflare.com/fundamentals/concepts/how-cloudflare-works/
- PgBouncer: https://www.pgbouncer.org/
- Terraform Hetzner: https://registry.terraform.io/providers/hetznercloud/hcloud/

**Comunidades:**

- r/selfhosted no Reddit
- r/devops no Reddit
- Discord do NestJS
- Awesome Self-Hosted no GitHub

---

**Última atualização:** guia criado após configuração inicial da VPS com primeiro produto no ar.
