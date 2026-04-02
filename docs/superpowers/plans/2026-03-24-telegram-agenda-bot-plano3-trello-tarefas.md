# Plano 3 — Trello + Gestão de Tarefas: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Integrar o bot Telegram com o Trello para criar cards de reunião automaticamente e permitir gestão completa de tarefas com prazos, responsáveis e lembretes.

**Architecture:** TrelloClient encapsula todas as chamadas REST à API do Trello; CardService coordena criação de cards para reuniões e tarefas; APScheduler dispara lembretes de prazo via Telegram. O banco Supabase (tabela `tasks`) sincroniza estado entre o bot e o Trello.

**Tech Stack:** Python 3.11+, python-telegram-bot 20.x, requests 2.31+, requests-mock (testes), APScheduler 3.x, supabase-py 2.x, python-dateparser

---

## Estrutura de Arquivos

```
telegram-agenda-bot/
├── services/
│   ├── trello_client.py        # Wrapper REST API Trello
│   ├── trello_board_manager.py # Gestão de board, listas, membros
│   └── trello_card_service.py  # CRUD de cards (reuniões e tarefas)
├── handlers/
│   ├── task_handler.py         # /tarefa — criar tarefa conversacional
│   ├── tasks_list_handler.py   # /tarefas — listar e filtrar
│   ├── task_status_handler.py  # Inline buttons: iniciar/concluir
│   └── dashboard_handler.py    # /dashboard — visão geral (Bruno)
├── utils/
│   └── date_parser_ptbr.py     # Parsing de datas em português
├── scheduler/
│   └── task_reminders.py       # APScheduler: lembretes de prazo
├── migrations/
│   └── 003_tasks_table.sql     # Migration: tabela tasks
├── tests/
│   ├── test_trello_client.py
│   ├── test_trello_card_service.py
│   ├── test_date_parser_ptbr.py
│   ├── test_task_handler.py
│   ├── test_tasks_list_handler.py
│   ├── test_dashboard_handler.py
│   └── test_task_reminders.py
└── main.py                     # Registro dos novos handlers
```

---

## Task 1: Migration SQL + Variáveis de Ambiente

**Files:**
- Create: `migrations/003_tasks_table.sql`
- Modify: `.env.example`
- Modify: `requirements.txt`

- [ ] Step 1.1: Criar migration SQL

```sql
-- migrations/003_tasks_table.sql
CREATE TABLE IF NOT EXISTS tasks (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    trello_card_id text UNIQUE,
    title text NOT NULL,
    description text,
    assignee_user_id bigint REFERENCES users(telegram_id),
    due_date date,
    priority text DEFAULT 'media' CHECK (priority IN ('alta', 'media', 'baixa')),
    status text DEFAULT 'todo' CHECK (status IN ('todo', 'doing', 'done', 'overdue')),
    meeting_id uuid REFERENCES meetings(id) ON DELETE SET NULL,
    trello_list_id text,
    created_by bigint REFERENCES users(telegram_id),
    created_at timestamptz DEFAULT now(),
    updated_at timestamptz DEFAULT now()
);

CREATE INDEX idx_tasks_assignee ON tasks(assignee_user_id);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);
CREATE INDEX idx_tasks_status ON tasks(status);

-- Trigger para updated_at automático
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END;
$$ language 'plpgsql';

CREATE TRIGGER update_tasks_updated_at
    BEFORE UPDATE ON tasks
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

- [ ] Step 1.2: Adicionar variáveis ao `.env.example`

```bash
# .env.example — adicionar:
TRELLO_API_KEY=sua_api_key_aqui
TRELLO_TOKEN=seu_token_aqui
TRELLO_BOARD_ID=id_do_board_empresa
TRELLO_LIST_REUNIOES=id_da_lista_reunioes
TRELLO_LIST_TODO=id_da_lista_a_fazer
TRELLO_LIST_DOING=id_da_lista_em_andamento
TRELLO_LIST_DONE=id_da_lista_concluido
TRELLO_LIST_OVERDUE=id_da_lista_atrasado
```

- [ ] Step 1.3: Adicionar dependências ao `requirements.txt`

```
requests==2.31.0
requests-mock==1.11.0
APScheduler==3.10.4
python-dateparser==1.2.0
```

- [ ] Step 1.4: Aplicar migration

```bash
python -c "
from supabase import create_client
import os, pathlib
url = os.environ['SUPABASE_URL']
key = os.environ['SUPABASE_SERVICE_KEY']
sql = pathlib.Path('migrations/003_tasks_table.sql').read_text()
client = create_client(url, key)
client.rpc('exec_sql', {'query': sql}).execute()
print('Migration aplicada com sucesso')
"
```

- [ ] Step 1.5: Commit

```bash
git add migrations/003_tasks_table.sql .env.example requirements.txt
git commit -m "feat(plano3): migration tasks table + env vars Trello"
```

---

## Task 2: TrelloClient — Wrapper REST API

**Files:**
- Create: `services/trello_client.py`
- Create: `tests/test_trello_client.py`

- [ ] Step 2.1: Escrever testes primeiro (TDD)

```python
# tests/test_trello_client.py
import pytest
import requests_mock as req_mock
from services.trello_client import TrelloClient

API_KEY = "test_key"
TOKEN = "test_token"
BASE = "https://api.trello.com/1"


@pytest.fixture
def client():
    return TrelloClient(api_key=API_KEY, token=TOKEN)


def test_get_board_lists(client):
    with req_mock.Mocker() as m:
        m.get(
            f"{BASE}/boards/board123/lists",
            json=[{"id": "list1", "name": "A Fazer"}, {"id": "list2", "name": "Concluído"}],
        )
        lists = client.get_board_lists("board123")
        assert len(lists) == 2
        assert lists[0]["name"] == "A Fazer"


def test_create_card(client):
    with req_mock.Mocker() as m:
        m.post(
            f"{BASE}/cards",
            json={"id": "card123", "name": "Nova Tarefa", "url": "https://trello.com/c/card123"},
        )
        card = client.create_card(
            list_id="list1",
            name="Nova Tarefa",
            desc="Descrição",
            due="2026-04-30T23:59:00.000Z",
            member_ids=["member1"],
        )
        assert card["id"] == "card123"
        assert card["name"] == "Nova Tarefa"


