[README.md](https://github.com/user-attachments/files/26766844/README.md)
# Pipeline DJEN — Automação de Intimações Judiciais

Automação end-to-end para captura, classificação e processamento de intimações judiciais via **DJEN** (portal PJe) e **Google Calendar**, com suporte para cálculo de prazos processuais, enriquecimento de dados via **DataJud** e geração de briefings automáticos.

**Desenvolvido para**: Escritórios de advocacia que precisam de **notificações em tempo real** de intimações, **cálculo automático de prazos** e **priorização inteligente** de ações judiciais.

---

## 🚀 Funcionalidades Principais

| Funcionalidade | Descrição |
|---|---|
| **Captura DJEN** | Lê intimações direto da API pública PJe (comunicaapi) sem login |
| **Classificação Inteligente** | Detecta tipo de ato (intimação, decisão, despacho) e audiências |
| **Cálculo de Prazos** | Calcula automaticamente prazos respeitando feriados nacionais e recesso forense |
| **Enriquecimento DataJud** | Busca status atual do processo no portal DataJud (STJ) |
| **Score de Urgência** | Prioriza casos por urgência (fatal, resposta obrigatória, etc.) |
| **Briefing Automático** | Gera relatório HTML consolidado com todos os casos do dia |
| **Integração Calendar** | Cria eventos automáticos no Google Calendar (deduplicado por KEY) |
| **E-mail HTML** | Envia briefings formatados para advogado e assistente |
| **Agendamento** | Rodas automaticamente via cron/launchd (configurável) |

---

## 📋 Requisitos

- **Python 3.8+**
- **Google Calendar** (com acesso via iCal URLs privadas)
- **Gmail** (com autenticação de aplicativo configurada)
- **Acesso à internet** (APIs PJe/DataJud públicas — sem login)
- **Conhecimento básico**: Variáveis de ambiente, configuração de cronjobs

---

## 🔧 Instalação Rápida

### 1️⃣ Clone o repositório

```bash
git clone https://github.com/seu-usuario/pipeline-djen.git
cd pipeline-djen
```

### 2️⃣ Configure o ambiente

```bash
cp .env.example .env
# Edite .env com suas credenciais (ver SETUP.md para detalhes)
nano .env
```

### 3️⃣ Instale dependências

```bash
pip install -r requirements.txt
```

### 4️⃣ Teste o pipeline

```bash
python3 src/pipeline_djen.py
```

Se tudo correr bem, um arquivo `pipeline_output.json` será gerado. ✅

---

## 📚 Documentação

- **[SETUP.md](docs/SETUP.md)** — Configuração passo-a-passo (Google Calendar, Gmail, cron)
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** — Diagrama e explicação da arquitetura
- **[API.md](docs/API.md)** — Referência das APIs DJEN e DataJud
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — Como contribuir para o projeto

---

## 📦 Estrutura do Projeto

```
pipeline-djen/
├── src/                          # Código principal
│   ├── pipeline_djen.py          # Orquestrador principal
│   ├── classificador_ato.py       # Classifica tipo de ato (intimação, decisão, etc.)
│   ├── calculadora_prazos.py      # Cálculo de prazos com feriados
│   ├── enriquecimento.py          # Busca em DataJud, scoring
│   ├── gerador_emails.py          # Formata HTML dos e-mails
│   ├── enviador_email.py          # Envia via SMTP/Gmail
│   ├── ler_calendar_ical.py       # Lê calendários via iCal (sem token Claude)
│   └── formatador_eventos.py      # Formata eventos pra Calendar
├── docs/                          # Documentação
│   ├── SETUP.md                   # Guia de configuração
│   ├── ARCHITECTURE.md            # Diagrama + explicação
│   └── API.md                     # Referência de APIs
├── examples/                      # Exemplos de entrada/saída
│   ├── sample_comunicacao.json     # Resposta DJEN de exemplo
│   ├── sample_pipeline_output.json # Saída do pipeline
│   └── sample_calendar_event.json  # Evento formatado para Calendar
├── tests/                         # Testes unitários
│   ├── test_calculadora_prazos.py # Testes de cálculo de prazo
│   └── test_classificador.py       # Testes de classificação
├── .env.example                   # Arquivo de configuração (template)
├── requirements.txt               # Dependências Python
├── run_pipeline.sh                # Script de execução (para cron/launchd)
└── README.md                      # Este arquivo
```

---

## ⚙️ Fluxo de Execução

```
┌─────────────────────────────────────────────────────────┐
│ 1. Captura DJEN                                         │
│    └─> GET /api/v1/comunicacao (API pública PJe)       │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│ 2. Classificação + Cálculo de Prazos                    │
│    ├─> Detecta tipo de ato (regex)                     │
│    ├─> Identifica audiências                           │
│    └─> Calcula prazo (CPC art. 219, feriados)         │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│ 3. Enriquecimento (DataJud)                             │
│    ├─> Status do processo                              │
│    ├─> Partes ativas                                   │
│    └─> Score de urgência                               │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│ 4. Geração de Briefing HTML + E-mails                   │
│    ├─> Consolida todos os casos                        │
│    └─> Formata e envia para advogado + assistente      │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│ 5. Criação de Eventos no Google Calendar               │
│    ├─> Lê eventos existentes (dedup)                   │
│    └─> Cria novos eventos (com KEY única)              │
└─────────────────────────────────────────────────────────┘
```

---

## 🕐 Agendamento Automático

### macOS (launchd)

```bash
# Cria um agendador que roda o pipeline seg-sex às 07h30
bash scripts/setup_launchd.sh
```

### Linux (cron)

```bash
# Adicione a seu crontab:
30 7 * * 1-5 /path/to/pipeline-djen/run_pipeline.sh >> /var/log/pipeline-djen.log 2>&1
```

---

## 🔑 Credenciais e Segurança

⚠️ **IMPORTANTE**: Nunca comite `.env` no repositório. Está listado em `.gitignore`.

### Obter credenciais:

| Credencial | Como Obter | Segurança |
|---|---|---|
| **Gmail App Password** | https://myaccount.google.com/apppasswords | Requer 2FA |
| **iCal URLs** | Google Calendar > Configurações > Integração | Use URLs PRIVADAS (com token) |
| **DataJud** | Pública (sem chave) | API limitada, sem auth |
| **DJEN** | Pública (sem chave) | API pública PJe, sem auth |

---

## 📊 Exemplos de Uso

### Executar pipeline manualmente

```bash
python3 src/pipeline_djen.py
```

### Gerar apenas briefing (sem enviar e-mail)

```bash
python3 src/pipeline_djen.py --dry-run
```

### Teste de cálculo de prazo

```bash
python3 src/calculadora_prazos.py --data-publ 2026-04-15 --dias 5
# Resultado: 2026-04-22 (respeitando feriados)
```

---

## 🐛 Troubleshooting

| Problema | Solução |
|---|---|
| **"GMAIL_APP_PASSWORD inválida"** | Verifique autenticação 2FA em Gmail |
| **"Sem conectividade DJEN"** | Verifique internet; API PJe pode estar temporariamente indisponível |
| **"iCal URL inválida"** | Use URL PRIVADA (termina em `/private-.../basic.ics`) |
| **Eventos não criados no Calendar** | Verifique se Google Calendar MCP está autenticado |

Mais detalhes em [SETUP.md](docs/SETUP.md).

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Leia [CONTRIBUTING.md](CONTRIBUTING.md) para:
- Como reportar bugs
- Como submeter pull requests
- Padrões de código
- Testes obrigatórios

---

## 📄 Licença

Este projeto está licenciado sob [MIT License](LICENSE).

---

## 👨‍💼 Autor

**Desenvolvido por**: Alice Bocca 

---

## 📞 Suporte

- 📖 Documentação: Ver `docs/`
- 🐛 Issues: [GitHub Issues](https://github.com/seu-usuario/pipeline-djen/issues)
- 💬 Discussões: [GitHub Discussions](https://github.com/seu-usuario/pipeline-djen/discussions)

---

**Última atualização**: 2026-04-15
