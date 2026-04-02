# Telegram Agenda Bot — Plano 1: Bot Core + Usuários

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Criar um bot Telegram funcional que reconhece os 5 usuários da empresa por papel/cargo, gerencia sessões, e expõe o menu principal de agendamento de reuniões.

**Architecture:** Bot Python assíncrono com python-telegram-bot v20+, banco Supabase para persistência, estrutura de handlers por domínio. Cada usuário é vinculado ao seu Telegram chat_id na primeira interação com o bot. O bot usa ConversationHandler para fluxos multi-step (agendar reunião, cancelar, etc).

**Tech Stack:** Python 3.11+, python-telegram-bot 20.x, Supabase (PostgreSQL), python-dotenv, pytest, pytest-asyncio

> ⚠️ **Nota de Paths:** Todos os caminhos de arquivo nos cabeçalhos das Tasks são **relativos ao diretório `telegram-agenda-bot/`**. Antes de iniciar, certifique-se de que o working directory é `telegram-agenda-bot/`. Os comandos `git` devem ser executados na raiz do repositório pai.

---

## Estrutura de Arquivos

```
telegram-agenda-bot/
├── src/
│   ├── bot/
│   │   ├── __init__.py
│   │   ├── main.py                  # Entry point — inicializa Application e registra handlers
│   │   ├── config.py                # Variáveis de ambiente e constantes
│   │   ├── handlers/
│   │   │   ├── __init__.py
│   │   │   ├── start.py             # /start, /help, onboarding de usuário
│   │   │   ├── meeting.py           # /agendar, /cancelar, /listar
│   │   │   ├── admin.py             # Comandos exclusivos do Bruno (Diretor)
│   │   │   └── callbacks.py         # CallbackQuery dos inline keyboards
│   │   └── keyboards.py             # Todos os InlineKeyboardMarkup do bot
│   ├── services/
│   │   ├── __init__.py
│   │   └── user_service.py          # CRUD de usuários no Supabase
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py                  # Dataclass User (id, nome, cargo, chat_id, calendario_id)
│   │   └── meeting.py               # Dataclass Meeting (id, titulo, data, participantes, status)
│   └── database/
│       ├── __init__.py
│       ├── migrations/
│       │   └── 001_initial.sql      # Schema inicial
│       └── supabase_client.py       # Singleton cliente Supabase
├── tests/
│   ├── conftest.py                  # Fixtures compartilhadas + asyncio_mode config
│   ├── test_config.py               # Testes de configuração
│   ├── test_user_service.py
│   ├── test_start_handler.py
│   └── test_meeting_handler.py
├── .env.example
├── requirements.txt
└── docker-compose.yml
```

---

## Task 1: Setup do Projeto

**Files:**
- Create: `telegram-agenda-bot/requirements.txt`
- Create: `telegram-agenda-bot/.env.example`
- Create: `telegram-agenda-bot/docker-compose.yml`

- [ ] **Step 1.1: Criar estrutura de pastas**

```bash
mkdir -p telegram-agenda-bot/src/bot/handlers
mkdir -p telegram-agenda-bot/src/services
mkdir -p telegram-agenda-bot/src/models
mkdir -p telegram-agenda-bot/src/database/migrations
mkdir -p telegram-agenda-bot/tests
touch telegram-agenda-bot/src/__init__.py
touch telegram-agenda-bot/src/bot/__init__.py
touch telegram-agenda-bot/src/bot/handlers/__init__.py
touch telegram-agenda-bot/src/services/__init__.py
touch telegram-agenda-bot/src/models/__init__.py
touch telegram-agenda-bot/src/database/__init__.py
```

- [ ] **Step 1.2: Criar requirements.txt**

```txt
python-telegram-bot==20.7
supabase==2.3.0
python-dotenv==1.0.0
pytest==7.4.0
pytest-asyncio==0.23.0
pytest-mock==3.12.0
```

- [ ] **Step 1.3: Criar .env.example**

```env
TELEGRAM_BOT_TOKEN=seu_token_aqui
SUPABASE_URL=sua_url_aqui
SUPABASE_KEY=sua_chave_aqui

# Telegram chat_ids dos usuários (preencher após /start)
BRUNO_CHAT_ID=
URSULA_CHAT_ID=
MARCOS_CHAT_ID=
ANDRE_CHAT_ID=
KEILA_CHAT_ID=
```