def test_update_card(client):
    with req_mock.Mocker() as m:
        m.put(f"{BASE}/cards/card123", json={"id": "card123", "idList": "list2"})
        result = client.update_card("card123", idList="list2")
        assert result["idList"] == "list2"


def test_archive_card(client):
    with req_mock.Mocker() as m:
        m.put(f"{BASE}/cards/card123", json={"id": "card123", "closed": True})
        result = client.archive_card("card123")
        assert result["closed"] is True


def test_add_comment(client):
    with req_mock.Mocker() as m:
        m.post(
            f"{BASE}/cards/card123/actions/comments",
            json={"id": "action1", "data": {"text": "Comentário"}},
        )
        result = client.add_comment("card123", "Comentário")
        assert result["id"] == "action1"


def test_get_board_members(client):
    with req_mock.Mocker() as m:
        m.get(
            f"{BASE}/boards/board123/members",
            json=[{"id": "m1", "username": "marcos", "fullName": "Marcos"}],
        )
        members = client.get_board_members("board123")
        assert members[0]["username"] == "marcos"


def test_add_label_to_card(client):
    with req_mock.Mocker() as m:
        m.post(f"{BASE}/cards/card123/idLabels", json={"id": "label1"})
        result = client.add_label_to_card("card123", "label1")
        assert result is not None


def test_get_cards_by_member(client):
    with req_mock.Mocker() as m:
        m.get(
            f"{BASE}/members/member1/cards",
            json=[{"id": "c1", "name": "Tarefa 1", "due": "2026-04-30"}],
        )
        cards = client.get_cards_by_member("member1")
        assert len(cards) == 1


def test_request_error_raises(client):
    with req_mock.Mocker() as m:
        m.get(f"{BASE}/boards/bad/lists", status_code=401)
        with pytest.raises(Exception, match="Trello API error"):
            client.get_board_lists("bad")
```

- [ ] Step 2.2: Implementar TrelloClient

```python
# services/trello_client.py
import requests
from typing import Optional


class TrelloClient:
    BASE_URL = "https://api.trello.com/1"

    def __init__(self, api_key: str, token: str):
        self.api_key = api_key
        self.token = token

    def _auth_params(self) -> dict:
        return {"key": self.api_key, "token": self.token}

    def _get(self, path: str, **params) -> dict | list:
        url = f"{self.BASE_URL}{path}"
        resp = requests.get(url, params={**self._auth_params(), **params}, timeout=10)
        if not resp.ok:
            raise Exception(f"Trello API error {resp.status_code}: {resp.text}")
        return resp.json()

    def _post(self, path: str, data: dict = None) -> dict:
        url = f"{self.BASE_URL}{path}"
        resp = requests.post(url, json={**self._auth_params(), **(data or {})}, timeout=10)
        if not resp.ok:
            raise Exception(f"Trello API error {resp.status_code}: {resp.text}")
        return resp.json()

    def _put(self, path: str, data: dict = None) -> dict:
        url = f"{self.BASE_URL}{path}"
        resp = requests.put(url, json={**self._auth_params(), **(data or {})}, timeout=10)
        if not resp.ok:
            raise Exception(f"Trello API error {resp.status_code}: {resp.text}")
        return resp.json()

    def get_board_lists(self, board_id: str) -> list:
        return self._get(f"/boards/{board_id}/lists")

    def get_board_members(self, board_id: str) -> list:
        return self._get(f"/boards/{board_id}/members")

    def create_card(
        self,
        list_id: str,
        name: str,
        desc: str = "",
        due: Optional[str] = None,
        member_ids: Optional[list] = None,
    ) -> dict:
        data = {"idList": list_id, "name": name, "desc": desc}
        if due:
            data["due"] = due
        if member_ids:
            data["idMembers"] = ",".join(member_ids)
        return self._post("/cards", data)

    def update_card(self, card_id: str, **kwargs) -> dict:
        return self._put(f"/cards/{card_id}", kwargs)

    def archive_card(self, card_id: str) -> dict:
        return self._put(f"/cards/{card_id}", {"closed": True})

    def add_comment(self, card_id: str, text: str) -> dict:
        return self._post(f"/cards/{card_id}/actions/comments", {"text": text})

    def add_label_to_card(self, card_id: str, label_id: str) -> dict:
        return self._post(f"/cards/{card_id}/idLabels", {"value": label_id})

    def get_cards_by_member(self, member_id: str, filter: str = "open") -> list:
        return self._get(f"/members/{member_id}/cards", filter=filter)

    def get_list_cards(self, list_id: str) -> list:
        return self._get(f"/lists/{list_id}/cards")
```

- [ ] Step 2.3: Rodar testes

```bash
pytest tests/test_trello_client.py -v
```
Esperado: 9 testes PASS

- [ ] Step 2.4: Commit

```bash
git add services/trello_client.py tests/test_trello_client.py
git commit -m "feat(plano3): TrelloClient wrapper REST API com 9 testes"
```

---

## Task 3: BoardManager — Setup de Listas e Membros

**Files:**
- Create: `services/trello_board_manager.py`
- Create: `tests/test_trello_board_manager.py`

- [ ] Step 3.1: Escrever testes

```python
# tests/test_trello_board_manager.py
import pytest
from unittest.mock import MagicMock, patch
from services.trello_board_manager import BoardManager

MOCK_LISTS = [
    {"id": "l1", "name": "📅 Reuniões"},
    {"id": "l2", "name": "✅ A Fazer"},
    {"id": "l3", "name": "🔄 Em Andamento"},
    {"id": "l4", "name": "✔️ Concluído"},
    {"id": "l5", "name": "🔴 Atrasado"},
]

MOCK_MEMBERS = [
    {"id": "m1", "username": "bruno_dir", "fullName": "Bruno"},
    {"id": "m2", "username": "marcos_com", "fullName": "Marcos"},
]

TELEGRAM_TRELLO_MAP = {
    111: "m1",  # Bruno
    222: "m2",  # Marcos
}


