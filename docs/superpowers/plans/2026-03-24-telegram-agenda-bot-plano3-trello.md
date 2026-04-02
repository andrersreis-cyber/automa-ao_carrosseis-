# Telegram Agenda Bot — Plano 3: Integração Trello + Gestão de Tarefas

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Integrar o bot ao Trello para criar cards automáticos de reuniões, permitir criação/atualização de tarefas via bot, exibir dashboard de tarefas para o Diretor e disparar alertas de prazo vencido.

**Architecture:** Camada de serviço `TrelloService` encapsula toda a comunicação com a API via `py-trello`; o `TaskService` coordena persistência no Supabase e sincronização com os cards Trello. Handlers Telegram novos são adicionados ao `main.py` existente via `ConversationHandler` para o fluxo multi-step de criação de tarefa. Um `APScheduler` roda em background dentro do processo do bot para disparar o alerta diário de tarefas atrasadas.

**Tech Stack:** Python 3.11+, python-telegram-bot 20.x, py-trello 0.19+, APScheduler 3.x, Supabase, pytest, pytest-asyncio, pytest-mock

> **Nota de Paths:** Todos os caminhos de arquivo nos cabeçalhos das Tasks são **relativos ao diretório `telegram-agenda-bot/`**. Antes de iniciar, certifique-se de que o working directory é `telegram-agenda-bot/`. Os comandos `git` devem ser executados na raiz do repositório pai.

---

## Estrutura de Arquivos

```
telegram-agenda-bot/
├── src/
│   ├── bot/
│   │   ├── config.py                        # MODIFICAR — adicionar vars Trello + Scheduler
│   │   ├── main.py                          # MODIFICAR — registrar handlers novos
│   │   ├── handlers/
│   │   │   ├── task.py                      # CRIAR — /tarefa, /tarefas, /status
│   │   │   └── admin.py                     # CRIAR — /dashboard (somente Bruno)
│   │   └── keyboards.py                     # MODIFICAR — teclados para tarefas/status
│   ├── services/
│   │   ├── trello_service.py                # CRIAR — wrapper py-trello
│   │   └── task_service.py                  # CRIAR — CRUD tarefas no Supabase + sync Trello
│   ├── models/
│   │   └── task.py                          # CRIAR — dataclass Task
│   └── database/
│       └── migrations/
│           └── 002_tasks_trello.sql         # CRIAR — tabela tasks + coluna trello_member_id
├── tests/
│   ├── test_trello_service.py               # CRIAR
│   ├── test_task_service.py                 # CRIAR
│   ├── test_task_handler.py                 # CRIAR
│   └── test_admin_handler.py                # CRIAR
└── requirements.txt                         # MODIFICAR — adicionar py-trello, APScheduler
```

---

## Task 1: Dependências e Variáveis de Ambiente

**Files:**
- Modify: `requirements.txt`
- Modify: `src/bot/config.py`
- Modify: `.env.example`

- [ ] **Step 1.1: Atualizar requirements.txt**

```txt
python-telegram-bot==20.7
supabase==2.3.0
python-dotenv==1.0.0
py-trello==0.19.0
APScheduler==3.10.4
pytest==7.4.0
pytest-asyncio==0.23.0
pytest-mock==3.12.0
```

- [ ] **Step 1.2: Instalar novas dependências**

```bash
cd telegram-agenda-bot
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install py-trello==0.19.0 APScheduler==3.10.4
```

Esperado: instalação sem erros.

- [ ] **Step 1.3: Atualizar .env.example com variáveis do Trello**

```env
TELEGRAM_BOT_TOKEN=seu_token_aqui
SUPABASE_URL=sua_url_aqui
SUPABASE_KEY=sua_chave_aqui

# Trello
TRELLO_API_KEY=sua_api_key_trello
TRELLO_TOKEN=seu_token_trello
TRELLO_BOARD_ID=id_do_board_existente

# IDs das listas do Board (obter via GET /1/boards/{id}/lists)
TRELLO_LIST_REUNIOES_ID=
TRELLO_LIST_TAREFAS_ID=
TRELLO_LIST_EM_ANDAMENTO_ID=
TRELLO_LIST_CONCLUIDO_ID=

# Telegram chat_ids dos usuários (preencher após /start)
BRUNO_CHAT_ID=
URSULA_CHAT_ID=
MARCOS_CHAT_ID=
ANDRE_CHAT_ID=
KEILA_CHAT_ID=
```

- [ ] **Step 1.4: Atualizar config.py**

```python
# src/bot/config.py
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    TELEGRAM_TOKEN: str = os.getenv("TELEGRAM_BOT_TOKEN", "")
    SUPABASE_URL: str = os.getenv("SUPABASE_URL", "")
    SUPABASE_KEY: str = os.getenv("SUPABASE_KEY", "")

    # Trello
    TRELLO_API_KEY: str = os.getenv("TRELLO_API_KEY", "")
    TRELLO_TOKEN: str = os.getenv("TRELLO_TOKEN", "")
    TRELLO_BOARD_ID: str = os.getenv("TRELLO_BOARD_ID", "")
    TRELLO_LIST_REUNIOES_ID: str = os.getenv("TRELLO_LIST_REUNIOES_ID", "")
    TRELLO_LIST_TAREFAS_ID: str = os.getenv("TRELLO_LIST_TAREFAS_ID", "")
    TRELLO_LIST_EM_ANDAMENTO_ID: str = os.getenv("TRELLO_LIST_EM_ANDAMENTO_ID", "")
    TRELLO_LIST_CONCLUIDO_ID: str = os.getenv("TRELLO_LIST_CONCLUIDO_ID", "")

    # Status de tarefas mapeados para listas do Trello
    STATUS_PARA_LISTA: dict = {
        "tarefas": "TRELLO_LIST_TAREFAS_ID",
        "em_andamento": "TRELLO_LIST_EM_ANDAMENTO_ID",
        "concluido": "TRELLO_LIST_CONCLUIDO_ID",
    }

    CARGOS = {
        "diretor": "Diretor",
        "financeiro": "Financeiro",
        "comercial": "Comercial",
        "engenheiro": "Engenheiro",
        "assistente_tec": "Assistente Tecnico",
    }

    @classmethod
    def validate(cls):
        assert cls.TELEGRAM_TOKEN, "TELEGRAM_BOT_TOKEN nao configurado"
        assert cls.SUPABASE_URL, "SUPABASE_URL nao configurado"
        assert cls.SUPABASE_KEY, "SUPABASE_KEY nao configurado"

    @classmethod
    def validate_trello(cls):
        assert cls.TRELLO_API_KEY, "TRELLO_API_KEY nao configurado"
        assert cls.TRELLO_TOKEN, "TRELLO_TOKEN nao configurado"
        assert cls.TRELLO_BOARD_ID, "TRELLO_BOARD_ID nao configurado"

    @classmethod
    def get_list_id(cls, status: str) -> str:
        """Retorna o ID da lista Trello correspondente ao status."""
        attr = cls.STATUS_PARA_LISTA.get(status)
        if not attr:
            raise ValueError(f"Status desconhecido: {status}")
        return getattr(cls, attr)
```

- [ ] **Step 1.5: Commit**

```bash
git add telegram-agenda-bot/requirements.txt telegram-agenda-bot/src/bot/config.py telegram-agenda-bot/.env.example
git commit -m "chore: adicionar dependencias py-trello e APScheduler, vars Trello no config"
```

---

## Task 2: Migration do Banco — Tabela `tasks` e `trello_member_id`

**Files:**
- Create: `src/database/migrations/002_tasks_trello.sql`

- [ ] **Step 2.1: Escrever SQL da migration**

```sql
-- src/database/migrations/002_tasks_trello.sql

-- Coluna para vincular usuário ao membro do Trello
ALTER TABLE users ADD COLUMN IF NOT EXISTS trello_member_id TEXT;

-- Tabela de tarefas
CREATE TABLE IF NOT EXISTS tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    titulo TEXT NOT NULL,
    descricao TEXT,
    responsavel_id UUID REFERENCES users(id) NOT NULL,
    criado_por_id UUID REFERENCES users(id) NOT NULL,
    prazo DATE NOT NULL,
    status TEXT NOT NULL DEFAULT 'tarefas'
        CHECK (status IN ('tarefas', 'em_andamento', 'concluido')),
    trello_card_id TEXT,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Trigger para atualizar updated_at automaticamente
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tasks_updated_at
    BEFORE UPDATE ON tasks
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Index para busca por responsável e status (usado no dashboard e /tarefas)
CREATE INDEX IF NOT EXISTS idx_tasks_responsavel ON tasks(responsavel_id);
CREATE INDEX IF NOT EXISTS idx_tasks_status ON tasks(status);
CREATE INDEX IF NOT EXISTS idx_tasks_prazo ON tasks(prazo);
```