- [ ] **Step 1.4: Criar docker-compose.yml**

```yaml
# docker-compose.yml
version: "3.9"

services:
  bot:
    build: .
    env_file: .env
    restart: unless-stopped
    volumes:
      - .:/app
    working_dir: /app
    command: python -m src.bot.main

  # Banco local para desenvolvimento (opcional — produção usa Supabase cloud)
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: agenda
      POSTGRES_PASSWORD: agenda
      POSTGRES_DB: agenda_bot
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

- [ ] **Step 1.5: Instalar dependências**

```bash
cd telegram-agenda-bot
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

- [ ] **Step 1.6: Commit**

```bash
git add telegram-agenda-bot/
git commit -m "chore: setup inicial do projeto telegram-agenda-bot"
```

---

## Task 2: Schema do Banco (Supabase)

**Files:**
- Create: `telegram-agenda-bot/src/database/migrations/001_initial.sql`

- [ ] **Step 2.1: Escrever SQL do schema**

```sql
-- telegram-agenda-bot/src/database/migrations/001_initial.sql

-- Tabela de usuários
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nome TEXT NOT NULL,
    cargo TEXT NOT NULL CHECK (cargo IN ('diretor', 'financeiro', 'comercial', 'engenheiro', 'assistente_tec')),
    chat_id BIGINT UNIQUE,
    calendar_id TEXT,  -- ID do Google Calendar individual (Plano 2)
    ativo BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Tabela de reuniões
CREATE TABLE meetings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    titulo TEXT NOT NULL,
    descricao TEXT,
    data_hora TIMESTAMPTZ NOT NULL,
    duracao_minutos INTEGER DEFAULT 60,
    local TEXT,
    status TEXT DEFAULT 'agendada' CHECK (status IN ('agendada', 'realizada', 'cancelada')),
    criado_por UUID REFERENCES users(id),
    trello_card_id TEXT,  -- Plano 3
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Tabela de participantes por reunião (N:N)
CREATE TABLE meeting_participants (
    meeting_id UUID REFERENCES meetings(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    confirmado BOOLEAN DEFAULT false,
    PRIMARY KEY (meeting_id, user_id)
);

-- Tabela de resumos
CREATE TABLE meeting_summaries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    meeting_id UUID REFERENCES meetings(id) ON DELETE CASCADE,
    conteudo TEXT NOT NULL,
    gerado_por_ia BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Seed: 5 usuários fixos da empresa
INSERT INTO users (nome, cargo) VALUES
    ('Bruno', 'diretor'),
    ('Ursula', 'financeiro'),
    ('Marcos', 'comercial'),
    ('André', 'engenheiro'),
    ('Keila', 'assistente_tec');
```

- [ ] **Step 2.2: Executar migration no Supabase via MCP**

Use o MCP do Supabase para aplicar o SQL acima via `apply_migration`.

- [ ] **Step 2.3: Verificar tabelas criadas**

```sql
SELECT table_name FROM information_schema.tables WHERE table_schema = 'public';
```

Esperado: `users`, `meetings`, `meeting_participants`, `meeting_summaries`

- [ ] **Step 2.4: Commit**

```bash
git add telegram-agenda-bot/src/database/migrations/
git commit -m "feat: schema inicial do banco de dados (users, meetings, summaries)"
```

---

## Task 3: conftest + Modelos + Cliente Supabase

> ⚠️ O `conftest.py` é criado **aqui** (antes dos testes async) para garantir que `asyncio_mode = "auto"` esteja disponível desde o início.

**Files:**
- Create: `tests/conftest.py`
- Create: `tests/test_config.py`
- Create: `src/models/user.py`
- Create: `src/models/meeting.py`
- Create: `src/database/supabase_client.py`
- Create: `src/bot/config.py`

- [ ] **Step 3.1: Criar conftest.py com asyncio_mode**