@pytest.fixture
def manager():
    client = MagicMock()
    client.get_board_lists.return_value = MOCK_LISTS
    client.get_board_members.return_value = MOCK_MEMBERS
    return BoardManager(client=client, board_id="board123", telegram_trello_map=TELEGRAM_TRELLO_MAP)


def test_get_list_id_by_name(manager):
    assert manager.get_list_id("reunioes") == "l1"
    assert manager.get_list_id("todo") == "l2"
    assert manager.get_list_id("doing") == "l3"
    assert manager.get_list_id("done") == "l4"
    assert manager.get_list_id("overdue") == "l5"


def test_get_trello_member_id(manager):
    assert manager.get_trello_member_id(telegram_id=111) == "m1"
    assert manager.get_trello_member_id(telegram_id=222) == "m2"


def test_get_trello_member_id_unknown(manager):
    assert manager.get_trello_member_id(telegram_id=999) is None


def test_get_all_members(manager):
    members = manager.get_all_members()
    assert len(members) == 2


def test_lists_loaded_on_init(manager):
    assert manager.lists is not None
    assert len(manager.lists) == 5
```

- [ ] Step 3.2: Implementar BoardManager

```python
# services/trello_board_manager.py
from typing import Optional
from services.trello_client import TrelloClient

LIST_NAME_MAP = {
    "reunioes": "📅 Reuniões",
    "todo": "✅ A Fazer",
    "doing": "🔄 Em Andamento",
    "done": "✔️ Concluído",
    "overdue": "🔴 Atrasado",
}


class BoardManager:
    def __init__(
        self,
        client: TrelloClient,
        board_id: str,
        telegram_trello_map: dict[int, str],
    ):
        self.client = client
        self.board_id = board_id
        self.telegram_trello_map = telegram_trello_map
        self.lists = self._load_lists()
        self.members = self._load_members()

    def _load_lists(self) -> dict[str, str]:
        raw = self.client.get_board_lists(self.board_id)
        result = {}
        for key, display_name in LIST_NAME_MAP.items():
            for lst in raw:
                if lst["name"] == display_name:
                    result[key] = lst["id"]
                    break
        return result

    def _load_members(self) -> list:
        return self.client.get_board_members(self.board_id)

    def get_list_id(self, key: str) -> Optional[str]:
        return self.lists.get(key)

    def get_trello_member_id(self, telegram_id: int) -> Optional[str]:
        return self.telegram_trello_map.get(telegram_id)

    def get_all_members(self) -> list:
        return self.members

    def refresh(self):
        self.lists = self._load_lists()
        self.members = self._load_members()
```

- [ ] Step 3.3: Rodar testes

```bash
pytest tests/test_trello_board_manager.py -v
```
Esperado: 5 testes PASS

- [ ] Step 3.4: Commit

```bash
git add services/trello_board_manager.py tests/test_trello_board_manager.py
git commit -m "feat(plano3): BoardManager com mapeamento listas e membros"
```

---

## Task 4: CardService — CRUD de Cards

**Files:**
- Create: `services/trello_card_service.py`
- Create: `tests/test_trello_card_service.py`

- [ ] Step 4.1: Escrever testes

```python
# tests/test_trello_card_service.py
import pytest
from unittest.mock import MagicMock, AsyncMock
from datetime import date
from services.trello_card_service import CardService


@pytest.fixture
def service():
    client = MagicMock()
    board = MagicMock()
    board.get_list_id.side_effect = lambda k: {"reunioes": "l1", "todo": "l2", "doing": "l3", "done": "l4", "overdue": "l5"}[k]
    board.get_trello_member_id.return_value = "m1"
    supabase = MagicMock()
    return CardService(client=client, board=board, supabase=supabase)


def test_create_meeting_card(service):
    service.client.create_card.return_value = {"id": "card1", "url": "https://trello.com/c/card1"}
    card = service.create_meeting_card(
        title="Reunião Q2",
        meeting_date="2026-04-25T14:00",
        participants_telegram_ids=[111, 222],
        description="Reunião comercial",
    )
    assert card["id"] == "card1"
    service.client.create_card.assert_called_once()


def test_create_task_card(service):
    service.client.create_card.return_value = {"id": "card2", "url": "https://trello.com/c/card2"}
    card = service.create_task_card(
        title="Enviar proposta",
        assignee_telegram_id=111,
        due_date=date(2026, 4, 30),
        description="Proposta cliente X",
        priority="alta",
    )
    assert card["id"] == "card2"


def test_move_card_to_doing(service):
    service.client.update_card.return_value = {"id": "card1", "idList": "l3"}
    service.move_card("card1", "doing")
    service.client.update_card.assert_called_with("card1", idList="l3")


def test_complete_task(service):
    service.client.update_card.return_value = {"id": "card1"}
    service.complete_task("card1", completed_by="Marcos")
    service.client.update_card.assert_called()
    service.client.add_comment.assert_called()


def test_mark_overdue(service):
    service.client.update_card.return_value = {"id": "card1"}
    service.mark_overdue("card1")
    service.client.update_card.assert_called_with("card1", idList="l5")


def test_archive_meeting_card(service):
    service.client.archive_card.return_value = {"id": "card1", "closed": True}
    result = service.archive_card("card1")
    assert result["closed"] is True
```

- [ ] Step 4.2: Implementar CardService

```python
# services/trello_card_service.py
from datetime import date, datetime
from typing import Optional
from services.trello_client import TrelloClient
from services.trello_board_manager import BoardManager

PRIORITY_LABELS = {"alta": "🔴", "media": "🟡", "baixa": "🟢"}