- [ ] **Step 2.2: Aplicar migration via MCP Supabase**

Use a ferramenta MCP `apply_migration` com o conteúdo do SQL acima.

- [ ] **Step 2.3: Verificar colunas criadas**

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name = 'tasks'
ORDER BY ordinal_position;
```

Esperado: `id`, `titulo`, `descricao`, `responsavel_id`, `criado_por_id`, `prazo`, `status`, `trello_card_id`, `created_at`, `updated_at`

```sql
SELECT column_name FROM information_schema.columns
WHERE table_name = 'users' AND column_name = 'trello_member_id';
```

Esperado: 1 linha retornada.

- [ ] **Step 2.4: Commit**

```bash
git add telegram-agenda-bot/src/database/migrations/002_tasks_trello.sql
git commit -m "feat: migration 002 — tabela tasks e coluna trello_member_id em users"
```

---

## Task 3: Modelo `Task`

**Files:**
- Create: `src/models/task.py`

- [ ] **Step 3.1: Implementar dataclass Task**

```python
# src/models/task.py
from dataclasses import dataclass
from datetime import date
from typing import Optional


@dataclass
class Task:
    id: str
    titulo: str
    responsavel_id: str
    criado_por_id: str
    prazo: date
    status: str = "tarefas"           # tarefas | em_andamento | concluido
    descricao: Optional[str] = None
    trello_card_id: Optional[str] = None
    responsavel_nome: Optional[str] = None   # preenchido por join no service

    STATUS_LABELS = {
        "tarefas": "A Fazer",
        "em_andamento": "Em Andamento",
        "concluido": "Concluido",
    }

    def esta_atrasada(self) -> bool:
        """Retorna True se o prazo ja passou e a tarefa nao esta concluida."""
        return self.prazo < date.today() and self.status != "concluido"

    @property
    def status_label(self) -> str:
        return self.STATUS_LABELS.get(self.status, self.status)

    def __str__(self) -> str:
        icone = "✅" if self.status == "concluido" else ("⚡" if self.esta_atrasada() else "📌")
        return (
            f"{icone} *{self.titulo}*\n"
            f"   Responsavel: {self.responsavel_nome or self.responsavel_id}\n"
            f"   Prazo: {self.prazo.strftime('%d/%m/%Y')}\n"
            f"   Status: {self.status_label}"
        )
```

- [ ] **Step 3.2: Adicionar fixture ao conftest.py**

Abrir `tests/conftest.py` e acrescentar ao final:

```python
@pytest.fixture
def task_pendente():
    from src.models.task import Task
    from datetime import date, timedelta
    return Task(
        id="uuid-task-1",
        titulo="Revisar proposta comercial",
        responsavel_id="uuid-marcos",
        criado_por_id="uuid-bruno",
        prazo=date.today() + timedelta(days=3),
        responsavel_nome="Marcos",
    )

@pytest.fixture
def task_atrasada():
    from src.models.task import Task
    from datetime import date, timedelta
    return Task(
        id="uuid-task-2",
        titulo="Enviar relatorio financeiro",
        responsavel_id="uuid-ursula",
        criado_por_id="uuid-bruno",
        prazo=date.today() - timedelta(days=2),
        responsavel_nome="Ursula",
    )
```

- [ ] **Step 3.3: Commit**

```bash
git add telegram-agenda-bot/src/models/task.py telegram-agenda-bot/tests/conftest.py
git commit -m "feat: dataclass Task com logica de atraso e labels de status"
```

---

## Task 4: TrelloService — Wrapper py-trello

**Files:**
- Create: `src/services/trello_service.py`
- Create: `tests/test_trello_service.py`

- [ ] **Step 4.1: Escrever testes com mock do py-trello**

```python
# tests/test_trello_service.py
import pytest
from unittest.mock import MagicMock, patch
from datetime import date


@pytest.fixture
def mock_trello_client():
    """Mock do TrelloClient (trello.TrelloClient)."""
    with patch("src.services.trello_service.TrelloClient") as mock_cls:
        mock_instance = MagicMock()
        mock_cls.return_value = mock_instance
        # Simula board
        mock_board = MagicMock()
        mock_instance.get_board.return_value = mock_board
        yield mock_instance, mock_board


def test_criar_card_reuniao(mock_trello_client):
    mock_client, mock_board = mock_trello_client
    mock_list = MagicMock()
    mock_board.get_list.return_value = mock_list
    mock_card = MagicMock()
    mock_card.id = "trello-card-abc"
    mock_list.add_card.return_value = mock_card

    from src.services.trello_service import TrelloService
    card_id = TrelloService.criar_card_reuniao(
        titulo="Reuniao Semanal",
        data_hora="01/04/2026 10:00",
        participantes=["Bruno", "Marcos"],
        link="https://meet.google.com/xyz",
    )
    assert card_id == "trello-card-abc"
    mock_list.add_card.assert_called_once()
    call_kwargs = mock_list.add_card.call_args
    assert "Reuniao Semanal" in call_kwargs[0][0]


def test_criar_card_tarefa(mock_trello_client):
    mock_client, mock_board = mock_trello_client
    mock_list = MagicMock()
    mock_board.get_list.return_value = mock_list
    mock_card = MagicMock()
    mock_card.id = "trello-card-def"
    mock_list.add_card.return_value = mock_card

    from src.services.trello_service import TrelloService
    card_id = TrelloService.criar_card_tarefa(
        titulo="Revisar contrato",
        responsavel_nome="Marcos",
        prazo=date(2026, 4, 15),
        trello_member_id="member-marcos-123",
    )
    assert card_id == "trello-card-def"


def test_mover_card(mock_trello_client):
    mock_client, mock_board = mock_trello_client
    mock_card = MagicMock()
    mock_client.get_card.return_value = mock_card

    from src.services.trello_service import TrelloService
    TrelloService.mover_card("trello-card-abc", "lista-em-andamento-id")
    mock_card.change_list.assert_called_once_with("lista-em-andamento-id")


def test_obter_membro_por_username(mock_trello_client):
    mock_client, mock_board = mock_trello_client
    mock_member = MagicMock()
    mock_member.id = "member-id-999"
    mock_board.all_members.return_value = [mock_member]
    mock_member.username = "marcos_silva"

    from src.services.trello_service import TrelloService
    member_id = TrelloService.obter_membro_id("marcos_silva")
    assert member_id == "member-id-999"


def test_obter_membro_nao_encontrado(mock_trello_client):
    mock_client, mock_board = mock_trello_client
    mock_board.all_members.return_value = []

    from src.services.trello_service import TrelloService
    member_id = TrelloService.obter_membro_id("usuario_inexistente")
    assert member_id is None
```

- [ ] **Step 4.2: Rodar testes para confirmar falha**

```bash
cd telegram-agenda-bot
pytest tests/test_trello_service.py -v
```

Esperado: `FAIL — ImportError` (módulo ainda nao existe)

- [ ] **Step 4.3: Implementar trello_service.py**

```python
# src/services/trello_service.py
from __future__ import annotations

from datetime import date
from typing import Optional, List

from trello import TrelloClient

from src.bot.config import Config

_client: Optional[TrelloClient] = None


def _get_client() -> TrelloClient:
    global _client
    if _client is None:
        _client = TrelloClient(
            api_key=Config.TRELLO_API_KEY,
            token=Config.TRELLO_TOKEN,
        )
    return _client