```python
# tests/conftest.py
import pytest
from unittest.mock import MagicMock
from datetime import datetime, timezone

# Configura pytest-asyncio para modo automático em todos os testes async
# Obrigatório para pytest-asyncio >= 0.21
def pytest_configure(config):
    config.addinivalue_line(
        "markers", "asyncio: mark test as async"
    )

import pytest_asyncio
# Alternativa via ini options — adicionar ao pytest.ini ou pyproject.toml:
# [pytest]
# asyncio_mode = auto


# ---- Fixtures compartilhadas ----

@pytest.fixture
def user_bruno():
    from src.models.user import User
    return User(id="uuid-bruno", nome="Bruno", cargo="diretor", chat_id=111111)

@pytest.fixture
def user_keila():
    from src.models.user import User
    return User(id="uuid-keila", nome="Keila", cargo="assistente_tec", chat_id=222222)

@pytest.fixture
def meeting_futuro():
    from src.models.meeting import Meeting
    return Meeting(
        id="uuid-meeting-1",
        titulo="Reunião Semanal",
        data_hora=datetime(2026, 4, 1, 10, 0, tzinfo=timezone.utc),
        duracao_minutos=60,
        participantes=["uuid-bruno", "uuid-keila"],
    )
```

- [ ] **Step 3.2: Criar pytest.ini para asyncio_mode**

```ini
# telegram-agenda-bot/pytest.ini
[pytest]
asyncio_mode = auto
testpaths = tests
```

- [ ] **Step 3.3: Escrever teste para config**

```python
# tests/test_config.py
import pytest

def test_config_loads_env(monkeypatch):
    monkeypatch.setenv("TELEGRAM_BOT_TOKEN", "test_token")
    monkeypatch.setenv("SUPABASE_URL", "https://test.supabase.co")
    monkeypatch.setenv("SUPABASE_KEY", "test_key")

    import importlib
    import src.bot.config as cfg_module
    importlib.reload(cfg_module)

    assert cfg_module.Config.TELEGRAM_TOKEN == "test_token"
    assert cfg_module.Config.SUPABASE_URL == "https://test.supabase.co"
```

- [ ] **Step 3.4: Rodar teste para confirmar falha**

```bash
cd telegram-agenda-bot
pytest tests/test_config.py -v
```
Esperado: `FAIL — ModuleNotFoundError`

- [ ] **Step 3.5: Implementar config.py**

```python
# src/bot/config.py
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    TELEGRAM_TOKEN: str = os.getenv("TELEGRAM_BOT_TOKEN", "")
    SUPABASE_URL: str = os.getenv("SUPABASE_URL", "")
    SUPABASE_KEY: str = os.getenv("SUPABASE_KEY", "")

    CARGOS = {
        "diretor": "👔 Diretor",
        "financeiro": "💰 Financeiro",
        "comercial": "📊 Comercial",
        "engenheiro": "🔧 Engenheiro",
        "assistente_tec": "🛠️ Assistente Técnico",
    }

    @classmethod
    def validate(cls):
        assert cls.TELEGRAM_TOKEN, "TELEGRAM_BOT_TOKEN não configurado"
        assert cls.SUPABASE_URL, "SUPABASE_URL não configurado"
        assert cls.SUPABASE_KEY, "SUPABASE_KEY não configurado"
```

- [ ] **Step 3.6: Implementar modelos**

```python
# src/models/user.py
from dataclasses import dataclass
from typing import Optional

@dataclass
class User:
    id: str
    nome: str
    cargo: str
    chat_id: Optional[int] = None
    calendar_id: Optional[str] = None
    ativo: bool = True

    @property
    def is_diretor(self) -> bool:
        return self.cargo == "diretor"

    def __str__(self) -> str:
        return f"{self.nome} ({self.cargo})"
```

```python
# src/models/meeting.py
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Optional, List

@dataclass
class Meeting:
    id: str
    titulo: str
    data_hora: datetime  # Sempre timezone-aware (TIMESTAMPTZ do Supabase)
    duracao_minutos: int = 60
    descricao: Optional[str] = None
    local: Optional[str] = None
    status: str = "agendada"
    participantes: List[str] = field(default_factory=list)  # lista de user IDs
    criado_por: Optional[str] = None
    trello_card_id: Optional[str] = None

    def esta_no_futuro(self) -> bool:
        # Usa datetime aware para evitar TypeError com TIMESTAMPTZ do Supabase
        return self.data_hora > datetime.now(tz=timezone.utc)
```

- [ ] **Step 3.7: Implementar supabase_client.py**

```python
# src/database/supabase_client.py
from supabase import create_client, Client
from src.bot.config import Config

_client: Client | None = None

def get_client() -> Client:
    global _client
    if _client is None:
        _client = create_client(Config.SUPABASE_URL, Config.SUPABASE_KEY)
    return _client
```