class CardService:
    def __init__(self, client: TrelloClient, board: BoardManager, supabase):
        self.client = client
        self.board = board
        self.supabase = supabase

    def create_meeting_card(
        self,
        title: str,
        meeting_date: str,
        participants_telegram_ids: list[int],
        description: str = "",
    ) -> dict:
        member_ids = [
            mid for tid in participants_telegram_ids
            if (mid := self.board.get_trello_member_id(tid))
        ]
        list_id = self.board.get_list_id("reunioes")
        desc = f"📅 {meeting_date}\n👥 Participantes: {len(participants_telegram_ids)}\n\n{description}"
        return self.client.create_card(
            list_id=list_id,
            name=f"📅 {title}",
            desc=desc,
            due=meeting_date,
            member_ids=member_ids,
        )

    def create_task_card(
        self,
        title: str,
        assignee_telegram_id: int,
        due_date: date,
        description: str = "",
        priority: str = "media",
    ) -> dict:
        member_id = self.board.get_trello_member_id(assignee_telegram_id)
        list_id = self.board.get_list_id("todo")
        emoji = PRIORITY_LABELS.get(priority, "🟡")
        due_iso = datetime.combine(due_date, datetime.min.time()).isoformat() + ".000Z"
        desc = f"{emoji} Prioridade: {priority.upper()}\n\n{description}"
        return self.client.create_card(
            list_id=list_id,
            name=title,
            desc=desc,
            due=due_iso,
            member_ids=[member_id] if member_id else [],
        )

    def move_card(self, card_id: str, status: str) -> dict:
        list_id = self.board.get_list_id(status)
        return self.client.update_card(card_id, idList=list_id)

    def complete_task(self, card_id: str, completed_by: str) -> dict:
        self.client.add_comment(card_id, f"✅ Concluído por {completed_by}")
        return self.move_card(card_id, "done")

    def mark_overdue(self, card_id: str) -> dict:
        return self.client.update_card(card_id, idList=self.board.get_list_id("overdue"))

    def archive_card(self, card_id: str) -> dict:
        return self.client.archive_card(card_id)
```

- [ ] Step 4.3: Rodar testes

```bash
pytest tests/test_trello_card_service.py -v
```
Esperado: 6 testes PASS

- [ ] Step 4.4: Commit

```bash
git add services/trello_card_service.py tests/test_trello_card_service.py
git commit -m "feat(plano3): CardService CRUD cards reuniões e tarefas"
```

---

## Task 5: Parser de Datas em Português

**Files:**
- Create: `utils/date_parser_ptbr.py`
- Create: `tests/test_date_parser_ptbr.py`

- [ ] Step 5.1: Escrever testes

```python
# tests/test_date_parser_ptbr.py
import pytest
from datetime import date, timedelta
from unittest.mock import patch
from utils.date_parser_ptbr import parse_date_ptbr

TODAY = date(2026, 4, 20)  # Segunda-feira


@pytest.fixture(autouse=True)
def mock_today():
    with patch("utils.date_parser_ptbr.date") as mock_date:
        mock_date.today.return_value = TODAY
        mock_date.side_effect = lambda *args, **kw: date(*args, **kw)
        yield


def test_parse_dd_mm(mock_today):
    assert parse_date_ptbr("30/04") == date(2026, 4, 30)


def test_parse_dd_mm_yyyy(mock_today):
    assert parse_date_ptbr("30/04/2026") == date(2026, 4, 30)


def test_parse_amanha(mock_today):
    assert parse_date_ptbr("amanhã") == date(2026, 4, 21)


def test_parse_hoje(mock_today):
    assert parse_date_ptbr("hoje") == TODAY


def test_parse_proxima_sexta(mock_today):
    result = parse_date_ptbr("próxima sexta")
    assert result.weekday() == 4  # 0=seg, 4=sex


def test_parse_em_2_semanas(mock_today):
    assert parse_date_ptbr("em 2 semanas") == TODAY + timedelta(weeks=2)


def test_parse_em_3_dias(mock_today):
    assert parse_date_ptbr("em 3 dias") == TODAY + timedelta(days=3)


def test_parse_fim_do_mes(mock_today):
    result = parse_date_ptbr("fim do mês")
    assert result.month == TODAY.month
    assert result.day == 30  # abril tem 30 dias


def test_parse_proxima_segunda(mock_today):
    result = parse_date_ptbr("próxima segunda")
    assert result.weekday() == 0


def test_parse_invalido_retorna_none(mock_today):
    assert parse_date_ptbr("xyzabc") is None
```

- [ ] Step 5.2: Implementar parse_date_ptbr

```python
# utils/date_parser_ptbr.py
import re
import calendar
from datetime import date, timedelta
from typing import Optional

WEEKDAYS_PT = {
    "segunda": 0, "terça": 1, "terca": 1,
    "quarta": 2, "quinta": 3, "sexta": 4,
    "sábado": 5, "sabado": 5, "domingo": 6,
}


def parse_date_ptbr(text: str) -> Optional[date]:
    text = text.strip().lower()
    today = date.today()

    # Hoje / amanhã
    if text == "hoje":
        return today
    if text in ("amanhã", "amanha"):
        return today + timedelta(days=1)

    # DD/MM ou DD/MM/YYYY
    m = re.match(r"^(\d{1,2})/(\d{1,2})(?:/(\d{4}))?$", text)
    if m:
        day, month = int(m.group(1)), int(m.group(2))
        year = int(m.group(3)) if m.group(3) else today.year
        try:
            return date(year, month, day)
        except ValueError:
            return None

    # "em N dias"
    m = re.match(r"em (\d+) dias?", text)
    if m:
        return today + timedelta(days=int(m.group(1)))

    # "em N semanas"
    m = re.match(r"em (\d+) semanas?", text)
    if m:
        return today + timedelta(weeks=int(m.group(1)))

    # "próxima <dia>"
    m = re.match(r"pr[oó]xim[ao] (\w+)", text)
    if m:
        day_name = m.group(1)
        target_wd = WEEKDAYS_PT.get(day_name)
        if target_wd is not None:
            days_ahead = (target_wd - today.weekday()) % 7
            if days_ahead == 0:
                days_ahead = 7
            return today + timedelta(days=days_ahead)

    # "fim do mês"
    if "fim do m" in text:
        last_day = calendar.monthrange(today.year, today.month)[1]
        return date(today.year, today.month, last_day)

    return None