class TrelloService:

    @staticmethod
    def _get_board():
        return _get_client().get_board(Config.TRELLO_BOARD_ID)

    # ------------------------------------------------------------------
    # Cards de Reunião
    # ------------------------------------------------------------------

    @staticmethod
    def criar_card_reuniao(
        titulo: str,
        data_hora: str,
        participantes: List[str],
        link: Optional[str] = None,
    ) -> Optional[str]:
        """
        Cria um card na lista 'Reunioes' do Trello.
        Retorna o ID do card criado ou None em caso de erro.
        """
        try:
            board = TrelloService._get_board()
            lista = board.get_list(Config.TRELLO_LIST_REUNIOES_ID)

            participantes_str = ", ".join(participantes) if participantes else "Nenhum"
            descricao = (
                f"**Data/Hora:** {data_hora}\n"
                f"**Participantes:** {participantes_str}\n"
            )
            if link:
                descricao += f"**Link:** {link}\n"

            nome_card = f"Reuniao: {titulo}"
            card = lista.add_card(nome_card, desc=descricao)
            return card.id
        except Exception as exc:
            import logging
            logging.getLogger(__name__).error("Erro ao criar card reuniao no Trello: %s", exc)
            return None

    # ------------------------------------------------------------------
    # Cards de Tarefa
    # ------------------------------------------------------------------

    @staticmethod
    def criar_card_tarefa(
        titulo: str,
        responsavel_nome: str,
        prazo: date,
        trello_member_id: Optional[str] = None,
    ) -> Optional[str]:
        """
        Cria um card na lista 'Tarefas' do Trello.
        Atribui o membro se trello_member_id for fornecido.
        Retorna o ID do card criado ou None em caso de erro.
        """
        try:
            board = TrelloService._get_board()
            lista = board.get_list(Config.TRELLO_LIST_TAREFAS_ID)

            descricao = f"**Responsavel:** {responsavel_nome}\n**Prazo:** {prazo.strftime('%d/%m/%Y')}"
            card = lista.add_card(titulo, desc=descricao, due=prazo.isoformat())

            if trello_member_id:
                card.add_member(trello_member_id)

            return card.id
        except Exception as exc:
            import logging
            logging.getLogger(__name__).error("Erro ao criar card tarefa no Trello: %s", exc)
            return None

    @staticmethod
    def mover_card(card_id: str, lista_destino_id: str) -> bool:
        """
        Move um card para outra lista.
        Retorna True em caso de sucesso.
        """
        try:
            client = _get_client()
            card = client.get_card(card_id)
            card.change_list(lista_destino_id)
            return True
        except Exception as exc:
            import logging
            logging.getLogger(__name__).error("Erro ao mover card %s: %s", card_id, exc)
            return False

    @staticmethod
    def obter_membro_id(username: str) -> Optional[str]:
        """
        Busca o ID de um membro do board pelo username do Trello.
        Retorna None se nao encontrado.
        """
        try:
            board = TrelloService._get_board()
            for membro in board.all_members():
                if membro.username == username:
                    return membro.id
            return None
        except Exception as exc:
            import logging
            logging.getLogger(__name__).error("Erro ao buscar membro Trello '%s': %s", username, exc)
            return None

    @staticmethod
    def listar_membros() -> List[dict]:
        """
        Retorna lista de {'id': ..., 'username': ..., 'full_name': ...} para todos os membros do board.
        Util para o fluxo de vinculacao usuario <-> membro Trello.
        """
        try:
            board = TrelloService._get_board()
            return [
                {"id": m.id, "username": m.username, "full_name": getattr(m, "full_name", m.username)}
                for m in board.all_members()
            ]
        except Exception as exc:
            import logging
            logging.getLogger(__name__).error("Erro ao listar membros Trello: %s", exc)
            return []
```

- [ ] **Step 4.4: Rodar testes**

```bash
pytest tests/test_trello_service.py -v
```

Esperado: 5 PASS

- [ ] **Step 4.5: Commit**

```bash
git add telegram-agenda-bot/src/services/trello_service.py telegram-agenda-bot/tests/test_trello_service.py
git commit -m "feat: TrelloService — criar cards de reuniao/tarefa, mover card, buscar membro"
```

---

## Task 5: Card Automático no Trello ao Agendar Reunião

> Esta task modifica o fluxo existente do Plano 2 (meeting service) para criar automaticamente um card no Trello.

**Files:**
- Modify: `src/services/meeting_service.py` (arquivo do Plano 2)

- [ ] **Step 5.1: Escrever teste de integração**

```python
# Adicionar ao arquivo tests/test_meeting_service.py (existente do Plano 2)
# Cole este bloco ao final do arquivo existente.

def test_agendar_reuniao_cria_card_trello(mock_supabase):
    """Ao agendar reuniao, deve chamar TrelloService.criar_card_reuniao."""
    from unittest.mock import patch
    from datetime import datetime, timezone

    mock_supabase.table.return_value.insert.return_value.execute.return_value.data = [{
        "id": "uuid-meeting-x",
        "titulo": "Alinhamento Comercial",
        "data_hora": "2026-04-10T14:00:00+00:00",
        "duracao_minutos": 60,
        "status": "agendada",
        "criado_por": "uuid-bruno",
        "trello_card_id": None,
    }]
    mock_supabase.table.return_value.update.return_value.eq.return_value.execute.return_value.data = [{}]

    with patch("src.services.meeting_service.TrelloService.criar_card_reuniao", return_value="card-xyz") as mock_trello:
        from src.services.meeting_service import MeetingService
        meeting = MeetingService.criar_reuniao(
            titulo="Alinhamento Comercial",
            data_hora=datetime(2026, 4, 10, 14, 0, tzinfo=timezone.utc),
            criado_por_id="uuid-bruno",
            participantes_ids=["uuid-bruno", "uuid-marcos"],
            participantes_nomes=["Bruno", "Marcos"],
        )
        mock_trello.assert_called_once()
        assert meeting.trello_card_id == "card-xyz"
```

- [ ] **Step 5.2: Rodar teste para confirmar falha**

```bash
pytest tests/test_meeting_service.py::test_agendar_reuniao_cria_card_trello -v
```

Esperado: FAIL

- [ ] **Step 5.3: Modificar meeting_service.py para chamar Trello**

Localizar o metodo `criar_reuniao` em `src/services/meeting_service.py` e modificar para incluir a criacao do card. Adicionar no topo do arquivo:

```python
from src.services.trello_service import TrelloService
```

Dentro do metodo `criar_reuniao`, apos inserir a reuniao no Supabase e obter o `meeting_id`, adicionar:

```python
# Criar card no Trello (falha silenciosa — nao bloqueia agendamento)
data_hora_formatada = data_hora.strftime("%d/%m/%Y %H:%M")
card_id = TrelloService.criar_card_reuniao(
    titulo=titulo,
    data_hora=data_hora_formatada,
    participantes=participantes_nomes,
    link=link,  # None se nao houver
)
if card_id:
    # Salvar o trello_card_id na reuniao
    client.table("meetings").update({"trello_card_id": card_id}).eq("id", meeting_id).execute()
    meeting.trello_card_id = card_id
```

> Parametros `participantes_nomes` e `link` devem ser adicionados a assinatura de `criar_reuniao` se ainda nao existirem. Use `participantes_nomes: List[str] = field(default_factory=list)` e `link: Optional[str] = None`.

- [ ] **Step 5.4: Rodar testes**

```bash
pytest tests/test_meeting_service.py -v
```

Esperado: todos PASS (incluindo os do Plano 2)

- [ ] **Step 5.5: Commit**

```bash
git add telegram-agenda-bot/src/services/meeting_service.py telegram-agenda-bot/tests/test_meeting_service.py
git commit -m "feat: criar card Trello automaticamente ao agendar reuniao"
```

---

## Task 6: TaskService — CRUD de Tarefas

**Files:**
- Create: `src/services/task_service.py`
- Create: `tests/test_task_service.py`

- [ ] **Step 6.1: Escrever testes**

```python
# tests/test_task_service.py
import pytest
from unittest.mock import MagicMock, patch
from datetime import date, timedelta


@pytest.fixture
def mock_supabase():
    with patch("src.services.task_service.get_client") as mock:
        yield mock.return_value


@pytest.fixture
def mock_trello():
    with patch("src.services.task_service.TrelloService") as mock:
        yield mock


def _row_tarefa(overrides=None):
    base = {
        "id": "uuid-task-1",
        "titulo": "Preparar proposta",
        "descricao": None,
        "responsavel_id": "uuid-marcos",
        "criado_por_id": "uuid-bruno",
        "prazo": (date.today() + timedelta(days=5)).isoformat(),
        "status": "tarefas",
        "trello_card_id": "card-abc",
        "responsavel_nome": "Marcos",
    }
    if overrides:
        base.update(overrides)
    return base


def test_criar_tarefa_salva_no_banco_e_trello(mock_supabase, mock_trello):
    mock_trello.criar_card_tarefa.return_value = "card-novo-123"
    mock_supabase.table.return_value.insert.return_value.execute.return_value.data = [_row_tarefa({"trello_card_id": "card-novo-123"})]
    mock_supabase.table.return_value.update.return_value.eq.return_value.execute.return_value.data = [{}]

    from src.services.task_service import TaskService
    task = TaskService.criar_tarefa(
        titulo="Preparar proposta",
        responsavel_id="uuid-marcos",
        responsavel_nome="Marcos",
        criado_por_id="uuid-bruno",
        prazo=date.today() + timedelta(days=5),
        trello_member_id="trello-member-marcos",
    )
    assert task is not None
    assert task.titulo == "Preparar proposta"
    mock_trello.criar_card_tarefa.assert_called_once()