- [ ] **Step 3.8: Rodar testes**

```bash
pytest tests/test_config.py -v
```
Esperado: PASS

- [ ] **Step 3.9: Commit**

```bash
git add telegram-agenda-bot/src/ telegram-agenda-bot/tests/conftest.py telegram-agenda-bot/tests/test_config.py telegram-agenda-bot/pytest.ini
git commit -m "feat: modelos User e Meeting, config, cliente Supabase e conftest"
```

---

## Task 4: User Service (CRUD de Usuários)

**Files:**
- Create: `src/services/user_service.py`
- Create: `tests/test_user_service.py`

- [ ] **Step 4.1: Escrever testes**

```python
# tests/test_user_service.py
import pytest
from unittest.mock import MagicMock, patch

@pytest.fixture
def mock_supabase():
    with patch("src.services.user_service.get_client") as mock:
        yield mock.return_value

def test_get_user_by_chat_id_found(mock_supabase):
    mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [
        {"id": "uuid-1", "nome": "Bruno", "cargo": "diretor", "chat_id": 123456, "calendar_id": None, "ativo": True}
    ]
    from src.services.user_service import UserService
    user = UserService.get_by_chat_id(123456)
    assert user is not None
    assert user.nome == "Bruno"
    assert user.is_diretor is True

def test_get_user_by_chat_id_not_found(mock_supabase):
    mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = []
    from src.services.user_service import UserService
    user = UserService.get_by_chat_id(999999)
    assert user is None

def test_link_chat_id(mock_supabase):
    mock_supabase.table.return_value.update.return_value.eq.return_value.execute.return_value.data = [
        {"id": "uuid-1", "nome": "Keila", "cargo": "assistente_tec", "chat_id": 111222, "ativo": True}
    ]
    from src.services.user_service import UserService
    result = UserService.link_chat_id("uuid-1", 111222)
    assert result is True

def test_get_all_active_users(mock_supabase):
    mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [
        {"id": "uuid-1", "nome": "Bruno", "cargo": "diretor", "chat_id": 111, "ativo": True},
        {"id": "uuid-2", "nome": "Ursula", "cargo": "financeiro", "chat_id": 222, "ativo": True},
    ]
    from src.services.user_service import UserService
    users = UserService.get_all_active()
    assert len(users) == 2
```

- [ ] **Step 4.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_user_service.py -v
```
Esperado: `FAIL — ImportError`

- [ ] **Step 4.3: Implementar user_service.py**

```python
# src/services/user_service.py
from typing import Optional, List
from src.database.supabase_client import get_client
from src.models.user import User

class UserService:

    @staticmethod
    def _row_to_user(row: dict) -> User:
        return User(
            id=row["id"],
            nome=row["nome"],
            cargo=row["cargo"],
            chat_id=row.get("chat_id"),
            calendar_id=row.get("calendar_id"),
            ativo=row.get("ativo", True),
        )

    @staticmethod
    def get_by_chat_id(chat_id: int) -> Optional[User]:
        client = get_client()
        result = client.table("users").select("*").eq("chat_id", chat_id).execute()
        if result.data:
            return UserService._row_to_user(result.data[0])
        return None

    @staticmethod
    def get_all_active() -> List[User]:
        client = get_client()
        result = client.table("users").select("*").eq("ativo", True).execute()
        return [UserService._row_to_user(row) for row in result.data]

    @staticmethod
    def get_unlinked_users() -> List[User]:
        """Retorna usuários sem chat_id vinculado."""
        client = get_client()
        result = client.table("users").select("*").is_("chat_id", "null").execute()
        return [UserService._row_to_user(row) for row in result.data]

    @staticmethod
    def link_chat_id(user_id: str, chat_id: int) -> bool:
        """Vincula um chat_id do Telegram a um usuário existente."""
        client = get_client()
        result = client.table("users").update({"chat_id": chat_id}).eq("id", user_id).execute()
        return bool(result.data)

    @staticmethod
    def get_by_id(user_id: str) -> Optional[User]:
        client = get_client()
        result = client.table("users").select("*").eq("id", user_id).execute()
        if result.data:
            return UserService._row_to_user(result.data[0])
        return None