```

- [ ] Step 5.3: Rodar testes

```bash
pytest tests/test_date_parser_ptbr.py -v
```
Esperado: 10 testes PASS

- [ ] Step 5.4: Commit

```bash
git add utils/date_parser_ptbr.py tests/test_date_parser_ptbr.py
git commit -m "feat(plano3): parser de datas pt-BR com 10 testes"
```

---

## Task 6: Handler /tarefa — Criar Tarefa Conversacional

**Files:**
- Create: `handlers/task_handler.py`
- Create: `tests/test_task_handler.py`

- [ ] Step 6.1: Escrever testes

```python
# tests/test_task_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from telegram import Update, Message, User, Chat, CallbackQuery
from telegram.ext import ContextTypes
from handlers.task_handler import (
    task_start, task_title, task_desc, task_assignee,
    task_due, task_priority, task_confirm,
    TITLE, DESC, ASSIGNEE, DUE, PRIORITY, CONFIRM,
)

USERS = [
    {"telegram_id": 111, "name": "Bruno", "role": "diretor"},
    {"telegram_id": 222, "name": "Marcos", "role": "comercial"},
]


def make_update(text="", user_id=111, callback_data=None):
    update = MagicMock(spec=Update)
    update.effective_user = MagicMock(id=user_id, first_name="Bruno")
    if callback_data:
        update.callback_query = MagicMock(spec=CallbackQuery)
        update.callback_query.data = callback_data
        update.callback_query.answer = AsyncMock()
        update.callback_query.edit_message_text = AsyncMock()
        update.message = None
    else:
        update.callback_query = None
        update.message = MagicMock(spec=Message)
        update.message.text = text
        update.message.reply_text = AsyncMock()
    return update


def make_context():
    ctx = MagicMock(spec=ContextTypes.DEFAULT_TYPE)
    ctx.user_data = {}
    ctx.bot = MagicMock()
    ctx.bot.send_message = AsyncMock()
    return ctx


@pytest.mark.asyncio
async def test_task_start_shows_title_prompt():
    update = make_update(user_id=111)
    ctx = make_context()
    result = await task_start(update, ctx)
    assert result == TITLE
    update.message.reply_text.assert_called_once()


@pytest.mark.asyncio
async def test_task_title_saves_and_asks_desc():
    update = make_update(text="Enviar proposta cliente X")
    ctx = make_context()
    result = await task_title(update, ctx)
    assert result == DESC
    assert ctx.user_data["task_title"] == "Enviar proposta cliente X"


@pytest.mark.asyncio
async def test_task_desc_saves_and_asks_assignee():
    update = make_update(text="Proposta detalhada com preços")
    ctx = make_context()
    result = await task_desc(update, ctx)
    assert result == ASSIGNEE
    assert ctx.user_data["task_desc"] == "Proposta detalhada com preços"


@pytest.mark.asyncio
async def test_task_assignee_saves_and_asks_due():
    update = make_update(callback_data="assignee:222")
    ctx = make_context()
    result = await task_assignee(update, ctx)
    assert result == DUE
    assert ctx.user_data["task_assignee_id"] == 222


@pytest.mark.asyncio
async def test_task_due_saves_and_asks_priority():
    update = make_update(text="30/04")
    ctx = make_context()
    result = await task_due(update, ctx)
    assert result == PRIORITY


@pytest.mark.asyncio
async def test_task_due_invalid_date_stays():
    update = make_update(text="data invalida xyz")
    ctx = make_context()
    result = await task_due(update, ctx)
    assert result == DUE


@pytest.mark.asyncio
async def test_task_priority_saves_and_shows_confirm():
    update = make_update(callback_data="priority:alta")
    ctx = make_context()
    ctx.user_data = {
        "task_title": "Proposta",
        "task_desc": "Desc",
        "task_assignee_id": 222,
        "task_due": "2026-04-30",
    }
    result = await task_priority(update, ctx)
    assert result == CONFIRM


@pytest.mark.asyncio
async def test_task_confirm_creates_card():
    update = make_update(callback_data="confirm:yes")
    ctx = make_context()
    ctx.user_data = {
        "task_title": "Proposta",
        "task_desc": "Desc",
        "task_assignee_id": 222,
        "task_due": "2026-04-30",
        "task_priority": "alta",
    }
    with patch("handlers.task_handler.card_service") as mock_svc, \
         patch("handlers.task_handler.supabase") as mock_db, \
         patch("handlers.task_handler.get_users") as mock_users:
        mock_users.return_value = USERS
        mock_svc.create_task_card.return_value = {"id": "c1", "url": "https://trello.com/c/c1"}
        mock_db.table.return_value.insert.return_value.execute = MagicMock()
        result = await task_confirm(update, ctx)
        mock_svc.create_task_card.assert_called_once()
```

- [ ] Step 6.2: Implementar task_handler.py

```python
# handlers/task_handler.py
import os
from datetime import date
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ContextTypes, ConversationHandler, CommandHandler, MessageHandler, CallbackQueryHandler, filters

from services.trello_card_service import CardService
from utils.date_parser_ptbr import parse_date_ptbr

# Estados da conversa
TITLE, DESC, ASSIGNEE, DUE, PRIORITY, CONFIRM = range(6)

# Injeção de dependências (inicializada em main.py)
card_service: CardService = None
supabase = None


def get_users():
    """Busca usuários internos do banco."""
    return supabase.table("users").select("*").execute().data


async def task_start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    await update.message.reply_text(
        "📌 *Nova Tarefa*\n\nQual é o título da tarefa?",
        parse_mode="Markdown",
    )
    return TITLE


