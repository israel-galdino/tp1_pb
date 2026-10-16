# Guia dos Segredos Urbanos — Agente de Viagens e Eventos

Projeto prático de agente autônomo desenvolvido com o **OpenAI Agents SDK** (`openai-agents` 0.24.0), **Pydantic v2**, persistência de sessão com **SQLiteSession** e recuperação de contexto via **RAG com Embeddings**.

---

## 🏛️ Arquitetura e Áreas de Conformidade

O projeto está estruturado em conformidade estrita com a rubrica acadêmica:

```
tp1_pb/
├── agente/
│   ├── __init__.py
│   ├── models.py       # Área C: Modelos Pydantic (OpcaoEvento, RespostaConsultor)
│   ├── tools.py        # Área A: Ferramentas decoradas com @function_tool
│   ├── memory.py       # Área B: Pipeline RAG com embeddings e SQLite
│   └── tests.py        # Testes automatizados (Áreas A, B e C)
├── main.py             # Entrada principal, Agent, Runner, SQLiteSession e loop interativo
├── pyproject.toml      # Configuração do projeto e dependências (uv / pip)
├── requirements.txt    # Dependências para instalação via pip / Docker
└── Dockerfile          # Contêiner para execução
```

### 1. Área A — Ferramentas Python (`agente/tools.py`)
- Decoradas com `@function_tool` do `openai-agents`.
- Tipagem rigorosa com docstrings completas (compatíveis com geração de schemas do SDK).
- Conectividade externa real: realiza chamadas HTTP reais via `httpx` para a API pública ViaCEP para validação e consulta de logradouro/bairro.
- Ferramentas registradas:
  - `search_events_by_city(city: str, month: str)`: Consulta eventos culturais em uma cidade e mês.
  - `get_venue_details(venue_name: str)`: Obtém endereço e instruções de acesso a um local (com consulta de CEP real).
  - `check_dates_availability(event_name: str)`: Confirma datas exatas e período de realização.

### 2. Área B — Memória Persistente e RAG (`agente/memory.py` & `main.py`)
Possui duas camadas independentes e complementares:
1. **Histórico de Conversação Persistente (`SQLiteSession`)**:
   - Fornecido nativamente pelo `openai-agents.SQLiteSession`.
   - Persiste as mensagens da sessão em `memoria.db`.
   - Mantém o histórico completo mesmo encerrando e reabrindo o programa com o mesmo `SESSION_ID`.
   - Sessões com IDs distintos (`session_id`) são estritamente isoladas.
2. **Pipeline RAG Semântico (`agente/memory.py`)**:
   - Vetorização com modelo de embeddings (`text-embedding-3-small`).
   - Armazenamento em SQLite (`rag_memory`), guardando vetor em formato binário (`BLOB`), texto e metadados.
   - Busca por similaridade de cosseno com limiar (`min_score=0.30`) e ranking dos top-k registros mais relevantes.
   - Injeção controlada do contexto recuperado no prompt do agente com separador evidente.
   - Extração automática de memórias relevantes após cada turno de conversa.

### 3. Área C — Saídas Estruturadas (`agente/models.py`)
- Modelos derivados de `pydantic.BaseModel`: `OpcaoEvento` e `RespostaConsultor`.
- Configurado diretamente no agente através de `output_type=RespostaConsultor`.
- Acesso à resposta através de `result.final_output` (objeto Pydantic tipado).
- Garante validação de tipos, serialização JSON e campos obrigatórios (`cidade`, `mes`, `recomendacao_final`, `eventos_encontrados`, `ferramentas_consultadas`, `memorias_utilizadas`).

---

## 🚀 Como Executar

### Pré-requisitos
- Python 3.10+ (ou ambiente virtual com `uv`)
- Chave de API da OpenRouter ou OpenAI no arquivo `.env`

### Configuração do `.env`
Crie ou edite o arquivo `.env` na raiz do projeto:
```env
OPENROUTER_API_KEY=sua_chave_aqui
OPENAI_MODEL_NAME=openai/gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
DB_PATH=memoria.db
SESSION_ID=sessao-padrao
```

### Instalação de Dependências
Com `uv`:
```bash
uv sync
```
Ou com `pip`:
```bash
pip install -r requirements.txt
```

### Execução da Aplicação
```bash
uv run python main.py
# ou
python main.py
```

---

## 🧪 Como Executar os Testes

O projeto conta com 22 testes automatizados cobrindo ferramentas, validação Pydantic, isolamento de sessões, persistência do SQLiteSession e funcionamento do pipeline RAG.

```bash
uv run python -m pytest agente/tests.py -v
```

---

## 🔄 Demonstração da Persistência e Isolamento de Sessões

1. **Persistência de Histórico**:
   - Inicie o agente: `SESSION_ID=sessao_usuario_1 uv run python main.py`
   - Diga: `Quero viajar para São Paulo em novembro`
   - Encerre o programa com `sair` ou `Ctrl+C`.
   - Reabra o agente com o mesmo identificador: `SESSION_ID=sessao_usuario_1 uv run python main.py`
   - Pergunte: `Qual cidade eu mencionei anteriormente?`
   - O agente responderá com base no histórico persistido pelo `SQLiteSession`.

2. **Isolamento de Sessões**:
   - Abra com uma nova sessão: `SESSION_ID=sessao_usuario_2 uv run python main.py`
   - Pergunte: `Qual cidade eu mencionei anteriormente?`
   - O histórico do usuário 1 não é herdado na sessão 2.

3. **Recuperação Semântica (RAG)**:
   - Consultas com sinônimos ou termos semanticamente correlatos recuperam memórias indexadas no banco vetorial persistido.

---

## ⚠️ Limitações Conhecidas
- A geração real de embeddings depende de conexão e saldo de API válido na OpenRouter/OpenAI. Em caso de indisponibilidade de rede ou falha de embedding, o agente opera em degradação graciosa (continua respondendo sem RAG).
- Os eventos de demonstração utilizam dados curados combinados com validação externa de endereços via API pública do ViaCEP.
# tp2_pb