```

- [ ] **Step 4.4: Rodar testes**

```bash
pytest tests/test_user_service.py -v
```
Esperado: 4 PASS

- [ ] **Step 4.5: Commit**

```bash
git add telegram-agenda-bot/src/services/user_service.py telegram-agenda-bot/tests/test_user_service.py
git commit -m "feat: UserService com CRUD básico e vinculação de chat_id"
```

---

## Task 5: Handler /start e Onboarding

**Files:**
- Create: `src/bot/handlers/start.py`
- Create: `src/bot/keyboards.py`
- Create: `tests/test_start_handler.py`

- [ ] **Step 5.1: Escrever testes do handler /start**

```python
# tests/test_start_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch

@pytest.fixture
def update():
    upd = MagicMock()
    upd.effective_chat.id = 99999
    upd.message.reply_text = AsyncMock()
    return upd

@pytest.fixture
def context():
    return MagicMock()

async def test_start_usuario_ja_registrado(update, context):
    """Usuário já tem chat_id vinculado — vai direto ao menu."""
    mock_user = MagicMock()
    mock_user.nome = "André"
    with patch("src.bot.handlers.start.UserService.get_by_chat_id", return_value=mock_user):
        from src.bot.handlers.start import start_command
        await start_command(update, context)
        update.message.reply_text.assert_called_once()
        call_text = update.message.reply_text.call_args[0][0]
        assert "André" in call_text

async def test_start_usuario_novo_mostra_lista(update, context):
    """Usuário novo — mostra lista para se identificar."""
    mock_users = [MagicMock(id="u1", nome="Bruno", cargo="diretor")]
    with patch("src.bot.handlers.start.UserService.get_by_chat_id", return_value=None):
        with patch("src.bot.handlers.start.UserService.get_unlinked_users", return_value=mock_users):
            from src.bot.handlers.start import start_command
            await start_command(update, context)
            update.message.reply_text.assert_called_once()
            call_text = update.message.reply_text.call_args[0][0]
            assert "Quem é você?" in call_text
```

> Nota: Com `asyncio_mode = auto` no `pytest.ini`, **não é necessário** o decorator `@pytest.mark.asyncio` — funções `async def` nos testes são detectadas automaticamente.

- [ ] **Step 5.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_start_handler.py -v
```
Esperado: FAIL — ImportError

- [ ] **Step 5.3: Implementar keyboards.py**

```python
# src/bot/keyboards.py
from telegram import InlineKeyboardButton, InlineKeyboardMarkup
from typing import List
from src.models.user import User
from src.bot.config import Config

def menu_principal(user_nome: str) -> InlineKeyboardMarkup:
    keyboard = [
        [InlineKeyboardButton("📅 Agendar Reunião", callback_data="menu_agendar")],
        [InlineKeyboardButton("📋 Minhas Reuniões", callback_data="menu_listar")],
        [InlineKeyboardButton("❌ Cancelar Reunião", callback_data="menu_cancelar")],
    ]
    return InlineKeyboardMarkup(keyboard)

def selecionar_usuario(users: List[User]) -> InlineKeyboardMarkup:
    keyboard = [
        [InlineKeyboardButton(
            f"{u.nome} — {Config.CARGOS.get(u.cargo, u.cargo)}",
            callback_data=f"select_user_{u.id}"
        )]
        for u in users
    ]
    return InlineKeyboardMarkup(keyboard)

def selecionar_participantes(users: List[User], selecionados: List[str]) -> InlineKeyboardMarkup:
    keyboard = []
    for u in users:
        check = "✅" if u.id in selecionados else "⬜"
        keyboard.append([InlineKeyboardButton(
            f"{check} {u.nome}",
            callback_data=f"toggle_participant_{u.id}"
        )])
    keyboard.append([InlineKeyboardButton("✔️ Confirmar", callback_data="confirm_participants")])
    return InlineKeyboardMarkup(keyboard)
```

- [ ] **Step 5.4: Implementar start.py**