def test_listar_tarefas_por_responsavel(mock_supabase, mock_trello):
    mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [
        _row_tarefa(),
        _row_tarefa({"id": "uuid-task-2", "titulo": "Outra tarefa"}),
    ]
    from src.services.task_service import TaskService
    tasks = TaskService.listar_por_responsavel("uuid-marcos")
    assert len(tasks) == 2
    assert all(t.responsavel_id == "uuid-marcos" for t in tasks)


def test_listar_todas_as_tarefas(mock_supabase, mock_trello):
    mock_supabase.table.return_value.select.return_value.execute.return_value.data = [
        _row_tarefa(),
        _row_tarefa({"id": "uuid-task-3", "responsavel_id": "uuid-ursula", "responsavel_nome": "Ursula"}),
    ]
    from src.services.task_service import TaskService
    tasks = TaskService.listar_todas()
    assert len(tasks) == 2


def test_atualizar_status_move_card_trello(mock_supabase, mock_trello):
    mock_trello.mover_card.return_value = True
    mock_supabase.table.return_value.update.return_value.eq.return_value.execute.return_value.data = [
        _row_tarefa({"status": "em_andamento"})
    ]
    # Simula busca do card_id atual
    mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [
        _row_tarefa()
    ]

    from src.services.task_service import TaskService
    ok = TaskService.atualizar_status("uuid-task-1", "em_andamento")
    assert ok is True
    mock_trello.mover_card.assert_called_once()


def test_listar_tarefas_atrasadas(mock_supabase, mock_trello):
    ontem = (date.today() - timedelta(days=1)).isoformat()
    mock_supabase.table.return_value.select.return_value.neq.return_value.lt.return_value.execute.return_value.data = [
        _row_tarefa({"prazo": ontem, "status": "tarefas"}),
    ]
    from src.services.task_service import TaskService
    atrasadas = TaskService.listar_atrasadas()
    assert len(atrasadas) == 1
    assert atrasadas[0].esta_atrasada()
```

- [ ] **Step 6.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_task_service.py -v
```

Esperado: `FAIL — ImportError`

- [ ] **Step 6.3: Implementar task_service.py**

```python
# src/services/task_service.py
from __future__ import annotations

import logging
from datetime import date
from typing import List, Optional

from src.bot.config import Config
from src.database.supabase_client import get_client
from src.models.task import Task
from src.services.trello_service import TrelloService

logger = logging.getLogger(__name__)

_SELECT_TASKS = (
    "id, titulo, descricao, responsavel_id, criado_por_id, "
    "prazo, status, trello_card_id, users!tasks_responsavel_id_fkey(nome)"
)


class TaskService:

    @staticmethod
    def _row_to_task(row: dict) -> Task:
        # O join retorna users como dict ou lista dependendo da versao do supabase-py
        responsavel_nome = None
        user_data = row.get("users")
        if isinstance(user_data, dict):
            responsavel_nome = user_data.get("nome")
        elif isinstance(user_data, list) and user_data:
            responsavel_nome = user_data[0].get("nome")

        prazo_raw = row["prazo"]
        if isinstance(prazo_raw, str):
            prazo = date.fromisoformat(prazo_raw)
        else:
            prazo = prazo_raw

        return Task(
            id=row["id"],
            titulo=row["titulo"],
            descricao=row.get("descricao"),
            responsavel_id=row["responsavel_id"],
            criado_por_id=row["criado_por_id"],
            prazo=prazo,
            status=row.get("status", "tarefas"),
            trello_card_id=row.get("trello_card_id"),
            responsavel_nome=responsavel_nome,
        )

    @staticmethod
    def criar_tarefa(
        titulo: str,
        responsavel_id: str,
        responsavel_nome: str,
        criado_por_id: str,
        prazo: date,
        descricao: Optional[str] = None,
        trello_member_id: Optional[str] = None,
    ) -> Optional[Task]:
        """Cria tarefa no Supabase e card correspondente no Trello."""
        client = get_client()

        payload = {
            "titulo": titulo,
            "descricao": descricao,
            "responsavel_id": responsavel_id,
            "criado_por_id": criado_por_id,
            "prazo": prazo.isoformat(),
            "status": "tarefas",
        }

        result = client.table("tasks").insert(payload).execute()
        if not result.data:
            logger.error("Falha ao inserir tarefa no Supabase")
            return None

        task = TaskService._row_to_task(result.data[0])
        task.responsavel_nome = responsavel_nome

        # Criar card no Trello (falha silenciosa)
        card_id = TrelloService.criar_card_tarefa(
            titulo=titulo,
            responsavel_nome=responsavel_nome,
            prazo=prazo,
            trello_member_id=trello_member_id,
        )
        if card_id:
            client.table("tasks").update({"trello_card_id": card_id}).eq("id", task.id).execute()
            task.trello_card_id = card_id

        return task

    @staticmethod
    def listar_por_responsavel(responsavel_id: str) -> List[Task]:
        client = get_client()
        result = (
            client.table("tasks")
            .select(_SELECT_TASKS)
            .eq("responsavel_id", responsavel_id)
            .execute()
        )
        return [TaskService._row_to_task(row) for row in result.data]

    @staticmethod
    def listar_todas() -> List[Task]:
        client = get_client()
        result = client.table("tasks").select(_SELECT_TASKS).execute()
        return [TaskService._row_to_task(row) for row in result.data]

    @staticmethod
    def listar_atrasadas() -> List[Task]:
        """Retorna tarefas nao concluidas com prazo anterior a hoje."""
        client = get_client()
        hoje = date.today().isoformat()
        result = (
            client.table("tasks")
            .select(_SELECT_TASKS)
            .neq("status", "concluido")
            .lt("prazo", hoje)
            .execute()
        )
        return [TaskService._row_to_task(row) for row in result.data]

    @staticmethod
    def atualizar_status(task_id: str, novo_status: str) -> bool:
        """
        Atualiza o status da tarefa no banco e move o card no Trello.
        novo_status: 'tarefas' | 'em_andamento' | 'concluido'
        """
        client = get_client()

        # Buscar card_id atual
        busca = client.table("tasks").select("trello_card_id").eq("id", task_id).execute()
        trello_card_id = None
        if busca.data:
            trello_card_id = busca.data[0].get("trello_card_id")

        # Atualizar banco
        result = client.table("tasks").update({"status": novo_status}).eq("id", task_id).execute()
        if not result.data:
            return False

        # Mover card no Trello (falha silenciosa)
        if trello_card_id:
            try:
                lista_destino_id = Config.get_list_id(novo_status)
                TrelloService.mover_card(trello_card_id, lista_destino_id)
            except ValueError as exc:
                logger.warning("Status '%s' nao mapeado para lista Trello: %s", novo_status, exc)

        return True

    @staticmethod
    def get_by_id(task_id: str) -> Optional[Task]:
        client = get_client()
        result = client.table("tasks").select(_SELECT_TASKS).eq("id", task_id).execute()
        if result.data:
            return TaskService._row_to_task(result.data[0])
        return None
```

- [ ] **Step 6.4: Rodar testes**

```bash
pytest tests/test_task_service.py -v
```

Esperado: 5 PASS

- [ ] **Step 6.5: Commit**

```bash
git add telegram-agenda-bot/src/services/task_service.py telegram-agenda-bot/tests/test_task_service.py
git commit -m "feat: TaskService — CRUD tarefas com sync Trello e listagem por status/responsavel"
```

---

## Task 7: Teclados para Tarefas

**Files:**
- Modify: `src/bot/keyboards.py`

- [ ] **Step 7.1: Adicionar funcoes de teclado para tarefas**

Abrir `src/bot/keyboards.py` e adicionar ao final:

```python
# --- Teclados de Tarefas (Plano 3) ---

def selecionar_responsavel(users: List[User]) -> InlineKeyboardMarkup:
    """Teclado inline para escolher o responsavel de uma nova tarefa."""
    keyboard = [
        [InlineKeyboardButton(u.nome, callback_data=f"task_resp_{u.id}_{u.nome}")]
        for u in users
    ]
    return InlineKeyboardMarkup(keyboard)


def selecionar_status_tarefa() -> InlineKeyboardMarkup:
    """Teclado inline para escolher o novo status de uma tarefa."""
    keyboard = [
        [InlineKeyboardButton("A Fazer", callback_data="status_tarefas")],
        [InlineKeyboardButton("Em Andamento", callback_data="status_em_andamento")],
        [InlineKeyboardButton("Concluido", callback_data="status_concluido")],
    ]
    return InlineKeyboardMarkup(keyboard)


def selecionar_tarefa_para_atualizar(tasks) -> InlineKeyboardMarkup:
    """
    Teclado inline listando as tarefas do usuario para ele escolher qual atualizar.
    tasks: List[Task]
    """
    keyboard = [
        [InlineKeyboardButton(
            f"{t.titulo} ({t.status_label})",
            callback_data=f"upd_task_{t.id}"
        )]
        for t in tasks
    ]
    if not keyboard:
        keyboard = [[InlineKeyboardButton("Nenhuma tarefa encontrada", callback_data="noop")]]
    return InlineKeyboardMarkup(keyboard)


def confirmar_tarefa(titulo: str, responsavel: str, prazo: str) -> InlineKeyboardMarkup:
    """Teclado de confirmacao antes de criar a tarefa."""
    keyboard = [
        [
            InlineKeyboardButton("Confirmar", callback_data="task_confirm"),
            InlineKeyboardButton("Cancelar", callback_data="task_cancel"),
        ]
    ]
    return InlineKeyboardMarkup(keyboard)
```

- [ ] **Step 7.2: Commit**

```bash
git add telegram-agenda-bot/src/bot/keyboards.py
git commit -m "feat: teclados inline para selecionar responsavel, status e tarefa"
```

---

## Task 8: Handler de Tarefas — Criacao e Listagem

**Files:**
- Create: `src/bot/handlers/task.py`
- Create: `tests/test_task_handler.py`

- [ ] **Step 8.1: Escrever testes**

```python
# tests/test_task_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from datetime import date, timedelta


@pytest.fixture
def update_message():
    upd = MagicMock()
    upd.effective_chat.id = 111111
    upd.message.reply_text = AsyncMock()
    upd.message.text = ""
    return upd


@pytest.fixture
def update_callback():
    upd = MagicMock()
    upd.effective_chat.id = 111111
    upd.callback_query.answer = AsyncMock()
    upd.callback_query.edit_message_text = AsyncMock()
    upd.callback_query.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def context():
    ctx = MagicMock()
    ctx.user_data = {}
    return ctx


@pytest.fixture
def mock_usuario_bruno():
    u = MagicMock()
    u.id = "uuid-bruno"
    u.nome = "Bruno"
    u.cargo = "diretor"
    u.is_diretor = True
    return u


async def test_cmd_nova_tarefa_solicita_titulo(update_message, context, mock_usuario_bruno):
    with patch("src.bot.handlers.task.UserService.get_by_chat_id", return_value=mock_usuario_bruno):
        from src.bot.handlers.task import cmd_nova_tarefa
        resultado = await cmd_nova_tarefa(update_message, context)
        update_message.message.reply_text.assert_called_once()
        call_text = update_message.message.reply_text.call_args[0][0]
        assert "titulo" in call_text.lower() or "tarefa" in call_text.lower()
        assert resultado is not None   # retorna estado do ConversationHandler


async def test_cmd_tarefas_lista_minhas_tarefas(update_message, context, mock_usuario_bruno):
    from src.models.task import Task
    mock_tasks = [
        Task(
            id="t1",
            titulo="Revisar contrato",
            responsavel_id="uuid-bruno",
            criado_por_id="uuid-bruno",
            prazo=date.today() + timedelta(days=2),
            responsavel_nome="Bruno",
        )
    ]
    with patch("src.bot.handlers.task.UserService.get_by_chat_id", return_value=mock_usuario_bruno):
        with patch("src.bot.handlers.task.TaskService.listar_por_responsavel", return_value=mock_tasks):
            from src.bot.handlers.task import cmd_tarefas
            await cmd_tarefas(update_message, context)
            update_message.message.reply_text.assert_called_once()
            call_text = update_message.message.reply_text.call_args[0][0]
            assert "Revisar contrato" in call_text


async def test_cmd_tarefas_sem_tarefas(update_message, context, mock_usuario_bruno):
    with patch("src.bot.handlers.task.UserService.get_by_chat_id", return_value=mock_usuario_bruno):
        with patch("src.bot.handlers.task.TaskService.listar_por_responsavel", return_value=[]):
            from src.bot.handlers.task import cmd_tarefas
            await cmd_tarefas(update_message, context)
            call_text = update_message.message.reply_text.call_args[0][0]
            assert "nenhuma" in call_text.lower() or "sem tarefas" in call_text.lower()


async def test_receber_titulo_salva_no_context(update_message, context, mock_usuario_bruno):
    update_message.message.text = "Preparar relatorio mensal"
    with patch("src.bot.handlers.task.UserService.get_by_chat_id", return_value=mock_usuario_bruno):
        from src.bot.handlers.task import receber_titulo
        with patch("src.bot.handlers.task.UserService.get_all_active", return_value=[mock_usuario_bruno]):
            resultado = await receber_titulo(update_message, context)
            assert context.user_data.get("task_titulo") == "Preparar relatorio mensal"
            assert resultado is not None
```

- [ ] **Step 8.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_task_handler.py -v
```

Esperado: FAIL — ImportError

- [ ] **Step 8.3: Implementar task.py**

```python
# src/bot/handlers/task.py
"""
Handler de Tarefas — fluxo ConversationHandler para criacao e listagem.

Estados do fluxo /nova_tarefa:
  TITULO -> RESPONSAVEL -> PRAZO -> CONFIRMAR
"""
import logging
from datetime import date

from telegram import Update
from telegram.ext import (
    ContextTypes,
    ConversationHandler,
    CommandHandler,
    MessageHandler,
    CallbackQueryHandler,
    filters,
)

from src.services.user_service import UserService
from src.services.task_service import TaskService
from src.bot.keyboards import (
    selecionar_responsavel,
    selecionar_tarefa_para_atualizar,
    selecionar_status_tarefa,
    confirmar_tarefa,
)

logger = logging.getLogger(__name__)

# Estados do ConversationHandler
TITULO, RESPONSAVEL, PRAZO, CONFIRMAR = range(4)


# ---------------------------------------------------------------------------
# /nova_tarefa — Step 1: solicitar titulo
# ---------------------------------------------------------------------------