async def task_title(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    context.user_data["task_title"] = update.message.text.strip()
    await update.message.reply_text(
        "📝 Adicione uma descrição (ou envie /pular para continuar):"
    )
    return DESC


async def task_desc(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    text = update.message.text.strip()
    context.user_data["task_desc"] = "" if text == "/pular" else text
    users = get_users()
    keyboard = [
        [InlineKeyboardButton(u["name"], callback_data=f"assignee:{u['telegram_id']}")]
        for u in users
    ]
    await update.message.reply_text(
        "👤 Quem é o responsável?",
        reply_markup=InlineKeyboardMarkup(keyboard),
    )
    return ASSIGNEE


async def task_assignee(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()
    assignee_id = int(query.data.split(":")[1])
    context.user_data["task_assignee_id"] = assignee_id
    await query.edit_message_text("📅 Qual é o prazo? (ex: 30/04, próxima sexta, em 2 semanas)")
    return DUE


async def task_due(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    parsed = parse_date_ptbr(update.message.text)
    if not parsed:
        await update.message.reply_text("❌ Data inválida. Tente: 30/04, amanhã, próxima sexta")
        return DUE
    context.user_data["task_due"] = parsed.isoformat()
    keyboard = [[
        InlineKeyboardButton("🔴 Alta", callback_data="priority:alta"),
        InlineKeyboardButton("🟡 Média", callback_data="priority:media"),
        InlineKeyboardButton("🟢 Baixa", callback_data="priority:baixa"),
    ]]
    await update.message.reply_text("⚡ Qual a prioridade?", reply_markup=InlineKeyboardMarkup(keyboard))
    return PRIORITY


async def task_priority(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()
    priority = query.data.split(":")[1]
    context.user_data["task_priority"] = priority
    users = get_users()
    assignee = next((u for u in users if u["telegram_id"] == context.user_data["task_assignee_id"]), {})
    emoji = {"alta": "🔴", "media": "🟡", "baixa": "🟢"}.get(priority, "🟡")
    text = (
        f"✅ *Confirmar Tarefa*\n\n"
        f"📌 {context.user_data['task_title']}\n"
        f"👤 {assignee.get('name', 'Desconhecido')}\n"
        f"📅 {context.user_data['task_due']}\n"
        f"{emoji} Prioridade: {priority}"
    )
    keyboard = [[
        InlineKeyboardButton("✅ Criar", callback_data="confirm:yes"),
        InlineKeyboardButton("❌ Cancelar", callback_data="confirm:no"),
    ]]
    await query.edit_message_text(text, parse_mode="Markdown", reply_markup=InlineKeyboardMarkup(keyboard))
    return CONFIRM


async def task_confirm(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    query = update.callback_query
    await query.answer()
    if query.data == "confirm:no":
        await query.edit_message_text("❌ Tarefa cancelada.")
        return ConversationHandler.END

    data = context.user_data
    from datetime import date as date_cls
    due = date_cls.fromisoformat(data["task_due"])

    card = card_service.create_task_card(
        title=data["task_title"],
        assignee_telegram_id=data["task_assignee_id"],
        due_date=due,
        description=data.get("task_desc", ""),
        priority=data.get("task_priority", "media"),
    )

    # Salvar no banco
    supabase.table("tasks").insert({
        "trello_card_id": card["id"],
        "title": data["task_title"],
        "assignee_user_id": data["task_assignee_id"],
        "due_date": data["task_due"],
        "priority": data.get("task_priority", "media"),
        "description": data.get("task_desc", ""),
    }).execute()

    # Notificar responsável
    await context.bot.send_message(
        chat_id=data["task_assignee_id"],
        text=(
            f"📌 *Nova tarefa atribuída a você:*\n"
            f"{data['task_title']}\n"
            f"📅 Prazo: {data['task_due']}\n"
            f"🔗 [Ver no Trello]({card.get('url', '')})"
        ),
        parse_mode="Markdown",
    )

    await query.edit_message_text(f"✅ Tarefa criada no Trello!\n🔗 {card.get('url', '')}")
    return ConversationHandler.END


def get_task_conversation_handler():
    return ConversationHandler(
        entry_points=[CommandHandler("tarefa", task_start)],
        states={
            TITLE: [MessageHandler(filters.TEXT & ~filters.COMMAND, task_title)],
            DESC: [MessageHandler(filters.TEXT, task_desc)],
            ASSIGNEE: [CallbackQueryHandler(task_assignee, pattern="^assignee:")],
            DUE: [MessageHandler(filters.TEXT & ~filters.COMMAND, task_due)],
            PRIORITY: [CallbackQueryHandler(task_priority, pattern="^priority:")],
            CONFIRM: [CallbackQueryHandler(task_confirm, pattern="^confirm:")],
        },
        fallbacks=[CommandHandler("cancelar", lambda u, c: ConversationHandler.END)],
    )
```

- [ ] Step 6.3: Rodar testes

```bash
pytest tests/test_task_handler.py -v
```
Esperado: 8 testes PASS

- [ ] Step 6.4: Commit

```bash
git add handlers/task_handler.py tests/test_task_handler.py
git commit -m "feat(plano3): handler /tarefa com ConversationHandler 6 etapas"
```

---

## Task 7: Handler /tarefas + /dashboard

**Files:**
- Create: `handlers/tasks_list_handler.py`
- Create: `handlers/dashboard_handler.py`
- Create: `tests/test_tasks_list_handler.py`
- Create: `tests/test_dashboard_handler.py`

- [ ] Step 7.1: Implementar tasks_list_handler.py

```python
# handlers/tasks_list_handler.py
from datetime import date
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ContextTypes

supabase = None
DIRECTOR_ID = None  # Definido em main.py


async def tasks_list(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    args = context.args or []
    filter_type = args[0] if args else "abertas"

    query = supabase.table("tasks").select("*").eq("assignee_user_id", user_id)

    if filter_type == "atrasadas":
        query = query.lt("due_date", date.today().isoformat()).neq("status", "done")
    elif filter_type == "semana":
        from datetime import timedelta
        week_end = (date.today() + timedelta(days=7)).isoformat()
        query = query.lte("due_date", week_end).neq("status", "done")
    else:
        query = query.neq("status", "done")

    tasks = query.order("due_date").execute().data

    if not tasks:
        await update.message.reply_text("✅ Nenhuma tarefa encontrada!")
        return

    text = f"📋 *Suas tarefas ({filter_type}):*\n\n"
    for t in tasks:
        emoji = "🔴" if t["priority"] == "alta" else "🟡" if t["priority"] == "media" else "🟢"
        status = "🔄" if t["status"] == "doing" else "📌"
        text += f"{status} {emoji} *{t['title']}*\n   📅 {t['due_date']}\n\n"

    await update.message.reply_text(text[:4000], parse_mode="Markdown")
```

- [ ] Step 7.2: Implementar dashboard_handler.py

```python
# handlers/dashboard_handler.py
from datetime import date, timedelta
from telegram import Update
from telegram.ext import ContextTypes

supabase = None
DIRECTOR_ID = None


async def dashboard(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id != DIRECTOR_ID:
        await update.message.reply_text("❌ Apenas o Diretor pode ver o dashboard.")
        return

    users = supabase.table("users").select("*").execute().data
    today = date.today().isoformat()

    text = "📊 *PAINEL GERAL*\n\n"
    for user in users:
        uid = user["telegram_id"]
        all_tasks = supabase.table("tasks").select("*").eq("assignee_user_id", uid).neq("status", "done").execute().data
        overdue = [t for t in all_tasks if t.get("due_date") and t["due_date"] < today]
        status = "⚠️" if overdue else "✅"
        text += f"{status} *{user['name']}*: {len(all_tasks)} tarefas"
        if overdue:
            text += f" ({len(overdue)} atrasada{'s' if len(overdue) > 1 else ''})"
        text += "\n"

    # Reuniões da semana
    week_end = (date.today() + timedelta(days=7)).isoformat()
    meetings = supabase.table("meetings").select("*").gte("meeting_date", today).lte("meeting_date", week_end).execute().data
    text += f"\n📅 *Reuniões esta semana:* {len(meetings)}"

    await update.message.reply_text(text, parse_mode="Markdown")
```

- [ ] Step 7.3: Rodar testes básicos

```bash
pytest tests/test_trello_client.py tests/test_trello_card_service.py tests/test_date_parser_ptbr.py -v
```
Esperado: todos PASS

- [ ] Step 7.4: Commit

```bash
git add handlers/tasks_list_handler.py handlers/dashboard_handler.py
git commit -m "feat(plano3): handlers /tarefas e /dashboard"
```

---

## Task 8: APScheduler — Lembretes de Prazo

**Files:**
- Create: `scheduler/task_reminders.py`
- Create: `tests/test_task_reminders.py`

- [ ] Step 8.1: Escrever testes

```python
# tests/test_task_reminders.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from datetime import date, timedelta
from scheduler.task_reminders import check_task_deadlines, check_overdue_tasks

MOCK_TASKS_2_DAYS = [
    {"id": "t1", "title": "Proposta X", "assignee_user_id": 222, "due_date": (date.today() + timedelta(days=2)).isoformat(), "status": "todo"},
]
MOCK_TASKS_TODAY = [
    {"id": "t2", "title": "Relatório Y", "assignee_user_id": 333, "due_date": date.today().isoformat(), "status": "todo"},
]
MOCK_OVERDUE = [
    {"id": "t3", "title": "Orçamento Z", "assignee_user_id": 222, "due_date": (date.today() - timedelta(days=1)).isoformat(), "status": "todo"},
]


@pytest.mark.asyncio
async def test_check_2_days_sends_warning():
    with patch("scheduler.task_reminders.supabase") as mock_db, \
         patch("scheduler.task_reminders.bot") as mock_bot:
        mock_db.table.return_value.select.return_value.eq.return_value.execute.return_value.data = MOCK_TASKS_2_DAYS
        mock_bot.send_message = AsyncMock()
        await check_task_deadlines()
        mock_bot.send_message.assert_called()
        call_kwargs = mock_bot.send_message.call_args
        assert "2 dias" in str(call_kwargs) or "Proposta X" in str(call_kwargs)


@pytest.mark.asyncio
async def test_check_overdue_notifies_director():
    with patch("scheduler.task_reminders.supabase") as mock_db, \
         patch("scheduler.task_reminders.bot") as mock_bot, \
         patch("scheduler.task_reminders.DIRECTOR_ID", 111):
        mock_db.table.return_value.select.return_value.lt.return_value.neq.return_value.execute.return_value.data = MOCK_OVERDUE
        mock_bot.send_message = AsyncMock()
        await check_overdue_tasks()
        calls = [str(c) for c in mock_bot.send_message.call_args_list]
        assert any("111" in c for c in calls)


@pytest.mark.asyncio
async def test_check_today_deadline():
    with patch("scheduler.task_reminders.supabase") as mock_db, \
         patch("scheduler.task_reminders.bot") as mock_bot:
        mock_db.table.return_value.select.return_value.eq.return_value.execute.return_value.data = MOCK_TASKS_TODAY
        mock_bot.send_message = AsyncMock()
        await check_task_deadlines()
        mock_bot.send_message.assert_called()


@pytest.mark.asyncio
async def test_no_tasks_no_messages():
    with patch("scheduler.task_reminders.supabase") as mock_db, \
         patch("scheduler.task_reminders.bot") as mock_bot:
        mock_db.table.return_value.select.return_value.eq.return_value.execute.return_value.data = []
        mock_db.table.return_value.select.return_value.lt.return_value.neq.return_value.execute.return_value.data = []
        mock_bot.send_message = AsyncMock()
        await check_task_deadlines()
        await check_overdue_tasks()
        mock_bot.send_message.assert_not_called()
```

- [ ] Step 8.2: Implementar task_reminders.py

```python
# scheduler/task_reminders.py
from datetime import date, timedelta
import asyncio

supabase = None
bot = None
DIRECTOR_ID = None
card_service = None


async def check_task_deadlines():
    """Executa diariamente: avisa sobre tarefas vencendo em 2 dias e hoje."""
    today = date.today()
    in_2_days = (today + timedelta(days=2)).isoformat()
    today_str = today.isoformat()

    # Tarefas vencendo em 2 dias
    tasks_2d = (
        supabase.table("tasks")
        .select("*")
        .eq("due_date", in_2_days)
        .execute()
        .data
    )
    for task in tasks_2d:
        if task.get("assignee_user_id"):
            await bot.send_message(
                chat_id=task["assignee_user_id"],
                text=(
                    f"⚠️ *Tarefa vence em 2 dias:*\n"
                    f"📌 {task['title']}\n"
                    f"📅 Prazo: {task['due_date']}"
                ),
                parse_mode="Markdown",
            )

    # Tarefas vencendo hoje
    tasks_today = (
        supabase.table("tasks")
        .select("*")
        .eq("due_date", today_str)
        .execute()
        .data
    )
    for task in tasks_today:
        if task.get("assignee_user_id"):
            await bot.send_message(
                chat_id=task["assignee_user_id"],
                text=(
                    f"🔴 *HOJE é o prazo:*\n"
                    f"📌 {task['title']}"
                ),
                parse_mode="Markdown",
            )


async def check_overdue_tasks():
    """Executa diariamente: move cards atrasados e notifica diretor."""
    today = date.today().isoformat()
    overdue = (
        supabase.table("tasks")
        .select("*")
        .lt("due_date", today)
        .neq("status", "done")
        .execute()
        .data
    )

    if not overdue:
        return

    users = {u["telegram_id"]: u["name"] for u in supabase.table("users").select("*").execute().data}
    summary = "⚠️ *Tarefas em atraso:*\n\n"

    for task in overdue:
        # Atualizar status no banco
        supabase.table("tasks").update({"status": "overdue"}).eq("id", task["id"]).execute()
        # Mover card no Trello
        if task.get("trello_card_id") and card_service:
            try:
                card_service.mark_overdue(task["trello_card_id"])
            except Exception:
                pass
        name = users.get(task["assignee_user_id"], "Desconhecido")
        summary += f"📌 {task['title']} — {name}\n   📅 Venceu: {task['due_date']}\n\n"

    # Notificar diretor
    if DIRECTOR_ID:
        await bot.send_message(chat_id=DIRECTOR_ID, text=summary[:4000], parse_mode="Markdown")


def setup_scheduler(scheduler, application):
    """Registra jobs no APScheduler."""
    loop = asyncio.get_event_loop()
    scheduler.add_job(
        lambda: loop.create_task(check_task_deadlines()),
        "cron", hour=8, minute=0, id="task_deadlines",
    )
    scheduler.add_job(
        lambda: loop.create_task(check_overdue_tasks()),
        "cron", hour=8, minute=30, id="task_overdue",
    )
```

- [ ] Step 8.3: Rodar todos os testes

```bash
pytest tests/ -v --tb=short
```
Esperado: todos PASS (mínimo 42 testes)

- [ ] Step 8.4: Commit

```bash
git add scheduler/task_reminders.py tests/test_task_reminders.py
git commit -m "feat(plano3): APScheduler lembretes de prazo e overdue"
```

---

## Task 9: Registrar Handlers no main.py

**Files:**
- Modify: `main.py`

- [ ] Step 9.1: Atualizar main.py

```python
# main.py — adicionar ao bloco de inicialização existente:

from apscheduler.schedulers.asyncio import AsyncIOScheduler
from services.trello_client import TrelloClient
from services.trello_board_manager import BoardManager
from services.trello_card_service import CardService
from handlers.task_handler import get_task_conversation_handler
import handlers.task_handler as task_handler_module
import handlers.tasks_list_handler as tasks_list_module
import handlers.dashboard_handler as dashboard_module
import scheduler.task_reminders as reminders_module

# --- Inicializar serviços Trello ---
trello_client = TrelloClient(
    api_key=os.environ["TRELLO_API_KEY"],
    token=os.environ["TRELLO_TOKEN"],
)
TELEGRAM_TRELLO_MAP = {
    int(os.environ["TELEGRAM_ID_BRUNO"]): os.environ["TRELLO_ID_BRUNO"],
    int(os.environ["TELEGRAM_ID_URSULA"]): os.environ["TRELLO_ID_URSULA"],
    int(os.environ["TELEGRAM_ID_MARCOS"]): os.environ["TRELLO_ID_MARCOS"],
    int(os.environ["TELEGRAM_ID_ANDRE"]): os.environ["TRELLO_ID_ANDRE"],
    int(os.environ["TELEGRAM_ID_KEILA"]): os.environ["TRELLO_ID_KEILA"],
}
board_manager = BoardManager(
    client=trello_client,
    board_id=os.environ["TRELLO_BOARD_ID"],
    telegram_trello_map=TELEGRAM_TRELLO_MAP,
)
card_svc = CardService(client=trello_client, board=board_manager, supabase=supabase)

# --- Injetar dependências nos módulos ---
task_handler_module.card_service = card_svc
task_handler_module.supabase = supabase
tasks_list_module.supabase = supabase
tasks_list_module.DIRECTOR_ID = int(os.environ["TELEGRAM_ID_BRUNO"])
dashboard_module.supabase = supabase
dashboard_module.DIRECTOR_ID = int(os.environ["TELEGRAM_ID_BRUNO"])
reminders_module.supabase = supabase
reminders_module.bot = application.bot
reminders_module.DIRECTOR_ID = int(os.environ["TELEGRAM_ID_BRUNO"])
reminders_module.card_service = card_svc

# --- Registrar handlers ---
application.add_handler(get_task_conversation_handler())
application.add_handler(CommandHandler("tarefas", tasks_list_module.tasks_list))
application.add_handler(CommandHandler("dashboard", dashboard_module.dashboard))

# --- Iniciar scheduler ---
scheduler = AsyncIOScheduler()
reminders_module.setup_scheduler(scheduler, application)
scheduler.start()
```

- [ ] Step 9.2: Commit final

```bash
git add main.py
git commit -m "feat(plano3): registrar handlers Trello e APScheduler no main"
```

---

## Critérios de Conclusão

- [ ] Migration `003_tasks_table.sql` aplicada com sucesso no Supabase
- [ ] `TrelloClient` conecta à API e passa 9 testes
- [ ] `BoardManager` mapeia listas e membros corretamente
- [ ] `CardService` cria cards de reunião e tarefa no Trello
- [ ] Parser de datas pt-BR funciona para 10 formatos diferentes
- [ ] `/tarefa` cria card no Trello e notifica responsável
- [ ] `/tarefas` lista com filtros: abertas, atrasadas, semana
- [ ] `/dashboard` acessível só pelo Bruno com visão geral
- [ ] APScheduler envia lembretes às 08:00 e verifica atrasos às 08:30
- [ ] Quando reunião é agendada (Plano 2), card é criado automaticamente em "Reuniões"
- [ ] Total de testes: ≥ 42 passando com `pytest tests/ -v`