```python
# src/bot/handlers/start.py
from telegram import Update
from telegram.ext import ContextTypes
from src.services.user_service import UserService
from src.bot.keyboards import menu_principal, selecionar_usuario

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    user = UserService.get_by_chat_id(chat_id)

    if user:
        await update.message.reply_text(
            f"👋 Olá, *{user.nome}*! O que deseja fazer hoje?",
            parse_mode="Markdown",
            reply_markup=menu_principal(user.nome)
        )
    else:
        unlinked = UserService.get_unlinked_users()
        if not unlinked:
            await update.message.reply_text(
                "⚠️ Todos os usuários já estão registrados. Fale com o administrador."
            )
            return
        await update.message.reply_text(
            "👋 Bem-vindo ao *Agenda Bot*!\n\n"
            "🔍 Quem é você? Selecione seu nome abaixo:",
            parse_mode="Markdown",
            reply_markup=selecionar_usuario(unlinked)
        )

async def button_select_user(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if not query.data.startswith("select_user_"):
        return

    user_id = query.data.replace("select_user_", "")
    chat_id = update.effective_chat.id

    success = UserService.link_chat_id(user_id, chat_id)
    user = UserService.get_by_id(user_id)

    if success and user:
        await query.edit_message_text(
            f"✅ Identidade confirmada! Olá, *{user.nome}*!\n\n"
            f"Seu cargo: *{user.cargo}*\n\n"
            "Use /start para acessar o menu principal.",
            parse_mode="Markdown"
        )
    else:
        await query.edit_message_text("❌ Erro ao registrar. Tente novamente com /start.")

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "📖 *Comandos disponíveis:*\n\n"
        "/start — Menu principal\n"
        "/agendar — Agendar nova reunião\n"
        "/reunioes — Listar suas reuniões\n"
        "/cancelar — Cancelar uma reunião\n"
        "/help — Esta mensagem",
        parse_mode="Markdown"
    )
```

- [ ] **Step 5.5: Rodar testes**

```bash
pytest tests/test_start_handler.py -v
```
Esperado: 2 PASS

- [ ] **Step 5.6: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/start.py telegram-agenda-bot/src/bot/keyboards.py telegram-agenda-bot/tests/test_start_handler.py
git commit -m "feat: handler /start com onboarding e vinculação de usuário"
```

---

## Task 6: Bot Main — Registrar Handlers e Inicializar

**Files:**
- Create: `src/bot/main.py`

- [ ] **Step 6.1: Implementar main.py**

```python
# src/bot/main.py
import logging
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
)
from src.bot.config import Config
from src.bot.handlers.start import start_command, button_select_user, help_command

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO
)

def main():
    Config.validate()

    app = Application.builder().token(Config.TELEGRAM_TOKEN).build()

    # Handlers de comando
    app.add_handler(CommandHandler("start", start_command))
    app.add_handler(CommandHandler("help", help_command))

    # Handlers de callback (botões inline)
    app.add_handler(CallbackQueryHandler(button_select_user, pattern="^select_user_"))

    print("🤖 Bot iniciado! Aguardando mensagens...")
    app.run_polling()

if __name__ == "__main__":
    main()
```

- [ ] **Step 6.2: Criar .env com valores reais e testar o bot manualmente**

```bash
cd telegram-agenda-bot
cp .env.example .env
# Editar .env com token real do BotFather e credenciais Supabase
python -m src.bot.main
```

Esperado: Bot online. Enviar `/start` no Telegram → recebe lista de usuários para se identificar → selecionar nome → confirmação exibida.

- [ ] **Step 6.3: Commit**

```bash
git add telegram-agenda-bot/src/bot/main.py
git commit -m "feat: entry point do bot com handlers registrados"
```

---

## Task 7: Rodar Suíte Completa de Testes

- [ ] **Step 7.1: Rodar todos os testes**

```bash
cd telegram-agenda-bot
pytest tests/ -v --tb=short
```
Esperado: todos PASS

- [ ] **Step 7.2: Commit final do Plano 1**

```bash
git add .
git commit -m "test: suíte completa passando — Plano 1 concluído"
```

---

## ✅ Critérios de Conclusão do Plano 1

- [ ] Bot responde ao `/start`
- [ ] Usuário novo vê lista dos 5 colegas e se identifica
- [ ] Usuário já registrado vê o menu principal
- [ ] Todos os testes passam (`pytest tests/ -v`)
- [ ] Schema do banco criado no Supabase
- [ ] `docker-compose.yml` funcional

---

## Próximos Planos

| Plano | Conteúdo |
|-------|----------|
| **Plano 2** | Agendamento de reuniões + Google Calendar individual por usuário |
| **Plano 3** | Integração com Trello (card por reunião, board por mês) |
| **Plano 4** | Resumos de reuniões com IA (Claude API) + distribuição via Telegram |