async def cmd_nova_tarefa(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    chat_id = update.effective_chat.id
    usuario = UserService.get_by_chat_id(chat_id)

    if not usuario:
        await update.message.reply_text(
            "Voce nao esta cadastrado. Use /start primeiro."
        )
        return ConversationHandler.END

    context.user_data["task_criador_id"] = usuario.id
    await update.message.reply_text(
        "Nova tarefa — Passo 1/3\n\n"
        "Qual e o *titulo* da tarefa?",
        parse_mode="Markdown",
    )
    return TITULO


# ---------------------------------------------------------------------------
# Step 2: receber titulo, solicitar responsavel
# ---------------------------------------------------------------------------

async def receber_titulo(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    titulo = update.message.text.strip()
    if not titulo:
        await update.message.reply_text("O titulo nao pode estar vazio. Tente novamente:")
        return TITULO

    context.user_data["task_titulo"] = titulo

    users = UserService.get_all_active()
    await update.message.reply_text(
        f"Nova tarefa — Passo 2/3\n\n"
        f"*Titulo:* {titulo}\n\n"
        "Quem e o *responsavel*?",
        parse_mode="Markdown",
        reply_markup=selecionar_responsavel(users),
    )
    return RESPONSAVEL


# ---------------------------------------------------------------------------
# Step 3: receber responsavel (callback), solicitar prazo
# ---------------------------------------------------------------------------

async def receber_responsavel(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()

    # callback_data: "task_resp_{user_id}_{user_nome}"
    partes = query.data.split("_", 3)   # ["task", "resp", user_id, user_nome]
    if len(partes) < 4:
        await query.edit_message_text("Selecao invalida. Use /nova_tarefa para recomecar.")
        return ConversationHandler.END

    context.user_data["task_responsavel_id"] = partes[2]
    context.user_data["task_responsavel_nome"] = partes[3]

    await query.edit_message_text(
        f"Nova tarefa — Passo 3/3\n\n"
        f"*Titulo:* {context.user_data['task_titulo']}\n"
        f"*Responsavel:* {partes[3]}\n\n"
        "Qual e o *prazo*? (formato: DD/MM/AAAA)",
        parse_mode="Markdown",
    )
    return PRAZO


# ---------------------------------------------------------------------------
# Step 4: receber prazo, mostrar confirmacao
# ---------------------------------------------------------------------------

async def receber_prazo(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    texto = update.message.text.strip()
    try:
        dia, mes, ano = texto.split("/")
        prazo = date(int(ano), int(mes), int(dia))
    except (ValueError, TypeError):
        await update.message.reply_text(
            "Data invalida. Use o formato DD/MM/AAAA. Tente novamente:"
        )
        return PRAZO

    if prazo < date.today():
        await update.message.reply_text(
            "O prazo nao pode ser no passado. Informe uma data futura:"
        )
        return PRAZO

    context.user_data["task_prazo"] = prazo

    titulo = context.user_data["task_titulo"]
    responsavel = context.user_data["task_responsavel_nome"]
    prazo_str = prazo.strftime("%d/%m/%Y")

    await update.message.reply_text(
        "Confirmar criacao da tarefa?\n\n"
        f"*Titulo:* {titulo}\n"
        f"*Responsavel:* {responsavel}\n"
        f"*Prazo:* {prazo_str}",
        parse_mode="Markdown",
        reply_markup=confirmar_tarefa(titulo, responsavel, prazo_str),
    )
    return CONFIRMAR


# ---------------------------------------------------------------------------
# Step 5: confirmar ou cancelar
# ---------------------------------------------------------------------------

async def confirmar_criacao(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()

    if query.data == "task_cancel":
        await query.edit_message_text("Criacao de tarefa cancelada.")
        context.user_data.clear()
        return ConversationHandler.END

    # Buscar trello_member_id do responsavel (opcional — nao bloqueia)
    from src.database.supabase_client import get_client
    responsavel_id = context.user_data["task_responsavel_id"]
    db_result = get_client().table("users").select("trello_member_id").eq("id", responsavel_id).execute()
    trello_member_id = None
    if db_result.data:
        trello_member_id = db_result.data[0].get("trello_member_id")

    task = TaskService.criar_tarefa(
        titulo=context.user_data["task_titulo"],
        responsavel_id=responsavel_id,
        responsavel_nome=context.user_data["task_responsavel_nome"],
        criado_por_id=context.user_data["task_criador_id"],
        prazo=context.user_data["task_prazo"],
        trello_member_id=trello_member_id,
    )

    if task:
        trello_info = f"\nCard Trello criado: {task.trello_card_id}" if task.trello_card_id else ""
        await query.edit_message_text(
            f"Tarefa criada com sucesso!\n\n{task}{trello_info}",
            parse_mode="Markdown",
        )
    else:
        await query.edit_message_text(
            "Erro ao criar tarefa. Tente novamente."
        )

    context.user_data.clear()
    return ConversationHandler.END


async def cancelar_fluxo(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    await update.message.reply_text("Criacao de tarefa cancelada.")
    context.user_data.clear()
    return ConversationHandler.END


# ---------------------------------------------------------------------------
# /tarefas — listar tarefas do usuario logado
# ---------------------------------------------------------------------------

async def cmd_tarefas(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    usuario = UserService.get_by_chat_id(chat_id)

    if not usuario:
        await update.message.reply_text("Use /start primeiro.")
        return

    tasks = TaskService.listar_por_responsavel(usuario.id)

    if not tasks:
        await update.message.reply_text(
            "Voce nao tem tarefas atribuidas no momento."
        )
        return

    linhas = [f"Suas tarefas ({len(tasks)}):"]
    for t in tasks:
        linhas.append(str(t))

    await update.message.reply_text(
        "\n\n".join(linhas),
        parse_mode="Markdown",
    )


# ---------------------------------------------------------------------------
# /status — atualizar status de uma tarefa
# ---------------------------------------------------------------------------

async def cmd_status(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    usuario = UserService.get_by_chat_id(chat_id)

    if not usuario:
        await update.message.reply_text("Use /start primeiro.")
        return

    tasks = TaskService.listar_por_responsavel(usuario.id)
    nao_concluidas = [t for t in tasks if t.status != "concluido"]

    if not nao_concluidas:
        await update.message.reply_text(
            "Voce nao tem tarefas pendentes para atualizar."
        )
        return

    context.user_data["tasks_disponiveis"] = {t.id: t for t in nao_concluidas}

    await update.message.reply_text(
        "Qual tarefa deseja atualizar?",
        reply_markup=selecionar_tarefa_para_atualizar(nao_concluidas),
    )


async def callback_selecionar_tarefa(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    task_id = query.data.replace("upd_task_", "")
    context.user_data["task_id_atualizar"] = task_id

    task = TaskService.get_by_id(task_id)
    if not task:
        await query.edit_message_text("Tarefa nao encontrada.")
        return

    await query.edit_message_text(
        f"Tarefa: *{task.titulo}*\nStatus atual: {task.status_label}\n\nNovo status:",
        parse_mode="Markdown",
        reply_markup=selecionar_status_tarefa(),
    )


async def callback_atualizar_status(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    novo_status = query.data.replace("status_", "")
    task_id = context.user_data.get("task_id_atualizar")

    if not task_id:
        await query.edit_message_text("Sessao expirada. Use /status novamente.")
        return

    task = TaskService.get_by_id(task_id)
    ok = TaskService.atualizar_status(task_id, novo_status)

    if ok:
        status_labels = {"tarefas": "A Fazer", "em_andamento": "Em Andamento", "concluido": "Concluido"}
        label = status_labels.get(novo_status, novo_status)
        titulo = task.titulo if task else task_id
        await query.edit_message_text(
            f"Status da tarefa *{titulo}* atualizado para: *{label}*",
            parse_mode="Markdown",
        )
    else:
        await query.edit_message_text("Erro ao atualizar status. Tente novamente.")

    context.user_data.pop("task_id_atualizar", None)


# ---------------------------------------------------------------------------
# ConversationHandler exportavel para main.py
# ---------------------------------------------------------------------------

def build_nova_tarefa_conversation() -> ConversationHandler:
    return ConversationHandler(
        entry_points=[CommandHandler("nova_tarefa", cmd_nova_tarefa)],
        states={
            TITULO: [MessageHandler(filters.TEXT & ~filters.COMMAND, receber_titulo)],
            RESPONSAVEL: [CallbackQueryHandler(receber_responsavel, pattern=r"^task_resp_")],
            PRAZO: [MessageHandler(filters.TEXT & ~filters.COMMAND, receber_prazo)],
            CONFIRMAR: [CallbackQueryHandler(confirmar_criacao, pattern=r"^task_(confirm|cancel)$")],
        },
        fallbacks=[CommandHandler("cancelar_tarefa", cancelar_fluxo)],
        allow_reentry=True,
    )
```

- [ ] **Step 8.4: Rodar testes**

```bash
pytest tests/test_task_handler.py -v
```

Esperado: 4 PASS

- [ ] **Step 8.5: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/task.py telegram-agenda-bot/tests/test_task_handler.py
git commit -m "feat: handler de tarefas — /nova_tarefa (fluxo 4 passos), /tarefas, /status"
```

---

## Task 9: Handler Admin — Dashboard para Bruno

**Files:**
- Create: `src/bot/handlers/admin.py`
- Create: `tests/test_admin_handler.py`

- [ ] **Step 9.1: Escrever testes**

```python
# tests/test_admin_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from datetime import date, timedelta
from src.models.task import Task


def _make_task(titulo, responsavel_nome, status="tarefas", dias_prazo=3):
    return Task(
        id=f"id-{titulo[:4]}",
        titulo=titulo,
        responsavel_id="uuid-x",
        criado_por_id="uuid-bruno",
        prazo=date.today() + timedelta(days=dias_prazo),
        status=status,
        responsavel_nome=responsavel_nome,
    )


@pytest.fixture
def update_message():
    upd = MagicMock()
    upd.effective_chat.id = 111111
    upd.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def context():
    return MagicMock()


@pytest.fixture
def mock_diretor():
    u = MagicMock()
    u.id = "uuid-bruno"
    u.nome = "Bruno"
    u.cargo = "diretor"
    u.is_diretor = True
    return u


@pytest.fixture
def mock_nao_diretor():
    u = MagicMock()
    u.id = "uuid-marcos"
    u.nome = "Marcos"
    u.cargo = "comercial"
    u.is_diretor = False
    return u


async def test_dashboard_bloqueado_para_nao_diretor(update_message, context, mock_nao_diretor):
    with patch("src.bot.handlers.admin.UserService.get_by_chat_id", return_value=mock_nao_diretor):
        from src.bot.handlers.admin import cmd_dashboard
        await cmd_dashboard(update_message, context)
        call_text = update_message.message.reply_text.call_args[0][0]
        assert "permissao" in call_text.lower() or "acesso" in call_text.lower()


async def test_dashboard_exibe_todas_as_tarefas(update_message, context, mock_diretor):
    mock_tasks = [
        _make_task("Proposta", "Marcos", status="tarefas"),
        _make_task("Relatorio", "Ursula", status="em_andamento"),
        _make_task("Vistoria", "Andre", status="concluido"),
    ]
    with patch("src.bot.handlers.admin.UserService.get_by_chat_id", return_value=mock_diretor):
        with patch("src.bot.handlers.admin.TaskService.listar_todas", return_value=mock_tasks):
            from src.bot.handlers.admin import cmd_dashboard
            await cmd_dashboard(update_message, context)
            call_text = update_message.message.reply_text.call_args[0][0]
            assert "Proposta" in call_text
            assert "Relatorio" in call_text
            assert "Vistoria" in call_text


async def test_dashboard_sem_tarefas(update_message, context, mock_diretor):
    with patch("src.bot.handlers.admin.UserService.get_by_chat_id", return_value=mock_diretor):
        with patch("src.bot.handlers.admin.TaskService.listar_todas", return_value=[]):
            from src.bot.handlers.admin import cmd_dashboard
            await cmd_dashboard(update_message, context)
            call_text = update_message.message.reply_text.call_args[0][0]
            assert "nenhuma" in call_text.lower() or "sem tarefas" in call_text.lower()


async def test_dashboard_agrupa_por_pessoa(update_message, context, mock_diretor):
    mock_tasks = [
        _make_task("Tarefa A", "Marcos"),
        _make_task("Tarefa B", "Marcos"),
        _make_task("Tarefa C", "Ursula"),
    ]
    with patch("src.bot.handlers.admin.UserService.get_by_chat_id", return_value=mock_diretor):
        with patch("src.bot.handlers.admin.TaskService.listar_todas", return_value=mock_tasks):
            from src.bot.handlers.admin import cmd_dashboard
            await cmd_dashboard(update_message, context)
            call_text = update_message.message.reply_text.call_args[0][0]
            assert "Marcos" in call_text
            assert "Ursula" in call_text
```

- [ ] **Step 9.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_admin_handler.py -v
```

Esperado: FAIL — ImportError

- [ ] **Step 9.3: Implementar admin.py**

```python
# src/bot/handlers/admin.py
"""
Comandos exclusivos do Diretor (Bruno).

/dashboard  — visao geral de todas as tarefas (agrupadas por pessoa e por status)
"""
import logging
from collections import defaultdict

from telegram import Update
from telegram.ext import ContextTypes

from src.services.user_service import UserService
from src.services.task_service import TaskService

logger = logging.getLogger(__name__)


async def cmd_dashboard(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    usuario = UserService.get_by_chat_id(chat_id)

    if not usuario or not usuario.is_diretor:
        await update.message.reply_text(
            "Acesso restrito. Este comando e apenas para o Diretor."
        )
        return

    tasks = TaskService.listar_todas()

    if not tasks:
        await update.message.reply_text(
            "Nenhuma tarefa cadastrada no momento."
        )
        return

    # Agrupar por responsavel
    por_pessoa: dict[str, list] = defaultdict(list)
    for t in tasks:
        nome = t.responsavel_nome or t.responsavel_id
        por_pessoa[nome].append(t)

    # Contagem por status
    total = len(tasks)
    a_fazer = sum(1 for t in tasks if t.status == "tarefas")
    em_andamento = sum(1 for t in tasks if t.status == "em_andamento")
    concluidas = sum(1 for t in tasks if t.status == "concluido")
    atrasadas = sum(1 for t in tasks if t.esta_atrasada())

    linhas = [
        "DASHBOARD DE TAREFAS",
        f"Total: {total}  |  A Fazer: {a_fazer}  |  Em Andamento: {em_andamento}  "
        f"|  Concluidas: {concluidas}  |  Atrasadas: {atrasadas}",
        "",
    ]

    for pessoa, lista_tasks in sorted(por_pessoa.items()):
        linhas.append(f"--- {pessoa} ({len(lista_tasks)}) ---")
        for t in lista_tasks:
            linhas.append(str(t))
        linhas.append("")

    await update.message.reply_text(
        "\n".join(linhas),
        parse_mode="Markdown",
    )
```

- [ ] **Step 9.4: Rodar testes**

```bash
pytest tests/test_admin_handler.py -v
```

Esperado: 4 PASS

- [ ] **Step 9.5: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/admin.py telegram-agenda-bot/tests/test_admin_handler.py
git commit -m "feat: handler admin — /dashboard com visao geral por pessoa e por status"
```

---

## Task 10: Alerta de Tarefas Atrasadas (APScheduler)

**Files:**
- Modify: `src/bot/main.py`

- [ ] **Step 10.1: Escrever teste do job de alertas**

Adicionar ao final de `tests/test_admin_handler.py`:

```python
async def test_alerta_tarefas_atrasadas_envia_mensagem_ao_diretor():
    """O job scheduler deve enviar mensagem ao chat do Bruno quando ha tarefas atrasadas."""
    from unittest.mock import AsyncMock, patch, MagicMock

    mock_bot = MagicMock()
    mock_bot.send_message = AsyncMock()

    task_atrasada = _make_task("Relatorio pendente", "Ursula", status="tarefas", dias_prazo=-1)

    mock_app = MagicMock()
    mock_app.bot = mock_bot

    with patch("src.bot.main.TaskService.listar_atrasadas", return_value=[task_atrasada]):
        with patch("src.bot.main.UserService.get_all_active") as mock_users:
            mock_diretor = MagicMock()
            mock_diretor.is_diretor = True
            mock_diretor.chat_id = 111111
            mock_users.return_value = [mock_diretor]

            from src.bot.main import job_alertar_tarefas_atrasadas
            await job_alertar_tarefas_atrasadas(mock_app)

            mock_bot.send_message.assert_called_once()
            call_kwargs = mock_bot.send_message.call_args[1]
            assert call_kwargs["chat_id"] == 111111
            assert "Relatorio pendente" in call_kwargs["text"]
```

- [ ] **Step 10.2: Rodar teste para confirmar falha**

```bash
pytest tests/test_admin_handler.py::test_alerta_tarefas_atrasadas_envia_mensagem_ao_diretor -v
```

Esperado: FAIL

- [ ] **Step 10.3: Modificar main.py para adicionar scheduler e novos handlers**

```python
# src/bot/main.py
import logging
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
)
from src.bot.config import Config
from src.bot.handlers.start import start_command, button_select_user, help_command
from src.bot.handlers.task import (
    build_nova_tarefa_conversation,
    cmd_tarefas,
    cmd_status,
    callback_selecionar_tarefa,
    callback_atualizar_status,
)
from src.bot.handlers.admin import cmd_dashboard
from src.services.task_service import TaskService
from src.services.user_service import UserService

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO,
)


async def job_alertar_tarefas_atrasadas(app: Application) -> None:
    """
    Job diario: verifica tarefas atrasadas e notifica o Diretor via Telegram.
    Executado pelo APScheduler — deve ser async para compatibilidade com asyncio.
    """
    atrasadas = TaskService.listar_atrasadas()
    if not atrasadas:
        return

    usuarios = UserService.get_all_active()
    diretor = next((u for u in usuarios if u.is_diretor and u.chat_id), None)
    if not diretor:
        return

    linhas = [f"Tarefas atrasadas ({len(atrasadas)}):"]
    for t in atrasadas:
        linhas.append(str(t))

    await app.bot.send_message(
        chat_id=diretor.chat_id,
        text="\n\n".join(linhas),
        parse_mode="Markdown",
    )


def main():
    Config.validate()

    app = Application.builder().token(Config.TELEGRAM_TOKEN).build()

    # --- Handlers de comando ---
    app.add_handler(CommandHandler("start", start_command))
    app.add_handler(CommandHandler("help", help_command))
    app.add_handler(CommandHandler("tarefas", cmd_tarefas))
    app.add_handler(CommandHandler("status", cmd_status))
    app.add_handler(CommandHandler("dashboard", cmd_dashboard))

    # --- ConversationHandler para criacao de tarefa ---
    app.add_handler(build_nova_tarefa_conversation())

    # --- Callbacks ---
    app.add_handler(CallbackQueryHandler(button_select_user, pattern=r"^select_user_"))
    app.add_handler(CallbackQueryHandler(callback_selecionar_tarefa, pattern=r"^upd_task_"))
    app.add_handler(CallbackQueryHandler(callback_atualizar_status, pattern=r"^status_"))

    # --- Scheduler: alerta diario de tarefas atrasadas ---
    scheduler = AsyncIOScheduler()
    scheduler.add_job(
        job_alertar_tarefas_atrasadas,
        trigger="cron",
        hour=8,
        minute=0,
        args=[app],
        id="alerta_tarefas_atrasadas",
        replace_existing=True,
    )
    scheduler.start()

    print("Bot iniciado! Aguardando mensagens...")
    app.run_polling()


if __name__ == "__main__":
    main()
```

- [ ] **Step 10.4: Rodar teste**

```bash
pytest tests/test_admin_handler.py -v
```

Esperado: todos PASS (incluindo o novo)

- [ ] **Step 10.5: Commit**

```bash
git add telegram-agenda-bot/src/bot/main.py
git commit -m "feat: job APScheduler para alerta diario de tarefas atrasadas ao Diretor"
```

---

## Task 11: Vincular Membros do Trello aos Usuários (Comando Admin)

**Files:**
- Modify: `src/bot/handlers/admin.py`

- [ ] **Step 11.1: Escrever teste**

Adicionar ao final de `tests/test_admin_handler.py`:

```python
async def test_cmd_vincular_trello_lista_membros(update_message, context, mock_diretor):
    mock_membros = [
        {"id": "m1", "username": "bruno_trello", "full_name": "Bruno"},
        {"id": "m2", "username": "marcos_trello", "full_name": "Marcos"},
    ]
    with patch("src.bot.handlers.admin.UserService.get_by_chat_id", return_value=mock_diretor):
        with patch("src.bot.handlers.admin.TrelloService.listar_membros", return_value=mock_membros):
            from src.bot.handlers.admin import cmd_vincular_trello
            await cmd_vincular_trello(update_message, context)
            call_text = update_message.message.reply_text.call_args[0][0]
            assert "bruno_trello" in call_text
            assert "marcos_trello" in call_text
```

- [ ] **Step 11.2: Rodar teste para confirmar falha**

```bash
pytest tests/test_admin_handler.py::test_cmd_vincular_trello_lista_membros -v
```

Esperado: FAIL

- [ ] **Step 11.3: Adicionar cmd_vincular_trello ao admin.py**

Abrir `src/bot/handlers/admin.py` e adicionar ao final:

```python
from src.services.trello_service import TrelloService
from src.database.supabase_client import get_client


async def cmd_vincular_trello(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    /vincular_trello — Exibe membros do board para o Diretor vincular
    cada usuario do banco ao respectivo membro Trello.

    Uso: /vincular_trello {nome_usuario} {username_trello}
    Ex.: /vincular_trello Marcos marcos_silva
    """
    chat_id = update.effective_chat.id
    usuario = UserService.get_by_chat_id(chat_id)

    if not usuario or not usuario.is_diretor:
        await update.message.reply_text("Acesso restrito ao Diretor.")
        return

    args = context.args  # lista de palavras apos o comando

    if not args or len(args) < 2:
        # Sem argumentos: listar membros do Trello para referencia
        membros = TrelloService.listar_membros()
        if not membros:
            await update.message.reply_text(
                "Nao foi possivel obter membros do Trello. Verifique as credenciais."
            )
            return

        linhas = ["Membros do Board Trello:", ""]
        for m in membros:
            linhas.append(f"Username: {m['username']}  |  Nome: {m['full_name']}")
        linhas.append("")
        linhas.append(
            "Para vincular, use:\n/vincular_trello {NomeUsuario} {username_trello}\n"
            "Ex.: /vincular_trello Marcos marcos_silva"
        )
        await update.message.reply_text("\n".join(linhas))
        return

    # Com argumentos: vincular
    nome_usuario = args[0]
    username_trello = args[1]

    member_id = TrelloService.obter_membro_id(username_trello)
    if not member_id:
        await update.message.reply_text(
            f"Membro '{username_trello}' nao encontrado no Trello. "
            "Use /vincular_trello sem argumentos para ver os disponiveis."
        )
        return

    client = get_client()
    result = (
        client.table("users")
        .update({"trello_member_id": member_id})
        .ilike("nome", f"%{nome_usuario}%")
        .execute()
    )

    if result.data:
        await update.message.reply_text(
            f"Usuario '{nome_usuario}' vinculado ao membro Trello '{username_trello}' com sucesso."
        )
    else:
        await update.message.reply_text(
            f"Usuario '{nome_usuario}' nao encontrado no banco. Verifique o nome exato."
        )
```

- [ ] **Step 11.4: Registrar o novo comando no main.py**

Abrir `src/bot/main.py` e adicionar dentro de `main()`, apos os outros `CommandHandler`:

```python
from src.bot.handlers.admin import cmd_dashboard, cmd_vincular_trello

# Adicionar junto aos demais CommandHandlers:
app.add_handler(CommandHandler("vincular_trello", cmd_vincular_trello))
```

- [ ] **Step 11.5: Rodar testes**

```bash
pytest tests/test_admin_handler.py -v
```

Esperado: todos PASS

- [ ] **Step 11.6: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/admin.py telegram-agenda-bot/src/bot/main.py telegram-agenda-bot/tests/test_admin_handler.py
git commit -m "feat: comando /vincular_trello para associar usuarios do banco a membros do Trello"
```

---

## Task 12: Suíte Completa de Testes e Smoke Test Manual

- [ ] **Step 12.1: Rodar toda a suíte**

```bash
cd telegram-agenda-bot
pytest tests/ -v --tb=short
```

Esperado: todos os testes PASS (sem nenhum FAIL ou ERROR).

- [ ] **Step 12.2: Smoke test manual — fluxo completo**

Com `.env` configurado com credenciais reais:

```bash
python -m src.bot.main
```

Verificar no Telegram:
1. `/start` — onboarding funciona
2. `/nova_tarefa` — fluxo 4 passos completa e card aparece no Trello
3. `/tarefas` — lista tarefas do usuario
4. `/status` — seleciona tarefa, muda status, card move no Trello
5. `/dashboard` (apenas Bruno) — exibe resumo agrupado por pessoa
6. `/vincular_trello` (apenas Bruno) — lista membros e permite vinculacao
7. Verificar card de reuniao no Trello apos agendar reuniao pelo bot

- [ ] **Step 12.3: Commit final**

```bash
git add .
git commit -m "test: suite completa passando — Plano 3 concluido"
```

---

## Critérios de Conclusão do Plano 3

- [ ] Card e criado automaticamente na lista "Reunioes" do Trello ao agendar uma reuniao
- [ ] Card contem titulo, data/hora, lista de participantes e link (quando disponivel)
- [ ] Comando `/nova_tarefa` cria tarefa em 4 passos: Titulo → Responsavel → Prazo → Confirmar
- [ ] Card correspondente e criado na lista "Tarefas" do Trello com membro atribuido (se vinculado)
- [ ] Comando `/status` permite ao responsavel mover a tarefa entre "A Fazer", "Em Andamento" e "Concluido"
- [ ] Card no Trello e movido para a lista correta ao atualizar o status
- [ ] Comando `/tarefas` lista as tarefas atribuidas ao usuario que enviou o comando
- [ ] Comando `/dashboard` e acessivel apenas por Bruno (Diretor) e exibe todas as tarefas agrupadas por responsavel e com contagem por status
- [ ] Job APScheduler dispara diariamente as 08:00 e envia ao chat do Diretor a lista de tarefas com prazo vencido
- [ ] Comando `/vincular_trello` permite ao Diretor associar cada usuario do banco a um membro do board Trello
- [ ] Coluna `trello_member_id` em `users` e tabela `tasks` existem no Supabase (migration 002 aplicada)
- [ ] Todos os testes passam: `pytest tests/ -v` sem FAIL nem ERROR
- [ ] Nenhuma chamada a API do Trello e feita nos testes (tudo mockado com `pytest-mock`)

---

## Proximos Planos

| Plano | Conteudo |
|-------|----------|
| **Plano 4** | Resumos de reunioes com IA (Claude API) + distribuicao via Telegram |
| **Plano 5** | Relatorios semanais automaticos por e-mail ou PDF |
