# Security Guardian Agent v2

> Agente autônomo de cibersegurança para monitoramento em tempo real de aplicações geradas por IA (vibe-coded apps), com análise inteligente via Claude, geolocalização de atacantes e bloqueio automático de IPs.

---

## O Problema que Resolve

Aplicações geradas com IA (vibe coding) são lançadas rapidamente — mas frequentemente com rotas sensíveis expostas, sem monitoramento de ataques e sem resposta automatizada a incidentes. Este agente preenche essa lacuna: monitora, analisa e age autonomamente, 24/7.

---

##  Como Funciona

O workflow é acionado por **3 gatilhos**:

| Gatilho | Descrição |
|---|---|
| `POST /security-logs` | Recebe logs em tempo real do servidor (Nginx, Apache, app) |
| `POST /manual-scan` | Varredura manual sob demanda |
| ` Scheduler (6h)` | Varredura automática a cada 6 horas |

### Pipeline de processamento

```
Ingestão de logs
    ↓
 Análise de Padrões de Ataque
    ↓
 Varredura de Rotas Sensíveis (.env, .git, wp-config, etc.)
    ↓
 Threat Gate — só prossegue se ameaças forem detectadas
    ↓
 Agregador de Métricas (por tipo, severidade, IP)
    ↓
 Geolocalização dos IPs atacantes (ip-api.com)
 Reputação via VirusTotal
    ↓
 Enriquecimento e Merge dos dados
    ↓
 Análise por IA (Claude Sonnet) — relatório completo em português
 Classificador de Severidade
    ↓
 Alerta Telegram    Ticket no Notion    Bloqueio via Cloudflare
```

---

## Ameaças Detectadas

O agente identifica automaticamente:

- **SQL Injection** — padrões UNION, SELECT, DROP, EXEC e variantes encodadas
- **XSS** — `<script>`, `javascript:`, `eval()`, `document.cookie`
- **Path Traversal** — `../`, `%2e%2e`, acesso a `/etc/passwd`
- **Remote Code Execution** — `cmd=`, `shell_exec`, `/bin/bash`
- **SSRF** — acesso a metadata interno, `169.254.169.254`
- **Sensitive File Access** — `.env`, `.git`, `id_rsa`, `secrets.json`
- **Admin Probe** — tentativas em `/admin`, `/phpmyadmin`, `/wp-admin`
- **Rate Abuse** — detecção de brute force por volume de requisições
- **Rotas Expostas** — varredura ativa de 18 endpoints críticos

---

##  Inteligência Artificial

O nó **AI Security Analyst** usa `claude-sonnet-4-20250514` para gerar um relatório completo contendo:

1. Resumo executivo para gestores não-técnicos
2. Análise técnica de cada ameaça crítica
3. Origem geográfica dos ataques
4. Validação com dados do VirusTotal
5. Vetores de ataque prováveis e intenção do atacante
6. Recomendações imediatas (próxima 1h)
7. Recomendações de médio prazo (24–72h)
8. Risk Score (0–100) com justificativa

---

##  Stack Técnica

| Camada | Tecnologia |
|---|---|
| Orquestração | n8n |
| IA / LLM | Anthropic Claude Sonnet (via API) |
| Geolocalização | ip-api.com (gratuito, sem API key) |
| Reputação de IPs | VirusTotal API (gratuito) |
| Alertas | Telegram Bot API |
| Tickets | Notion API |
| Bloqueio de IPs | Cloudflare API |
| Detecção de padrões | JavaScript (regex engine customizado) |

---

##  Estrutura do Repositório

```
 cybersecurity-agent/
├── security-agent-v2.json   # Workflow completo — importar direto no n8n
└── README.md
```

---

##  Como Usar

### Pré-requisitos

- n8n instalado (self-hosted ou cloud)
- Conta gratuita no [VirusTotal](https://virustotal.com) para obter API key
- Bot do Telegram criado via [@BotFather](https://t.me/botfather)
- (Opcional) Conta Notion e Cloudflare para tickets e bloqueio automático

### Instalação

1. Faça o download do arquivo `security-agent-v2.json`
2. No n8n, vá em **Workflows → Import from file**
3. Configure as variáveis de ambiente no painel do n8n:

```
TELEGRAM_CHAT_ID     → ID do seu chat/grupo no Telegram
NOTION_DB_ID         → ID da database do Notion para tickets
CF_ZONE_ID           → Zone ID da sua zona no Cloudflare
CF_EMAIL             → Email da sua conta Cloudflare
CF_API_KEY           → API Key do Cloudflare
VIRUSTOTAL_API_KEY   → API Key gratuita do VirusTotal
```

4. Ative o workflow e envie um log de teste:

```bash
curl -X POST https://seu-n8n.com/webhook/security-logs \
  -H "Content-Type: application/json" \
  -d '{"ip": "1.2.3.4", "url": "/admin?id=1 UNION SELECT", "method": "GET", "status": 200}'
```

---

##  Exemplo de Alerta no Telegram

```
 SECURITY ALERT — CRITICAL

 Resumo do Incidente
• Total de ameaças: 3
• Críticas: 2 🔴
• Altas: 1 🟠
• Risk Score: 87/100

 Tipos detectados:
• SQL_INJECTION
• SENSITIVE_FILE_ACCESS

 Origem geográfica:
• 1.2.3.4 → Beijing, China (AS4134 CHINANET)

 VirusTotal:
• Engines maliciosas: 12/94
• Confirmado malicioso:  SIM
```

---

##  Segurança

- Nenhuma credencial está hardcoded no workflow — tudo via variáveis de ambiente do n8n
- O agente usa `continueOnFail` nos nós externos (geo, VirusTotal) para garantir resiliência
- O Error Handler notifica via Telegram em caso de falha em qualquer nó

---

## 👤 Autor

**Rafael Souzza** — AI/ML Engineer & Automation Consultant  
📍 São Paulo, SP  
🔗 [LinkedIn](https://linkedin.com/in/seu-perfil) | [GitHub](https://github.com/seu-usuario)
