# 🤖 AI Triage Router

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.165+-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Poetry](https://img.shields.io/badge/Poetry-Dependency_Management-60A5FA?style=for-the-badge&logo=poetry&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-F59E0B?style=for-the-badge)

API REST modular de **triagem inteligente, classificação de intenções, extração de entidades e roteamento automatizado com Inteligência Artificial**.

Este serviço foi projetado como a **porta de entrada inteligente de um ecossistema modular de software**: ele recebe mensagens ou eventos em texto livre de diferentes canais, utiliza modelos de linguagem (LLMs) para estruturar os dados em contratos JSON padronizados, registra o histórico em banco relacional para observabilidade e encaminha cada solicitação para a fila de destino adequada — contando com *fallback* determinístico para garantir resiliência operacional.

---

## 🧩 Arquitetura e Adaptabilidade por Segmento

O núcleo do **AI Triage Router** separa a infraestrutura de API, validação de schemas e persistência das regras de negócio de cada domínio (`app/services/segments.py`). Dessa forma, o mesmo motor pode ser conectado a outros serviços do ecossistema ou adaptado para diferentes verticais sem quebrar os contratos de integração:

| Segmento (`segment`) | Papel da IA na Triagem | Exemplos de Filas de Destino (`target_queue`) |
| :--- | :--- | :--- |
| **`customer_support`** | Identifica intenção (reembolso, suporte técnico, cancelamento), analisa sentimento e extrai IDs de pedido ou documentos. | `billing_queue`, `tech_support_n2`, `retention_team` |
| **`infra_ops`** | Classifica alertas, logs de erro e incidentes operacionais por severidade e componente afetado. | `database_oncall`, `network_ops`, `app_critical` |
| **`service_desk`** | Tria solicitações internas, urgência de atendimento e encaminhamento por especialidade. | `access_management`, `hardware_support`, `general_helpdesk` |

---

## 🛠️ Stack Tecnológica

* **Linguagem:** Python 3.12+ (desenvolvido em ambiente Linux / WSL2 Ubuntu 24.04)
* **Framework Web & Validação:** FastAPI, Uvicorn e Pydantic v2 (`pydantic-settings`)
* **Inteligência Artificial:** Integração com APIs de LLMs, *Structured Outputs* (JSON), controle de latência/custo e *fallback* baseado em regras
* **Persistência & Dados:** SQLAlchemy e banco relacional SQL (SQLite em desenvolvimento / PostgreSQL em produção)
* **Qualidade & Testes:** Pytest e HTTPX (`TestClient`)
* **Gerenciamento & Infra:** Poetry, Git/GitHub (Conventional Commits) e Docker

---

## 📁 Estrutura do Projeto

```text
ai-triage-router/
├── app/
│   ├── __init__.py
│   ├── main.py                # Ponto de entrada da aplicação FastAPI
│   ├── api/
│   │   └── routes.py          # Endpoints versionados (/api/v1)
│   ├── core/
│   │   └── config.py          # Gestão de variáveis de ambiente (BaseSettings)
│   ├── db/
│   │   ├── session.py         # Conexão e sessão SQLAlchemy
│   │   └── models.py          # Modelos relacionais de histórico e métricas
│   ├── schemas/
│   │   └── triage.py          # Contratos JSON de entrada e saída (Pydantic)
│   └── services/
│       ├── ai_classifier.py   # Orquestração com IA, prompts e fallback
│       └── segments.py        # Regras isoladas por segmento de negócio
├── tests/
│   └── test_triage.py         # Suíte de testes automatizados com pytest
├── .env.example               # Modelo de variáveis de ambiente
├── .gitignore
├── pyproject.toml             # Dependências e configuração do Poetry
└── README.md
```

---

## 🔌 Contratos da API

### `GET /health`
Verifica a disponibilidade do serviço e o ambiente ativo para monitoramento e *healthchecks* de containers.

**Resposta (`200 OK`):**
```json
{
  "status": "ok",
  "service": "AI Triage Router",
  "environment": "development"
}
```

### `POST /api/v1/triage`
Recebe um evento ou mensagem não estruturada, executa a análise por IA conforme o segmento informado e retorna a decisão de roteamento.

**Requisição (`application/json`):**
```json
{
  "source": "whatsapp",
  "segment": "customer_support",
  "content": "Olá, meu pedido #84920 veio com cobrança duplicada no cartão e preciso resolver hoje."
}
```

**Resposta (`200 OK`):**
```json
{
  "intent": "billing_duplicate_charge",
  "priority": "high",
  "sentiment": "negative",
  "target_queue": "billing_priority_queue",
  "entities": {
    "order_id": "84920",
    "payment_method": "credit_card"
  },
  "used_fallback": false
}
```

---

## 🚀 Como Executar Localmente

### 1. Pré-requisitos
* Python 3.12+
* [Poetry](https://python-poetry.org/) instalado

### 2. Instalação e Configuração
```bash
# Clone o repositório
git clone https://github.com/lulavalenca/ai-triage-router.git
cd ai-triage-router

# Instale as dependências no ambiente virtual local (.venv)
poetry install

# Configure as variáveis de ambiente
cp .env.example .env
```

### 3. Subindo o Servidor de Desenvolvimento
```bash
poetry run uvicorn app.main:app --reload
```
* **API Base:** `[http://127.0.0.1:8000](http://127.0.0.1:8000)`
* **Documentação Interativa (Swagger UI):** `[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)`
* **Documentação Alternativa (ReDoc):** `[http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)`

### 4. Executando os Testes
```bash
poetry run pytest -v
```

---

## 🗺️ Roadmap de Desenvolvimento

- [x] **Etapa 0:** Estrutura modular do repositório, ambiente WSL2, Poetry e integração Git/GitHub.
- [ ] **Etapa 1:** Configuração base (`BaseSettings`), contratos JSON (`Pydantic`) e endpoints iniciais (`/health` e `/api/v1/triage`).
- [ ] **Etapa 2:** Persistência relacional com SQLAlchemy e consultas de histórico/métricas de triagem.
- [ ] **Etapa 3:** Integração com Inteligência Artificial, prompts estruturados, isolamento por segmento e *fallback* determinístico.
- [ ] **Etapa 4:** Suíte completa de testes automatizados (`pytest`), conteinerização com Docker e integração com o próximo módulo do ecossistema.

---

## 👨‍💻 Autor

Desenvolvido por **Lula Valença** — [GitHub](https://github.com/lulavalenca)