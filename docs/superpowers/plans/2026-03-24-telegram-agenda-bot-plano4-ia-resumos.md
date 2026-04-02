# Telegram Agenda Bot — Plano 4: IA com Claude API (Resumos, Tarefas e Agenda Natural)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Integrar Claude API ao bot para extrair tarefas automaticamente de texto livre, gerar resumos profissionais de reuniões, distribuí-los por Telegram e e-mail (Resend), e interpretar comandos de agenda em linguagem natural.

**Architecture:** Um novo módulo `src/services/ai_service.py` encapsula todas as chamadas ao Anthropic SDK, retornando objetos Python tipados. Os handlers de Telegram orquestram os fluxos via `ConversationHandler`: recebem texto bruto do usuário, chamam o `AIService`, exibem prévia para confirmação e, só após OK explícito, persistem no Supabase e/ou criam cards no Trello/eventos no Calendar. O envio de e-mail para convidados externos usa a API REST do Resend via `httpx`. Nenhuma chamada real à Claude API ou serviços externos ocorre nos testes — todos são substituídos por `unittest.mock`.

**Tech Stack:** Python 3.11+, python-telegram-bot 20.x, anthropic>=0.25.0, httpx>=0.27.0, supabase==2.3.0, python-dotenv, pytest==7.4.0, pytest-asyncio==0.23.0, pytest-mock==3.12.0

> **Nota de Paths:** Todos os caminhos de arquivo nos cabeçalhos das Tasks são **relativos ao diretório `telegram-agenda-bot/`**. Antes de iniciar, certifique-se de que o working directory é `telegram-agenda-bot/`. Os comandos `git` devem ser executados na raiz do repositório pai.

---

## Estrutura de Arquivos

```
telegram-agenda-bot/
├── src/
│   ├── bot/
│   │   ├── handlers/
│   │   │   ├── ai_tasks.py          # NOVO — /tarefas: extração de tarefas via IA
│   │   │   ├── ai_summary.py        # NOVO — /resumo e fluxo de geração de resumo
│   │   │   └── ai_agenda.py         # NOVO — linguagem natural para Google Calendar
│   │   └── keyboards.py             # MODIFICAR — adicionar teclados de confirmação IA
│   ├── services/
│   │   ├── ai_service.py            # NOVO — wrapper Anthropic SDK (Claude API)
│   │   └── email_service.py         # NOVO — envio via Resend API (httpx)
│   └── models/
│       ├── task_extraction.py       # NOVO — dataclass ExtractedTask, TaskExtractionResult
│       └── summary.py               # NOVO — dataclass MeetingSummary
├── tests/
│   ├── test_ai_service.py           # NOVO
│   ├── test_email_service.py        # NOVO
│   ├── test_ai_tasks_handler.py     # NOVO
│   ├── test_ai_summary_handler.py   # NOVO
│   └── test_ai_agenda_handler.py    # NOVO
└── requirements.txt                 # MODIFICAR — adicionar anthropic, httpx
```

---

## Task 1: Dependências e Variáveis de Ambiente

**Files:**
- Modify: `requirements.txt`
- Modify: `.env.example`

- [ ] **Step 1.1: Atualizar requirements.txt**

```txt
python-telegram-bot==20.7
supabase==2.3.0
python-dotenv==1.0.0
pytest==7.4.0
pytest-asyncio==0.23.0
pytest-mock==3.12.0
anthropic>=0.25.0
httpx>=0.27.0
```

- [ ] **Step 1.2: Atualizar .env.example com novas chaves**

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

# Plano 4: Claude API
ANTHROPIC_API_KEY=sk-ant-...

# Plano 4: Resend (e-mail)
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=bot@suaempresa.com.br
```

- [ ] **Step 1.3: Atualizar src/bot/config.py para incluir novas chaves**

Abrir `src/bot/config.py` e adicionar os campos abaixo **dentro da classe `Config`** (após `SUPABASE_KEY`):

```python
    # Plano 4
    ANTHROPIC_API_KEY: str = os.getenv("ANTHROPIC_API_KEY", "")
    RESEND_API_KEY: str = os.getenv("RESEND_API_KEY", "")
    RESEND_FROM_EMAIL: str = os.getenv("RESEND_FROM_EMAIL", "bot@empresa.com.br")
    CLAUDE_MODEL: str = "claude-opus-4-5"
```

Também atualizar o método `validate()` para verificar a chave Anthropic:

```python
    @classmethod
    def validate(cls):
        assert cls.TELEGRAM_TOKEN, "TELEGRAM_BOT_TOKEN não configurado"
        assert cls.SUPABASE_URL, "SUPABASE_URL não configurado"
        assert cls.SUPABASE_KEY, "SUPABASE_KEY não configurado"
        assert cls.ANTHROPIC_API_KEY, "ANTHROPIC_API_KEY não configurado"
```

- [ ] **Step 1.4: Instalar novas dependências**

```bash
cd telegram-agenda-bot
pip install -r requirements.txt
```

- [ ] **Step 1.5: Commit**

```bash
git add telegram-agenda-bot/requirements.txt telegram-agenda-bot/.env.example telegram-agenda-bot/src/bot/config.py
git commit -m "chore: adicionar dependências anthropic e httpx para Plano 4"
```

---

## Task 2: Modelos de Dados para IA

**Files:**
- Create: `src/models/task_extraction.py`
- Create: `src/models/summary.py`

- [ ] **Step 2.1: Criar task_extraction.py**

```python
# src/models/task_extraction.py
from dataclasses import dataclass, field
from typing import Optional, List
from datetime import date


@dataclass
class ExtractedTask:
    """Uma tarefa extraída do texto pelo Claude."""
    descricao: str
    responsavel: str          # Nome como mencionado no texto (ex: "Marcos")
    prazo_texto: str          # Prazo como interpretado (ex: "30/04", "próxima semana")
    prazo_date: Optional[date] = None  # Prazo parseado para date, se possível
    responsavel_user_id: Optional[str] = None  # UUID do usuário no banco, preenchido após match

    def __str__(self) -> str:
        prazo = self.prazo_date.strftime("%d/%m/%Y") if self.prazo_date else self.prazo_texto
        return f"• *{self.descricao}*\n  Responsável: {self.responsavel} | Prazo: {prazo}"


@dataclass
class TaskExtractionResult:
    """Resultado completo da extração de tarefas pelo Claude."""
    tarefas: List[ExtractedTask] = field(default_factory=list)
    texto_original: str = ""
    sucesso: bool = True
    erro: Optional[str] = None

    @property
    def tem_tarefas(self) -> bool:
        return len(self.tarefas) > 0

    def formatar_preview(self) -> str:
        """Formata as tarefas para exibição de confirmação no Telegram."""
        if not self.tem_tarefas:
            return "Nenhuma tarefa encontrada no texto."
        linhas = ["*Tarefas extraídas:*\n"]
        for i, t in enumerate(self.tarefas, 1):
            linhas.append(f"{i}. {t}")
        linhas.append("\nDeseja criar essas tarefas no Trello?")
        return "\n".join(linhas)
```

- [ ] **Step 2.2: Criar summary.py**

```python
# src/models/summary.py
from dataclasses import dataclass, field
from typing import Optional, List
from datetime import datetime


@dataclass
class MeetingSummary:
    """Resumo de reunião gerado pelo Claude."""
    meeting_id: str
    conteudo_formatado: str       # Resumo profissional em Markdown
    pontos_principais: List[str] = field(default_factory=list)
    decisoes: List[str] = field(default_factory=list)
    proximos_passos: List[str] = field(default_factory=list)
    gerado_em: Optional[datetime] = None
    gerado_por_ia: bool = True

    def formatar_telegram(self) -> str:
        """Formata para envio via Telegram (parse_mode=Markdown)."""
        return self.conteudo_formatado

    def formatar_email_html(self, titulo_reuniao: str) -> str:
        """Formata como HTML simples para envio por e-mail."""
        html_lines = [
            f"<h2>Resumo: {titulo_reuniao}</h2>",
            "<hr>",
            # Converte Markdown básico para HTML
            self.conteudo_formatado
                .replace("**", "<strong>", 1)  # Será tratado em loop completo
                .replace("\n\n", "</p><p>")
                .replace("\n", "<br>"),
        ]
        return (
            "<html><body style='font-family:Arial,sans-serif;max-width:600px;margin:auto'>"
            f"<p>{''.join(html_lines)}</p>"
            "</body></html>"
        )
```

- [ ] **Step 2.3: Commit**

```bash
git add telegram-agenda-bot/src/models/task_extraction.py telegram-agenda-bot/src/models/summary.py
git commit -m "feat: dataclasses ExtractedTask e MeetingSummary para Plano 4"
```

---

## Task 3: AIService — Wrapper do Anthropic SDK

**Files:**
- Create: `tests/test_ai_service.py`
- Create: `src/services/ai_service.py`

- [ ] **Step 3.1: Escrever testes com mock da API do Claude**

```python
# tests/test_ai_service.py
import pytest
import json
from unittest.mock import MagicMock, patch
from datetime import date


# ---- Fixtures ----

@pytest.fixture
def mock_anthropic_client():
    """Substitui anthropic.Anthropic para evitar chamadas reais à API."""
    with patch("src.services.ai_service.anthropic.Anthropic") as MockClass:
        mock_instance = MagicMock()
        MockClass.return_value = mock_instance
        yield mock_instance


def make_claude_response(content_text: str):
    """Cria um objeto response fake no formato do SDK Anthropic."""
    mock_resp = MagicMock()
    mock_resp.content = [MagicMock(text=content_text)]
    return mock_resp


# ---- Testes de extração de tarefas ----

def test_extract_tasks_sucesso(mock_anthropic_client):
    payload = json.dumps({
        "tarefas": [
            {
                "descricao": "Enviar proposta comercial",
                "responsavel": "Marcos",
                "prazo_texto": "30/04/2026"
            },
            {
                "descricao": "Aprovar orçamento",
                "responsavel": "Ursula",
                "prazo_texto": "02/05/2026"
            }
        ]
    })
    mock_anthropic_client.messages.create.return_value = make_claude_response(payload)

    from src.services.ai_service import AIService
    result = AIService.extract_tasks(
        "Marcos envia proposta até 30/04, Ursula aprova até 02/05",
        data_referencia=date(2026, 4, 1)
    )

    assert result.sucesso is True
    assert result.tem_tarefas is True
    assert len(result.tarefas) == 2
    assert result.tarefas[0].responsavel == "Marcos"
    assert result.tarefas[1].responsavel == "Ursula"
    assert result.tarefas[0].descricao == "Enviar proposta comercial"


def test_extract_tasks_sem_tarefas(mock_anthropic_client):
    payload = json.dumps({"tarefas": []})
    mock_anthropic_client.messages.create.return_value = make_claude_response(payload)

    from src.services.ai_service import AIService
    result = AIService.extract_tasks("Hoje está fazendo calor.")

    assert result.sucesso is True
    assert result.tem_tarefas is False


def test_extract_tasks_resposta_invalida_do_claude(mock_anthropic_client):
    """Claude retorna JSON malformado — deve capturar e retornar erro."""
    mock_anthropic_client.messages.create.return_value = make_claude_response("resposta inválida")

    from src.services.ai_service import AIService
    result = AIService.extract_tasks("algum texto")

    assert result.sucesso is False
    assert result.erro is not None


# ---- Testes de geração de resumo ----

def test_generate_summary_sucesso(mock_anthropic_client):
    resumo_texto = (
        "**Resumo da Reunião**\n\n"
        "**Pontos principais:**\n- Discussão do orçamento Q2\n\n"
        "**Decisões:**\n- Aprovado aumento de 15%\n\n"
        "**Próximos passos:**\n- Marcos envia proposta até 30/04"
    )
    mock_anthropic_client.messages.create.return_value = make_claude_response(resumo_texto)

    from src.services.ai_service import AIService
    summary = AIService.generate_meeting_summary(
        notas_brutas="falamos sobre orçamento, aprovamos 15%, marcos vai mandar proposta",
        titulo_reuniao="Reunião Q2",
        participantes=["Bruno", "Marcos", "Ursula"],
        meeting_id="uuid-meeting-1"
    )

    assert summary.gerado_por_ia is True
    assert "Resumo" in summary.conteudo_formatado
    assert summary.meeting_id == "uuid-meeting-1"


# ---- Testes de interpretação de agenda natural ----

def test_parse_natural_agenda_evento_pessoal(mock_anthropic_client):
    payload = json.dumps({
        "intencao": "criar_evento",
        "titulo": "Bloqueio pessoal",
        "data_inicio": "2026-03-25T08:00:00",
        "data_fim": "2026-03-25T12:00:00",
        "calendario": "pessoal",
        "participantes": []
    })
    mock_anthropic_client.messages.create.return_value = make_claude_response(payload)

    from src.services.ai_service import AIService
    result = AIService.parse_natural_agenda(
        texto="bloqueia amanhã de manhã",
        data_referencia=date(2026, 3, 24),
        usuario_nome="André"
    )

    assert result["intencao"] == "criar_evento"
    assert result["calendario"] == "pessoal"


def test_parse_natural_agenda_verificar_disponibilidade(mock_anthropic_client):
    payload = json.dumps({
        "intencao": "verificar_disponibilidade",
        "periodo": "semana_atual",
        "participantes": ["todos"]
    })
    mock_anthropic_client.messages.create.return_value = make_claude_response(payload)

    from src.services.ai_service import AIService
    result = AIService.parse_natural_agenda(
        texto="quando todos estão livres essa semana?",
        data_referencia=date(2026, 3, 24),
        usuario_nome="Bruno"
    )

    assert result["intencao"] == "verificar_disponibilidade"


def test_parse_natural_agenda_json_invalido(mock_anthropic_client):
    mock_anthropic_client.messages.create.return_value = make_claude_response("texto livre sem json")

    from src.services.ai_service import AIService
    result = AIService.parse_natural_agenda(
        texto="não sei o que quero",
        data_referencia=date(2026, 3, 24),
        usuario_nome="Keila"
    )

    assert result["intencao"] == "erro"
    assert "erro" in result
```

- [ ] **Step 3.2: Rodar testes para confirmar falha**

```bash
cd telegram-agenda-bot
pytest tests/test_ai_service.py -v
```
Esperado: `FAIL — ModuleNotFoundError` (ai_service ainda não existe)

- [ ] **Step 3.3: Implementar ai_service.py**

```python
# src/services/ai_service.py
"""
Wrapper do Anthropic SDK (Claude API) para o bot.

Todos os métodos são SÍNCRONOS (não async) — python-telegram-bot >= 20 usa
run_in_executor internamente para I/O bloqueante quando necessário, mas
chamar a API Anthropic de forma síncrona dentro dos handlers é seguro
quando usado com asyncio.to_thread() no handler (veja ai_tasks.py).
"""
import json
import logging
from datetime import date, datetime
from typing import Optional, List

import anthropic

from src.bot.config import Config
from src.models.task_extraction import ExtractedTask, TaskExtractionResult
from src.models.summary import MeetingSummary

logger = logging.getLogger(__name__)

# Prompt base para extração de tarefas
PROMPT_EXTRACAO_TAREFAS = """\
Você é um assistente de produtividade para uma empresa de engenharia.
Extraia TODAS as tarefas mencionadas no texto abaixo.
Para cada tarefa, identifique:
- descricao: o que deve ser feito (frase curta e clara)
- responsavel: nome da pessoa responsável (exatamente como aparece no texto)
- prazo_texto: prazo mencionado (ex: "30/04", "próxima semana", "até amanhã")

Data de referência atual: {data_referencia}

Retorne EXCLUSIVAMENTE um JSON válido no formato:
{{
  "tarefas": [
    {{
      "descricao": "string",
      "responsavel": "string",
      "prazo_texto": "string"
    }}
  ]
}}

Se não houver tarefas, retorne {{"tarefas": []}}.
Não inclua nenhum texto fora do JSON.

Texto para analisar:
{texto}
"""

# Prompt para geração de resumo de reunião
PROMPT_RESUMO_REUNIAO = """\
Você é um assistente executivo profissional especializado em documentar reuniões empresariais.
Crie um resumo profissional e conciso da reunião com base nas notas brutas abaixo.

Reunião: {titulo_reuniao}
Participantes: {participantes}
Data das notas: {data_hoje}

Notas brutas:
{notas_brutas}

Formate o resumo em Markdown usando EXATAMENTE esta estrutura:
**Resumo da Reunião — {titulo_reuniao}**

**Participantes:** {participantes}

**Pontos Principais:**
- [ponto 1]
- [ponto 2]

**Decisões Tomadas:**
- [decisão 1]

**Próximos Passos:**
- [ação com responsável e prazo, se mencionado]

**Observações:**
[observações adicionais relevantes, ou "Nenhuma." se não houver]

Seja objetivo. Não invente informações que não estão nas notas.
Use português brasileiro formal.
"""

# Prompt para interpretação de agenda em linguagem natural
PROMPT_AGENDA_NATURAL = """\
Você é um assistente de agendamento para uma empresa de 5 pessoas: Bruno (Diretor),
Ursula (Financeiro), Marcos (Comercial), André (Engenheiro), Keila (Assistente Técnica).

Data atual: {data_referencia}
Usuário que enviou a mensagem: {usuario_nome}

Interprete a mensagem abaixo e retorne EXCLUSIVAMENTE um JSON válido.

Mensagem: "{texto}"

Possíveis intenções:
- "criar_evento": usuário quer criar um compromisso ou bloquear horário
- "verificar_disponibilidade": usuário quer saber quando alguém está livre
- "listar_eventos": usuário quer ver eventos de um período
- "erro": mensagem incompreensível ou não relacionada a agenda

Para "criar_evento", retorne:
{{
  "intencao": "criar_evento",
  "titulo": "string (título do evento)",
  "data_inicio": "ISO8601 datetime string",
  "data_fim": "ISO8601 datetime string",
  "calendario": "pessoal" | "empresa",
  "participantes": ["nome1", "nome2"]
}}

Para "verificar_disponibilidade", retorne:
{{
  "intencao": "verificar_disponibilidade",
  "periodo": "hoje" | "amanha" | "semana_atual" | "proxima_semana" | "ISO8601 date",
  "participantes": ["nome1"] ou ["todos"]
}}

Para "listar_eventos", retorne:
{{
  "intencao": "listar_eventos",
  "periodo": "hoje" | "amanha" | "semana_atual" | "proxima_semana"
}}

Para "erro", retorne:
{{
  "intencao": "erro",
  "erro": "descrição do problema"
}}

Não inclua nenhum texto fora do JSON.
"""


class AIService:

    @staticmethod
    def _get_client() -> anthropic.Anthropic:
        return anthropic.Anthropic(api_key=Config.ANTHROPIC_API_KEY)

    @staticmethod
    def extract_tasks(
        texto: str,
        data_referencia: Optional[date] = None
    ) -> TaskExtractionResult:
        """
        Extrai tarefas de texto livre usando Claude.
        Retorna TaskExtractionResult com lista de ExtractedTask.
        """
        if data_referencia is None:
            data_referencia = date.today()

        prompt = PROMPT_EXTRACAO_TAREFAS.format(
            texto=texto,
            data_referencia=data_referencia.strftime("%d/%m/%Y")
        )

        try:
            client = AIService._get_client()
            response = client.messages.create(
                model=Config.CLAUDE_MODEL,
                max_tokens=1024,
                messages=[{"role": "user", "content": prompt}]
            )
            raw = response.content[0].text.strip()

            # Remove possível markdown code block se Claude incluir
            if raw.startswith("```"):
                raw = raw.split("```")[1]
                if raw.startswith("json"):
                    raw = raw[4:]
            raw = raw.strip()

            data = json.loads(raw)
            tarefas = []
            for item in data.get("tarefas", []):
                tarefa = ExtractedTask(
                    descricao=item["descricao"],
                    responsavel=item["responsavel"],
                    prazo_texto=item.get("prazo_texto", "Sem prazo"),
                )
                # Tenta parsear prazo_texto como date
                for fmt in ["%d/%m/%Y", "%d/%m/%y", "%Y-%m-%d"]:
                    try:
                        tarefa.prazo_date = datetime.strptime(
                            tarefa.prazo_texto, fmt
                        ).date()
                        break
                    except ValueError:
                        pass
                tarefas.append(tarefa)

            return TaskExtractionResult(
                tarefas=tarefas,
                texto_original=texto,
                sucesso=True
            )

        except json.JSONDecodeError as e:
            logger.error(f"AIService.extract_tasks: JSON inválido do Claude: {e}")
            return TaskExtractionResult(
                texto_original=texto,
                sucesso=False,
                erro=f"Claude retornou resposta não-JSON: {e}"
            )
        except Exception as e:
            logger.error(f"AIService.extract_tasks: erro inesperado: {e}")
            return TaskExtractionResult(
                texto_original=texto,
                sucesso=False,
                erro=str(e)
            )

    @staticmethod
    def generate_meeting_summary(
        notas_brutas: str,
        titulo_reuniao: str,
        participantes: List[str],
        meeting_id: str
    ) -> MeetingSummary:
        """
        Gera resumo profissional de reunião a partir de notas brutas.
        Retorna MeetingSummary com conteúdo formatado em Markdown.
        """
        participantes_str = ", ".join(participantes)
        prompt = PROMPT_RESUMO_REUNIAO.format(
            titulo_reuniao=titulo_reuniao,
            participantes=participantes_str,
            data_hoje=datetime.now().strftime("%d/%m/%Y"),
            notas_brutas=notas_brutas
        )

        try:
            client = AIService._get_client()
            response = client.messages.create(
                model=Config.CLAUDE_MODEL,
                max_tokens=2048,
                messages=[{"role": "user", "content": prompt}]
            )
            conteudo = response.content[0].text.strip()

            return MeetingSummary(
                meeting_id=meeting_id,
                conteudo_formatado=conteudo,
                gerado_em=datetime.now(),
                gerado_por_ia=True
            )

        except Exception as e:
            logger.error(f"AIService.generate_meeting_summary: erro: {e}")
            # Retorna resumo mínimo com as notas brutas em caso de falha
            return MeetingSummary(
                meeting_id=meeting_id,
                conteudo_formatado=f"**Notas da Reunião — {titulo_reuniao}**\n\n{notas_brutas}",
                gerado_em=datetime.now(),
                gerado_por_ia=False
            )

    @staticmethod
    def parse_natural_agenda(
        texto: str,
        data_referencia: Optional[date] = None,
        usuario_nome: str = "Usuário"
    ) -> dict:
        """
        Interpreta texto de linguagem natural relacionado à agenda.
        Retorna um dicionário com 'intencao' e campos adicionais conforme o tipo.
        Em caso de erro, retorna {"intencao": "erro", "erro": "mensagem"}.
        """
        if data_referencia is None:
            data_referencia = date.today()

        prompt = PROMPT_AGENDA_NATURAL.format(
            texto=texto,
            data_referencia=data_referencia.strftime("%d/%m/%Y"),
            usuario_nome=usuario_nome
        )

        try:
            client = AIService._get_client()
            response = client.messages.create(
                model=Config.CLAUDE_MODEL,
                max_tokens=512,
                messages=[{"role": "user", "content": prompt}]
            )
            raw = response.content[0].text.strip()

            if raw.startswith("```"):
                raw = raw.split("```")[1]
                if raw.startswith("json"):
                    raw = raw[4:]
            raw = raw.strip()

            return json.loads(raw)

        except json.JSONDecodeError as e:
            logger.error(f"AIService.parse_natural_agenda: JSON inválido: {e}")
            return {"intencao": "erro", "erro": f"Não foi possível interpretar a mensagem: {e}"}
        except Exception as e:
            logger.error(f"AIService.parse_natural_agenda: erro inesperado: {e}")
            return {"intencao": "erro", "erro": str(e)}
```

- [ ] **Step 3.4: Rodar testes**

```bash
cd telegram-agenda-bot
pytest tests/test_ai_service.py -v
```
Esperado: 7 PASS

- [ ] **Step 3.5: Commit**

```bash
git add telegram-agenda-bot/src/services/ai_service.py telegram-agenda-bot/tests/test_ai_service.py
git commit -m "feat: AIService com Claude API para extração de tarefas, resumos e agenda natural"
```

---

## Task 4: EmailService — Envio via Resend

**Files:**
- Create: `tests/test_email_service.py`
- Create: `src/services/email_service.py`

- [ ] **Step 4.1: Escrever testes com mock do httpx**

```python
# tests/test_email_service.py
import pytest
from unittest.mock import MagicMock, patch


@pytest.fixture
def mock_httpx_post():
    with patch("src.services.email_service.httpx.post") as mock:
        yield mock


def test_send_summary_email_sucesso(mock_httpx_post):
    mock_response = MagicMock()
    mock_response.status_code = 200
    mock_response.json.return_value = {"id": "email-uuid-123"}
    mock_httpx_post.return_value = mock_response

    from src.services.email_service import EmailService
    result = EmailService.send_summary(
        to_emails=["externo@cliente.com"],
        titulo_reuniao="Alinhamento Projeto X",
        summary_html="<h2>Resumo</h2><p>Conteúdo aqui.</p>",
        summary_text="Resumo\n\nConteúdo aqui."
    )

    assert result["sucesso"] is True
    assert result["email_id"] == "email-uuid-123"
    mock_httpx_post.assert_called_once()
    call_kwargs = mock_httpx_post.call_args
    payload = call_kwargs.kwargs.get("json") or call_kwargs[1].get("json")
    assert payload["to"] == ["externo@cliente.com"]
    assert "Alinhamento Projeto X" in payload["subject"]


def test_send_summary_email_falha_api(mock_httpx_post):
    mock_response = MagicMock()
    mock_response.status_code = 422
    mock_response.text = '{"error": "Invalid email"}'
    mock_httpx_post.return_value = mock_response

    from src.services.email_service import EmailService
    result = EmailService.send_summary(
        to_emails=["invalido"],
        titulo_reuniao="Reunião",
        summary_html="<p>teste</p>",
        summary_text="teste"
    )

    assert result["sucesso"] is False
    assert "erro" in result


def test_send_summary_email_multiplos_destinatarios(mock_httpx_post):
    mock_response = MagicMock()
    mock_response.status_code = 200
    mock_response.json.return_value = {"id": "email-multi-456"}
    mock_httpx_post.return_value = mock_response

    from src.services.email_service import EmailService
    result = EmailService.send_summary(
        to_emails=["a@ext.com", "b@ext.com", "c@ext.com"],
        titulo_reuniao="Kickoff Projeto Y",
        summary_html="<p>Resumo do kickoff</p>",
        summary_text="Resumo do kickoff"
    )

    assert result["sucesso"] is True
    payload = mock_httpx_post.call_args.kwargs.get("json") or mock_httpx_post.call_args[1].get("json")
    assert len(payload["to"]) == 3


def test_send_summary_email_sem_destinatarios():
    from src.services.email_service import EmailService
    result = EmailService.send_summary(
        to_emails=[],
        titulo_reuniao="Reunião",
        summary_html="<p>teste</p>",
        summary_text="teste"
    )
    assert result["sucesso"] is False
    assert "destinatários" in result["erro"].lower()
```

- [ ] **Step 4.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_email_service.py -v
```
Esperado: `FAIL — ImportError`

- [ ] **Step 4.3: Implementar email_service.py**

```python
# src/services/email_service.py
"""
Serviço de envio de e-mail via Resend API (https://resend.com).
Usa httpx para chamadas HTTP síncronas — simples e testável com mock.
"""
import logging
from typing import List, Optional

import httpx

from src.bot.config import Config

logger = logging.getLogger(__name__)

RESEND_API_URL = "https://api.resend.com/emails"


class EmailService:

    @staticmethod
    def send_summary(
        to_emails: List[str],
        titulo_reuniao: str,
        summary_html: str,
        summary_text: str,
        reply_to: Optional[str] = None
    ) -> dict:
        """
        Envia o resumo de reunião por e-mail para convidados externos.

        Args:
            to_emails: Lista de endereços de e-mail dos destinatários.
            titulo_reuniao: Título da reunião (usado no assunto).
            summary_html: Corpo do e-mail em HTML.
            summary_text: Corpo do e-mail em texto puro (fallback).
            reply_to: E-mail para resposta (opcional).

        Returns:
            dict com "sucesso" (bool), "email_id" (str) em sucesso,
            ou "erro" (str) em falha.
        """
        if not to_emails:
            return {"sucesso": False, "erro": "Nenhum destinatário informado."}

        if not Config.RESEND_API_KEY:
            logger.warning("RESEND_API_KEY não configurada — e-mail não enviado.")
            return {"sucesso": False, "erro": "RESEND_API_KEY não configurada."}

        assunto = f"[Resumo de Reunião] {titulo_reuniao}"

        payload = {
            "from": Config.RESEND_FROM_EMAIL,
            "to": to_emails,
            "subject": assunto,
            "html": summary_html,
            "text": summary_text,
        }
        if reply_to:
            payload["reply_to"] = reply_to

        headers = {
            "Authorization": f"Bearer {Config.RESEND_API_KEY}",
            "Content-Type": "application/json",
        }

        try:
            response = httpx.post(
                RESEND_API_URL,
                json=payload,
                headers=headers,
                timeout=15.0
            )

            if response.status_code == 200:
                data = response.json()
                logger.info(f"E-mail enviado com sucesso: {data.get('id')} → {to_emails}")
                return {"sucesso": True, "email_id": data.get("id")}
            else:
                logger.error(
                    f"Resend API retornou status {response.status_code}: {response.text}"
                )
                return {
                    "sucesso": False,
                    "erro": f"API Resend retornou HTTP {response.status_code}: {response.text}"
                }

        except httpx.TimeoutException:
            logger.error("Timeout ao chamar Resend API.")
            return {"sucesso": False, "erro": "Timeout ao enviar e-mail."}
        except Exception as e:
            logger.error(f"EmailService: erro inesperado: {e}")
            return {"sucesso": False, "erro": str(e)}
```

- [ ] **Step 4.4: Rodar testes**

```bash
pytest tests/test_email_service.py -v
```
Esperado: 4 PASS

- [ ] **Step 4.5: Commit**

```bash
git add telegram-agenda-bot/src/services/email_service.py telegram-agenda-bot/tests/test_email_service.py
git commit -m "feat: EmailService para envio de resumos por e-mail via Resend API"
```

---

## Task 5: Handler /tarefas — Extração e Criação no Trello

**Files:**
- Create: `tests/test_ai_tasks_handler.py`
- Create: `src/bot/handlers/ai_tasks.py`
- Modify: `src/bot/keyboards.py`

- [ ] **Step 5.1: Adicionar teclados de confirmação em keyboards.py**

Abrir `src/bot/keyboards.py` e adicionar as funções abaixo ao final do arquivo:

```python
from telegram import InlineKeyboardButton, InlineKeyboardMarkup

def confirmar_tarefas() -> InlineKeyboardMarkup:
    """Teclado de confirmação após prévia das tarefas extraídas."""
    return InlineKeyboardMarkup([
        [
            InlineKeyboardButton("✅ Criar no Trello", callback_data="tarefas_confirmar"),
            InlineKeyboardButton("❌ Cancelar", callback_data="tarefas_cancelar"),
        ]
    ])

def confirmar_resumo() -> InlineKeyboardMarkup:
    """Teclado de confirmação após prévia do resumo de reunião."""
    return InlineKeyboardMarkup([
        [
            InlineKeyboardButton("✅ Salvar e Enviar", callback_data="resumo_confirmar"),
            InlineKeyboardButton("✏️ Editar Notas", callback_data="resumo_reeditar"),
            InlineKeyboardButton("❌ Cancelar", callback_data="resumo_cancelar"),
        ]
    ])

def selecionar_reuniao_para_resumo(meetings: list) -> InlineKeyboardMarkup:
    """Lista de reuniões para o usuário escolher qual resumir."""
    keyboard = []
    for m in meetings:
        label = f"{m.titulo} — {m.data_hora.strftime('%d/%m %H:%M')}"
        keyboard.append([InlineKeyboardButton(label, callback_data=f"resumo_meeting_{m.id}")])
    keyboard.append([InlineKeyboardButton("❌ Cancelar", callback_data="resumo_cancelar")])
    return InlineKeyboardMarkup(keyboard)
```

- [ ] **Step 5.2: Escrever testes do handler /tarefas**

```python
# tests/test_ai_tasks_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from src.models.task_extraction import ExtractedTask, TaskExtractionResult


# ---- Fixtures ----

@pytest.fixture
def update_with_text():
    upd = MagicMock()
    upd.effective_chat.id = 12345
    upd.effective_user.id = 12345
    upd.message.text = "/tarefas discutimos orçamento, Marcos envia proposta até 30/04, Ursula aprova até 02/05"
    upd.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def update_callback():
    upd = MagicMock()
    upd.effective_chat.id = 12345
    upd.effective_user.id = 12345
    upd.callback_query = MagicMock()
    upd.callback_query.data = "tarefas_confirmar"
    upd.callback_query.answer = AsyncMock()
    upd.callback_query.edit_message_text = AsyncMock()
    return upd


@pytest.fixture
def context_with_user():
    ctx = MagicMock()
    ctx.user_data = {}
    mock_user = MagicMock()
    mock_user.nome = "Keila"
    mock_user.cargo = "assistente_tec"
    mock_user.id = "uuid-keila"
    ctx.user_data["current_user"] = mock_user
    return ctx


@pytest.fixture
def mock_user_keila():
    u = MagicMock()
    u.nome = "Keila"
    u.cargo = "assistente_tec"
    u.id = "uuid-keila"
    return u


@pytest.fixture
def extraction_result_com_tarefas():
    return TaskExtractionResult(
        tarefas=[
            ExtractedTask(
                descricao="Enviar proposta comercial",
                responsavel="Marcos",
                prazo_texto="30/04/2026"
            ),
            ExtractedTask(
                descricao="Aprovar orçamento",
                responsavel="Ursula",
                prazo_texto="02/05/2026"
            ),
        ],
        texto_original="Marcos envia proposta até 30/04, Ursula aprova até 02/05",
        sucesso=True
    )


# ---- Testes ----

async def test_tarefas_command_exibe_preview(
    update_with_text, context_with_user, mock_user_keila, extraction_result_com_tarefas
):
    """Comando /tarefas exibe prévia das tarefas extraídas e aguarda confirmação."""
    with patch("src.bot.handlers.ai_tasks.UserService.get_by_chat_id", return_value=mock_user_keila):
        with patch("src.bot.handlers.ai_tasks.asyncio.to_thread", new=AsyncMock(return_value=extraction_result_com_tarefas)):
            from src.bot.handlers.ai_tasks import tarefas_command
            await tarefas_command(update_with_text, context_with_user)

    update_with_text.message.reply_text.assert_called_once()
    call_text = update_with_text.message.reply_text.call_args[0][0]
    assert "Marcos" in call_text or "tarefas extraídas" in call_text.lower()


async def test_tarefas_command_sem_texto(update_with_text, context_with_user, mock_user_keila):
    """Comando /tarefas sem texto após o comando exibe instrução de uso."""
    update_with_text.message.text = "/tarefas"
    with patch("src.bot.handlers.ai_tasks.UserService.get_by_chat_id", return_value=mock_user_keila):
        from src.bot.handlers.ai_tasks import tarefas_command
        await tarefas_command(update_with_text, context_with_user)

    call_text = update_with_text.message.reply_text.call_args[0][0]
    assert "texto" in call_text.lower() or "como usar" in call_text.lower()


async def test_tarefas_confirmar_chama_trello(update_callback, context_with_user, extraction_result_com_tarefas):
    """Callback 'tarefas_confirmar' chama TrelloService para criar cards."""
    context_with_user.user_data["pending_tasks"] = extraction_result_com_tarefas

    mock_trello = MagicMock()
    mock_trello.create_card.return_value = {"id": "card-1", "url": "https://trello.com/c/abc"}

    with patch("src.bot.handlers.ai_tasks.TrelloService", return_value=mock_trello):
        with patch("src.bot.handlers.ai_tasks.asyncio.to_thread", new=AsyncMock(return_value={"id": "card-1", "url": "https://trello.com/c/abc"})):
            from src.bot.handlers.ai_tasks import tarefas_callback
            await tarefas_callback(update_callback, context_with_user)

    update_callback.callback_query.edit_message_text.assert_called_once()
    edit_text = update_callback.callback_query.edit_message_text.call_args[0][0]
    assert "criadas" in edit_text.lower() or "trello" in edit_text.lower() or "sucesso" in edit_text.lower()


async def test_tarefas_cancelar(update_callback, context_with_user):
    """Callback 'tarefas_cancelar' encerra o fluxo sem criar cards."""
    update_callback.callback_query.data = "tarefas_cancelar"
    from src.bot.handlers.ai_tasks import tarefas_callback
    await tarefas_callback(update_callback, context_with_user)

    update_callback.callback_query.edit_message_text.assert_called_once()
    edit_text = update_callback.callback_query.edit_message_text.call_args[0][0]
    assert "cancelad" in edit_text.lower()
```

- [ ] **Step 5.3: Rodar testes para confirmar falha**

```bash
pytest tests/test_ai_tasks_handler.py -v
```
Esperado: `FAIL — ImportError`

- [ ] **Step 5.4: Implementar ai_tasks.py**

```python
# src/bot/handlers/ai_tasks.py
"""
Handler para o comando /tarefas.

Fluxo:
1. Usuário digita: /tarefas <notas com tarefas>
2. Bot chama AIService.extract_tasks() em asyncio.to_thread (I/O bloqueante)
3. Bot exibe prévia das tarefas com teclado de confirmação
4. Usuário clica "Criar no Trello" ou "Cancelar"
5. Se confirmado: cria cards no Trello via TrelloService
"""
import asyncio
import logging
from telegram import Update
from telegram.ext import ContextTypes

from src.services.user_service import UserService
from src.services.ai_service import AIService

# TrelloService vem do Plano 3 — importação lazy para não quebrar se não existir
try:
    from src.services.trello_service import TrelloService
except ImportError:
    TrelloService = None

from src.bot.keyboards import confirmar_tarefas

logger = logging.getLogger(__name__)


async def tarefas_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    /tarefas <texto com notas das tarefas>
    Extrai tarefas via IA e exibe prévia para confirmação.
    """
    chat_id = update.effective_chat.id
    user = UserService.get_by_chat_id(chat_id)

    if not user:
        await update.message.reply_text(
            "Você precisa se registrar primeiro. Use /start."
        )
        return

    # Extrai texto após o comando
    full_text = update.message.text or ""
    # Remove "/tarefas" do início (com ou sem @botname)
    parts = full_text.split(None, 1)
    texto = parts[1].strip() if len(parts) > 1 else ""

    if not texto:
        await update.message.reply_text(
            "Como usar:\n"
            "/tarefas <notas da reunião>\n\n"
            "Exemplo:\n"
            "/tarefas Marcos envia proposta até 30/04, Ursula aprova orçamento até 02/05"
        )
        return

    # Informa que está processando
    processing_msg = await update.message.reply_text(
        "Analisando texto com IA... aguarde um momento."
    )

    # Chama a API do Claude em thread separada (é síncrona)
    result = await asyncio.to_thread(AIService.extract_tasks, texto)

    # Remove mensagem de "aguarde"
    try:
        await processing_msg.delete()
    except Exception:
        pass

    if not result.sucesso:
        await update.message.reply_text(
            f"Ocorreu um erro ao processar o texto: {result.erro}\n\n"
            "Tente novamente ou contate o administrador."
        )
        return

    if not result.tem_tarefas:
        await update.message.reply_text(
            "Nenhuma tarefa encontrada no texto.\n\n"
            "Certifique-se de mencionar responsável e prazo. Exemplo:\n"
            "_Marcos envia proposta até 30/04_",
            parse_mode="Markdown"
        )
        return

    # Salva resultado no user_data para usar no callback de confirmação
    context.user_data["pending_tasks"] = result

    preview = result.formatar_preview()
    await update.message.reply_text(
        preview,
        parse_mode="Markdown",
        reply_markup=confirmar_tarefas()
    )


async def tarefas_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    Callback dos botões inline de confirmação de tarefas.
    Dados esperados: "tarefas_confirmar" ou "tarefas_cancelar"
    """
    query = update.callback_query
    await query.answer()

    if query.data == "tarefas_cancelar":
        context.user_data.pop("pending_tasks", None)
        await query.edit_message_text("Criação de tarefas cancelada.")
        return

    if query.data != "tarefas_confirmar":
        return

    result = context.user_data.get("pending_tasks")
    if not result:
        await query.edit_message_text(
            "Sessão expirada. Use /tarefas novamente."
        )
        return

    if TrelloService is None:
        await query.edit_message_text(
            "TrelloService não disponível. Verifique se o Plano 3 foi implementado."
        )
        return

    # Cria cards no Trello para cada tarefa
    criadas = []
    erros = []
    trello = TrelloService()

    for tarefa in result.tarefas:
        try:
            card = await asyncio.to_thread(
                trello.create_card,
                titulo=tarefa.descricao,
                descricao=f"Responsável: {tarefa.responsavel}\nPrazo: {tarefa.prazo_texto}",
                due_date=tarefa.prazo_date.isoformat() if tarefa.prazo_date else None
            )
            criadas.append(f"• {tarefa.descricao} → {card.get('url', 'Trello')}")
        except Exception as e:
            logger.error(f"Erro ao criar card Trello para '{tarefa.descricao}': {e}")
            erros.append(tarefa.descricao)

    context.user_data.pop("pending_tasks", None)

    if criadas:
        msg = f"*{len(criadas)} tarefa(s) criadas no Trello com sucesso!*\n\n"
        msg += "\n".join(criadas)
        if erros:
            msg += f"\n\nFalha ao criar: {', '.join(erros)}"
        await query.edit_message_text(msg, parse_mode="Markdown")
    else:
        await query.edit_message_text(
            "Não foi possível criar as tarefas no Trello. Verifique os logs."
        )
```

- [ ] **Step 5.5: Rodar testes**

```bash
pytest tests/test_ai_tasks_handler.py -v
```
Esperado: 4 PASS

- [ ] **Step 5.6: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/ai_tasks.py telegram-agenda-bot/src/bot/keyboards.py telegram-agenda-bot/tests/test_ai_tasks_handler.py
git commit -m "feat: handler /tarefas com extração de tarefas via Claude e criação no Trello"
```

---

## Task 6: Handler /resumo — Geração e Distribuição de Resumo de Reunião

**Files:**
- Create: `tests/test_ai_summary_handler.py`
- Create: `src/bot/handlers/ai_summary.py`

> Este handler implementa dois fluxos em um único `ConversationHandler`:
> - `/resumo novo` — Gera resumo a partir de notas brutas
> - `/resumo ver` — Exibe resumos de reuniões passadas

- [ ] **Step 6.1: Escrever testes**

```python
# tests/test_ai_summary_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from datetime import datetime, timezone
from src.models.summary import MeetingSummary


# ---- Fixtures ----

@pytest.fixture
def update_start_resumo():
    upd = MagicMock()
    upd.effective_chat.id = 55555
    upd.message.text = "/resumo novo"
    upd.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def update_notas_texto():
    """Simula usuário enviando as notas brutas da reunião."""
    upd = MagicMock()
    upd.effective_chat.id = 55555
    upd.message.text = "discutimos orçamento Q2, aprovamos aumento de 15%, Marcos vai enviar proposta"
    upd.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def update_callback_confirmar():
    upd = MagicMock()
    upd.effective_chat.id = 55555
    upd.callback_query = MagicMock()
    upd.callback_query.data = "resumo_confirmar"
    upd.callback_query.answer = AsyncMock()
    upd.callback_query.edit_message_text = AsyncMock()
    return upd


@pytest.fixture
def mock_meeting():
    m = MagicMock()
    m.id = "uuid-meeting-1"
    m.titulo = "Reunião Q2"
    m.data_hora = datetime(2026, 3, 24, 14, 0, tzinfo=timezone.utc)
    m.participantes = ["uuid-bruno", "uuid-marcos", "uuid-ursula"]
    return m


@pytest.fixture
def mock_summary():
    return MeetingSummary(
        meeting_id="uuid-meeting-1",
        conteudo_formatado=(
            "**Resumo da Reunião — Reunião Q2**\n\n"
            "**Pontos Principais:**\n- Orçamento Q2 aprovado\n\n"
            "**Decisões Tomadas:**\n- Aumento de 15%\n\n"
            "**Próximos Passos:**\n- Marcos envia proposta até 30/04"
        ),
        gerado_por_ia=True,
        gerado_em=datetime(2026, 3, 24, 15, 0, tzinfo=timezone.utc)
    )


@pytest.fixture
def context_resumo(mock_meeting, mock_summary):
    ctx = MagicMock()
    ctx.user_data = {
        "resumo_meeting_id": "uuid-meeting-1",
        "resumo_meeting": mock_meeting,
        "resumo_notas": "discutimos orçamento Q2",
        "resumo_pending": mock_summary,
        "resumo_externos": ["externo@cliente.com"],
    }
    mock_user = MagicMock()
    mock_user.nome = "Keila"
    mock_user.id = "uuid-keila"
    ctx.user_data["current_user"] = mock_user
    return ctx


@pytest.fixture
def mock_user_keila():
    u = MagicMock()
    u.nome = "Keila"
    u.id = "uuid-keila"
    u.cargo = "assistente_tec"
    u.chat_id = 55555
    return u


# ---- Testes ----

async def test_resumo_novo_mostra_lista_reunioes(update_start_resumo, mock_user_keila):
    """Comando /resumo novo mostra lista de reuniões recentes para selecionar."""
    mock_meetings = [
        MagicMock(id="m1", titulo="Reunião Semanal", data_hora=datetime(2026, 3, 24, 10, 0, tzinfo=timezone.utc)),
        MagicMock(id="m2", titulo="Alinhamento Q2", data_hora=datetime(2026, 3, 23, 14, 0, tzinfo=timezone.utc)),
    ]
    ctx = MagicMock()
    ctx.user_data = {}

    with patch("src.bot.handlers.ai_summary.UserService.get_by_chat_id", return_value=mock_user_keila):
        with patch("src.bot.handlers.ai_summary.MeetingService.get_recent_meetings", return_value=mock_meetings):
            from src.bot.handlers.ai_summary import resumo_command
            await resumo_command(update_start_resumo, ctx)

    update_start_resumo.message.reply_text.assert_called_once()
    call_text = update_start_resumo.message.reply_text.call_args[0][0]
    assert "reunião" in call_text.lower() or "selecione" in call_text.lower()


async def test_resumo_gera_e_exibe_preview(update_notas_texto, context_resumo, mock_summary, mock_user_keila):
    """Após receber notas, bot gera resumo via IA e mostra prévia."""
    context_resumo.user_data["resumo_aguardando_notas"] = True
    context_resumo.user_data["current_user"] = mock_user_keila

    with patch("src.bot.handlers.ai_summary.asyncio.to_thread", new=AsyncMock(return_value=mock_summary)):
        with patch("src.bot.handlers.ai_summary.UserService.get_by_chat_id", return_value=mock_user_keila):
            from src.bot.handlers.ai_summary import resumo_receber_notas
            await resumo_receber_notas(update_notas_texto, context_resumo)

    update_notas_texto.message.reply_text.assert_called()
    call_text = update_notas_texto.message.reply_text.call_args[0][0]
    assert "resumo" in call_text.lower() or "Reunião" in call_text


async def test_resumo_confirmar_salva_e_distribui(update_callback_confirmar, context_resumo, mock_user_keila):
    """Confirmação salva no banco e envia para participantes + externos."""
    mock_users_participantes = [
        MagicMock(nome="Bruno", chat_id=11111),
        MagicMock(nome="Marcos", chat_id=22222),
        MagicMock(nome="Ursula", chat_id=33333),
    ]

    with patch("src.bot.handlers.ai_summary.UserService.get_by_id", side_effect=mock_users_participantes):
        with patch("src.bot.handlers.ai_summary.SummaryService.save_summary", return_value=True):
            with patch("src.bot.handlers.ai_summary.EmailService.send_summary", return_value={"sucesso": True, "email_id": "e1"}):
                with patch("src.bot.handlers.ai_summary.asyncio.to_thread", new=AsyncMock(return_value=True)):
                    mock_bot = AsyncMock()
                    update_callback_confirmar.get_bot = MagicMock(return_value=mock_bot)
                    context_resumo.bot = mock_bot
                    context_resumo.bot.send_message = AsyncMock()

                    from src.bot.handlers.ai_summary import resumo_callback
                    await resumo_callback(update_callback_confirmar, context_resumo)

    update_callback_confirmar.callback_query.edit_message_text.assert_called_once()
    edit_text = update_callback_confirmar.callback_query.edit_message_text.call_args[0][0]
    assert "enviado" in edit_text.lower() or "salvo" in edit_text.lower() or "sucesso" in edit_text.lower()


async def test_resumo_ver_exibe_resumo_passado(mock_user_keila):
    """Comando /resumo ver <meeting_id> exibe resumo salvo no banco."""
    upd = MagicMock()
    upd.effective_chat.id = 55555
    upd.message.text = "/resumo ver"
    upd.message.reply_text = AsyncMock()
    ctx = MagicMock()
    ctx.user_data = {}

    mock_meeting = MagicMock(id="m1", titulo="Reunião Q2")
    mock_summary_row = {
        "conteudo": "**Resumo da Reunião — Reunião Q2**\n\nConteúdo aqui.",
        "gerado_por_ia": True,
        "created_at": "2026-03-24T15:00:00Z"
    }

    with patch("src.bot.handlers.ai_summary.UserService.get_by_chat_id", return_value=mock_user_keila):
        with patch("src.bot.handlers.ai_summary.SummaryService.get_summaries_for_user", return_value=[
            (mock_meeting, mock_summary_row)
        ]):
            from src.bot.handlers.ai_summary import resumo_command
            upd.message.text = "/resumo ver"
            await resumo_command(upd, ctx)

    upd.message.reply_text.assert_called_once()
```

- [ ] **Step 6.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_ai_summary_handler.py -v
```
Esperado: `FAIL — ImportError`

- [ ] **Step 6.3: Criar SummaryService em src/services/summary_service.py**

```python
# src/services/summary_service.py
"""
CRUD de resumos de reunião no Supabase.
Tabela: meeting_summaries (id, meeting_id, conteudo, gerado_por_ia, created_at)
"""
import logging
from typing import Optional, List, Tuple
from datetime import datetime

from src.database.supabase_client import get_client
from src.models.summary import MeetingSummary

logger = logging.getLogger(__name__)


class SummaryService:

    @staticmethod
    def save_summary(summary: MeetingSummary) -> bool:
        """Persiste um resumo no banco. Retorna True se bem-sucedido."""
        client = get_client()
        try:
            client.table("meeting_summaries").insert({
                "meeting_id": summary.meeting_id,
                "conteudo": summary.conteudo_formatado,
                "gerado_por_ia": summary.gerado_por_ia,
            }).execute()
            return True
        except Exception as e:
            logger.error(f"SummaryService.save_summary: {e}")
            return False

    @staticmethod
    def get_by_meeting_id(meeting_id: str) -> Optional[dict]:
        """Retorna o resumo mais recente de uma reunião, ou None."""
        client = get_client()
        result = (
            client.table("meeting_summaries")
            .select("*")
            .eq("meeting_id", meeting_id)
            .order("created_at", desc=True)
            .limit(1)
            .execute()
        )
        if result.data:
            return result.data[0]
        return None

    @staticmethod
    def get_summaries_for_user(user_id: str, limit: int = 5) -> List[Tuple]:
        """
        Retorna lista de (meeting_mock, summary_dict) para reuniões
        em que o usuário participou e que têm resumo.
        Retorna lista vazia em caso de erro (para não travar o bot).
        """
        client = get_client()
        try:
            # Busca participações do usuário
            participacoes = (
                client.table("meeting_participants")
                .select("meeting_id")
                .eq("user_id", user_id)
                .execute()
            )
            meeting_ids = [p["meeting_id"] for p in participacoes.data]

            resultados = []
            for mid in meeting_ids[:limit]:
                summary = SummaryService.get_by_meeting_id(mid)
                if summary:
                    meeting_row = (
                        client.table("meetings")
                        .select("id, titulo, data_hora")
                        .eq("id", mid)
                        .execute()
                    )
                    if meeting_row.data:
                        from types import SimpleNamespace
                        from datetime import timezone
                        m = meeting_row.data[0]
                        # Cria objeto simples compatível com o template
                        meeting_obj = SimpleNamespace(
                            id=m["id"],
                            titulo=m["titulo"],
                            data_hora=datetime.fromisoformat(m["data_hora"].replace("Z", "+00:00"))
                        )
                        resultados.append((meeting_obj, summary))
            return resultados
        except Exception as e:
            logger.error(f"SummaryService.get_summaries_for_user: {e}")
            return []
```

- [ ] **Step 6.4: Implementar ai_summary.py**

```python
# src/bot/handlers/ai_summary.py
"""
Handler para /resumo — Geração e visualização de resumos de reunião.

Subcomandos:
  /resumo novo  — Inicia fluxo de geração de resumo via IA
  /resumo ver   — Lista resumos de reuniões passadas

Fluxo "novo":
  1. Bot lista reuniões recentes para o usuário escolher
  2. Bot pede as notas brutas da reunião
  3. IA gera resumo formatado
  4. Bot exibe prévia com opções: Salvar e Enviar / Editar Notas / Cancelar
  5. Se confirmado: salva no banco, envia para participantes (Telegram) e externos (e-mail)
"""
import asyncio
import logging
from telegram import Update
from telegram.ext import ContextTypes

from src.services.user_service import UserService
from src.services.ai_service import AIService
from src.services.email_service import EmailService
from src.services.summary_service import SummaryService
from src.bot.keyboards import confirmar_resumo, selecionar_reuniao_para_resumo

# MeetingService vem dos Planos 2/3
try:
    from src.services.meeting_service import MeetingService
except ImportError:
    MeetingService = None

logger = logging.getLogger(__name__)

# Estados do ConversationHandler (se integrado via ApplicationBuilder)
AGUARDANDO_NOTAS = "resumo_aguardando_notas"


async def resumo_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    /resumo [novo|ver]
    Sem argumento ou "ver": lista resumos passados.
    "novo": inicia fluxo de geração.
    """
    chat_id = update.effective_chat.id
    user = UserService.get_by_chat_id(chat_id)

    if not user:
        await update.message.reply_text("Use /start para se registrar primeiro.")
        return

    context.user_data["current_user"] = user

    full_text = update.message.text or ""
    parts = full_text.split(None, 1)
    subcomando = parts[1].strip().lower() if len(parts) > 1 else "ver"

    if subcomando == "novo":
        if MeetingService is None:
            await update.message.reply_text(
                "MeetingService não disponível. Verifique se os Planos 2/3 foram implementados."
            )
            return
        meetings = MeetingService.get_recent_meetings(limit=8)
        if not meetings:
            await update.message.reply_text(
                "Nenhuma reunião recente encontrada. Agende uma reunião primeiro com /agendar."
            )
            return
        await update.message.reply_text(
            "Selecione a reunião para gerar o resumo:",
            reply_markup=selecionar_reuniao_para_resumo(meetings)
        )
    else:
        # Modo "ver" — lista resumos do usuário
        summaries = SummaryService.get_summaries_for_user(user.id, limit=5)
        if not summaries:
            await update.message.reply_text(
                "Nenhum resumo encontrado.\n\n"
                "Para criar um resumo, use /resumo novo"
            )
            return

        msg_lines = ["*Resumos de Reuniões Recentes:*\n"]
        for meeting_obj, summary_dict in summaries:
            data_str = meeting_obj.data_hora.strftime("%d/%m/%Y")
            gerado = "IA" if summary_dict.get("gerado_por_ia") else "Manual"
            msg_lines.append(
                f"• *{meeting_obj.titulo}* ({data_str}) — gerado por {gerado}\n"
                f"  _{summary_dict['conteudo'][:120]}..._\n"
            )
        await update.message.reply_text(
            "\n".join(msg_lines),
            parse_mode="Markdown"
        )


async def resumo_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    Processa callbacks inline para o fluxo de resumo.
    Dados: "resumo_meeting_<id>", "resumo_confirmar", "resumo_cancelar", "resumo_reeditar"
    """
    query = update.callback_query
    await query.answer()
    data = query.data

    if data == "resumo_cancelar":
        _limpar_estado_resumo(context)
        await query.edit_message_text("Geração de resumo cancelada.")
        return

    if data == "resumo_reeditar":
        context.user_data.pop("resumo_pending", None)
        context.user_data[AGUARDANDO_NOTAS] = True
        await query.edit_message_text(
            "Ok! Envie as notas novamente para gerar um novo resumo."
        )
        return

    if data.startswith("resumo_meeting_"):
        meeting_id = data.replace("resumo_meeting_", "")
        # Carrega reunião do banco
        if MeetingService is None:
            await query.edit_message_text("MeetingService não disponível.")
            return
        meeting = MeetingService.get_by_id(meeting_id)
        if not meeting:
            await query.edit_message_text("Reunião não encontrada.")
            return
        context.user_data["resumo_meeting_id"] = meeting_id
        context.user_data["resumo_meeting"] = meeting
        context.user_data[AGUARDANDO_NOTAS] = True
        await query.edit_message_text(
            f"*Reunião:* {meeting.titulo}\n\n"
            "Envie as notas brutas da reunião agora.\n"
            "Pode ser um texto livre com tudo que foi discutido.",
            parse_mode="Markdown"
        )
        return

    if data == "resumo_confirmar":
        await _confirmar_e_distribuir(update, context)
        return


async def resumo_receber_notas(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    Recebe as notas brutas do usuário (mensagem de texto comum).
    Só é chamado quando context.user_data[AGUARDANDO_NOTAS] == True.
    """
    if not context.user_data.get(AGUARDANDO_NOTAS):
        return  # Não está no fluxo de resumo

    user = context.user_data.get("current_user")
    if not user:
        chat_id = update.effective_chat.id
        user = UserService.get_by_chat_id(chat_id)
        if not user:
            await update.message.reply_text("Use /start para se registrar primeiro.")
            return

    notas = update.message.text or ""
    if len(notas.strip()) < 10:
        await update.message.reply_text(
            "Notas muito curtas. Descreva o que foi discutido na reunião."
        )
        return

    context.user_data["resumo_notas"] = notas
    context.user_data[AGUARDANDO_NOTAS] = False

    processing_msg = await update.message.reply_text(
        "Gerando resumo profissional com IA... aguarde."
    )

    meeting = context.user_data.get("resumo_meeting")
    meeting_id = context.user_data.get("resumo_meeting_id", "")
    titulo = meeting.titulo if meeting else "Reunião"

    # Obtém nomes dos participantes
    participantes_nomes = []
    if meeting and hasattr(meeting, "participantes"):
        for uid in meeting.participantes:
            p = UserService.get_by_id(uid)
            if p:
                participantes_nomes.append(p.nome)
    if not participantes_nomes:
        participantes_nomes = [user.nome]

    summary = await asyncio.to_thread(
        AIService.generate_meeting_summary,
        notas_brutas=notas,
        titulo_reuniao=titulo,
        participantes=participantes_nomes,
        meeting_id=meeting_id
    )

    context.user_data["resumo_pending"] = summary

    try:
        await processing_msg.delete()
    except Exception:
        pass

    preview = (
        f"*Prévia do Resumo:*\n\n"
        f"{summary.conteudo_formatado}\n\n"
        "---\nDeseja salvar e enviar este resumo?"
    )
    await update.message.reply_text(
        preview,
        parse_mode="Markdown",
        reply_markup=confirmar_resumo()
    )


async def _confirmar_e_distribuir(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Salva o resumo no banco e distribui para participantes e externos."""
    query = update.callback_query
    summary = context.user_data.get("resumo_pending")
    meeting = context.user_data.get("resumo_meeting")

    if not summary:
        await query.edit_message_text("Sessão expirada. Use /resumo novo.")
        return

    # 1. Salva no Supabase
    salvo = await asyncio.to_thread(SummaryService.save_summary, summary)

    # 2. Envia para participantes internos via Telegram
    enviados_telegram = 0
    if meeting and hasattr(meeting, "participantes"):
        for uid in meeting.participantes:
            participante = UserService.get_by_id(uid)
            if participante and participante.chat_id:
                try:
                    await context.bot.send_message(
                        chat_id=participante.chat_id,
                        text=(
                            f"*Resumo da Reunião: {meeting.titulo}*\n\n"
                            f"{summary.conteudo_formatado}"
                        ),
                        parse_mode="Markdown"
                    )
                    enviados_telegram += 1
                except Exception as e:
                    logger.error(f"Erro ao enviar Telegram para {participante.nome}: {e}")

    # 3. Envia para convidados externos por e-mail
    externos = context.user_data.get("resumo_externos", [])
    email_result = {"sucesso": False, "erro": "Sem destinatários externos"}
    if externos:
        titulo_reuniao = meeting.titulo if meeting else "Reunião"
        html = summary.formatar_email_html(titulo_reuniao)
        email_result = await asyncio.to_thread(
            EmailService.send_summary,
            to_emails=externos,
            titulo_reuniao=titulo_reuniao,
            summary_html=html,
            summary_text=summary.conteudo_formatado
        )

    _limpar_estado_resumo(context)

    # Monta mensagem de confirmação
    status_linhas = [
        f"{'Salvo no banco.' if salvo else 'Aviso: falha ao salvar no banco.'}",
        f"{enviados_telegram} participante(s) notificado(s) via Telegram.",
    ]
    if externos:
        if email_result.get("sucesso"):
            status_linhas.append(f"E-mail enviado para: {', '.join(externos)}")
        else:
            status_linhas.append(f"Falha no e-mail: {email_result.get('erro', '?')}")

    await query.edit_message_text(
        "*Resumo enviado com sucesso!*\n\n" + "\n".join(status_linhas),
        parse_mode="Markdown"
    )


def _limpar_estado_resumo(context: ContextTypes.DEFAULT_TYPE):
    """Remove todas as chaves de estado do resumo do user_data."""
    for key in [
        "resumo_meeting_id", "resumo_meeting", "resumo_notas",
        "resumo_pending", "resumo_externos", AGUARDANDO_NOTAS
    ]:
        context.user_data.pop(key, None)
```

- [ ] **Step 6.5: Rodar testes**

```bash
pytest tests/test_ai_summary_handler.py -v
```
Esperado: 4 PASS

- [ ] **Step 6.6: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/ai_summary.py telegram-agenda-bot/src/services/summary_service.py telegram-agenda-bot/tests/test_ai_summary_handler.py
git commit -m "feat: handler /resumo com geração via Claude, distribuição por Telegram e e-mail"
```

---

## Task 7: Handler /agenda — Linguagem Natural para Google Calendar

**Files:**
- Create: `tests/test_ai_agenda_handler.py`
- Create: `src/bot/handlers/ai_agenda.py`

- [ ] **Step 7.1: Escrever testes**

```python
# tests/test_ai_agenda_handler.py
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from datetime import date


@pytest.fixture
def update_bloquear():
    upd = MagicMock()
    upd.effective_chat.id = 77777
    upd.message.text = "bloqueia amanhã de manhã"
    upd.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def update_disponibilidade():
    upd = MagicMock()
    upd.effective_chat.id = 77777
    upd.message.text = "quando todos estão livres essa semana?"
    upd.message.reply_text = AsyncMock()
    return upd


@pytest.fixture
def mock_user_andre():
    u = MagicMock()
    u.nome = "André"
    u.id = "uuid-andre"
    u.cargo = "engenheiro"
    u.calendar_id = "andre@empresa.com"
    u.chat_id = 77777
    return u


@pytest.fixture
def context_vazio():
    ctx = MagicMock()
    ctx.user_data = {}
    return ctx


async def test_agenda_natural_criar_evento(update_bloquear, mock_user_andre, context_vazio):
    """Texto 'bloqueia amanhã de manhã' cria evento pessoal no Calendar."""
    parsed_result = {
        "intencao": "criar_evento",
        "titulo": "Bloqueio pessoal",
        "data_inicio": "2026-03-25T08:00:00",
        "data_fim": "2026-03-25T12:00:00",
        "calendario": "pessoal",
        "participantes": []
    }
    mock_cal_result = {"id": "event-abc", "htmlLink": "https://calendar.google.com/e/abc"}

    with patch("src.bot.handlers.ai_agenda.UserService.get_by_chat_id", return_value=mock_user_andre):
        with patch("src.bot.handlers.ai_agenda.asyncio.to_thread", new=AsyncMock(side_effect=[
            parsed_result,   # Primeira chamada: parse_natural_agenda
            mock_cal_result  # Segunda chamada: CalendarService.create_event
        ])):
            from src.bot.handlers.ai_agenda import agenda_natural_handler
            await agenda_natural_handler(update_bloquear, context_vazio)

    update_bloquear.message.reply_text.assert_called()
    call_text = update_bloquear.message.reply_text.call_args[0][0]
    assert "criado" in call_text.lower() or "agendado" in call_text.lower() or "bloqueio" in call_text.lower()


async def test_agenda_natural_verificar_disponibilidade(update_disponibilidade, mock_user_andre, context_vazio):
    """Texto 'quando todos estão livres essa semana?' aciona verificação de disponibilidade."""
    parsed_result = {
        "intencao": "verificar_disponibilidade",
        "periodo": "semana_atual",
        "participantes": ["todos"]
    }
    mock_slots = [
        {"inicio": "2026-03-25T09:00:00Z", "fim": "2026-03-25T10:00:00Z"},
        {"inicio": "2026-03-26T14:00:00Z", "fim": "2026-03-26T15:00:00Z"},
    ]

    with patch("src.bot.handlers.ai_agenda.UserService.get_by_chat_id", return_value=mock_user_andre):
        with patch("src.bot.handlers.ai_agenda.asyncio.to_thread", new=AsyncMock(side_effect=[
            parsed_result,
            mock_slots
        ])):
            from src.bot.handlers.ai_agenda import agenda_natural_handler
            await agenda_natural_handler(update_disponibilidade, context_vazio)

    update_disponibilidade.message.reply_text.assert_called()
    call_text = update_disponibilidade.message.reply_text.call_args[0][0]
    assert "livre" in call_text.lower() or "disponív" in call_text.lower() or "horário" in call_text.lower()


async def test_agenda_natural_intencao_desconhecida(mock_user_andre, context_vazio):
    """Texto sem relação com agenda retorna mensagem de erro amigável."""
    upd = MagicMock()
    upd.effective_chat.id = 77777
    upd.message.text = "qual o preço do dólar hoje?"
    upd.message.reply_text = AsyncMock()

    parsed_result = {
        "intencao": "erro",
        "erro": "Mensagem não relacionada a agenda"
    }

    with patch("src.bot.handlers.ai_agenda.UserService.get_by_chat_id", return_value=mock_user_andre):
        with patch("src.bot.handlers.ai_agenda.asyncio.to_thread", new=AsyncMock(return_value=parsed_result)):
            from src.bot.handlers.ai_agenda import agenda_natural_handler
            await agenda_natural_handler(upd, context_vazio)

    call_text = upd.message.reply_text.call_args[0][0]
    assert "não entendi" in call_text.lower() or "agenda" in call_text.lower() or "ajuda" in call_text.lower()


async def test_agenda_natural_usuario_nao_registrado():
    """Usuário sem registro recebe mensagem para usar /start."""
    upd = MagicMock()
    upd.effective_chat.id = 99999
    upd.message.text = "bloqueia amanhã"
    upd.message.reply_text = AsyncMock()
    ctx = MagicMock()
    ctx.user_data = {}

    with patch("src.bot.handlers.ai_agenda.UserService.get_by_chat_id", return_value=None):
        from src.bot.handlers.ai_agenda import agenda_natural_handler
        await agenda_natural_handler(upd, ctx)

    call_text = upd.message.reply_text.call_args[0][0]
    assert "start" in call_text.lower() or "registrar" in call_text.lower()
```

- [ ] **Step 7.2: Rodar testes para confirmar falha**

```bash
pytest tests/test_ai_agenda_handler.py -v
```
Esperado: `FAIL — ImportError`

- [ ] **Step 7.3: Implementar ai_agenda.py**

```python
# src/bot/handlers/ai_agenda.py
"""
Handler para mensagens de texto livre relacionadas à agenda.

Registrado como MessageHandler com filtros de texto (não-comandos).
A IA interpreta a intenção e delega para o CalendarService (Plano 2).

Intenções suportadas:
  - criar_evento: cria compromisso pessoal no Google Calendar
  - verificar_disponibilidade: consulta horários livres
  - listar_eventos: lista eventos do período solicitado
  - erro: não reconhecido / fora de escopo
"""
import asyncio
import logging
from datetime import date, datetime, timezone

from telegram import Update
from telegram.ext import ContextTypes

from src.services.user_service import UserService
from src.services.ai_service import AIService

# CalendarService vem do Plano 2
try:
    from src.services.calendar_service import CalendarService
except ImportError:
    CalendarService = None

logger = logging.getLogger(__name__)

# Prefixo de contexto: indica que o último comando foi de agenda natural
AGENDA_CTX_KEY = "agenda_ultimo_intento"


async def agenda_natural_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    MessageHandler para texto livre de agenda.
    Detecta intenção via Claude e executa ação correspondente.
    """
    chat_id = update.effective_chat.id
    user = UserService.get_by_chat_id(chat_id)

    if not user:
        await update.message.reply_text(
            "Use /start para se registrar antes de usar comandos de agenda."
        )
        return

    texto = update.message.text or ""
    if not texto.strip():
        return

    # Chama IA para interpretar intenção
    parsed = await asyncio.to_thread(
        AIService.parse_natural_agenda,
        texto=texto,
        data_referencia=date.today(),
        usuario_nome=user.nome
    )

    intencao = parsed.get("intencao", "erro")
    context.user_data[AGENDA_CTX_KEY] = {"texto": texto, "parsed": parsed}

    if intencao == "criar_evento":
        await _handle_criar_evento(update, context, user, parsed)

    elif intencao == "verificar_disponibilidade":
        await _handle_verificar_disponibilidade(update, context, user, parsed)

    elif intencao == "listar_eventos":
        await _handle_listar_eventos(update, context, user, parsed)

    else:
        # intencao == "erro" ou desconhecida
        erro_msg = parsed.get("erro", "")
        await update.message.reply_text(
            "Não entendi o que você quer fazer com a agenda.\n\n"
            "Exemplos do que posso fazer:\n"
            "• _bloqueia amanhã de manhã_\n"
            "• _quando todos estão livres essa semana?_\n"
            "• _quais meus compromissos de hoje?_\n\n"
            "Ou use /help para ver todos os comandos.",
            parse_mode="Markdown"
        )


async def _handle_criar_evento(update, context, user, parsed: dict):
    """Cria evento no Google Calendar pessoal do usuário."""
    if CalendarService is None:
        await update.message.reply_text(
            "CalendarService não disponível. Verifique se o Plano 2 foi implementado."
        )
        return

    titulo = parsed.get("titulo", "Compromisso pessoal")
    data_inicio_str = parsed.get("data_inicio", "")
    data_fim_str = parsed.get("data_fim", "")

    if not data_inicio_str:
        await update.message.reply_text(
            "Não consegui identificar o horário do evento. Pode ser mais específico?\n"
            "Exemplo: _bloqueia amanhã das 9h às 12h_",
            parse_mode="Markdown"
        )
        return

    processing_msg = await update.message.reply_text("Criando evento no seu calendário...")

    try:
        result = await asyncio.to_thread(
            CalendarService.create_event,
            calendar_id=user.calendar_id or "primary",
            titulo=titulo,
            data_inicio=data_inicio_str,
            data_fim=data_fim_str,
            participantes=parsed.get("participantes", [])
        )

        try:
            await processing_msg.delete()
        except Exception:
            pass

        link = result.get("htmlLink", "")
        await update.message.reply_text(
            f"*Evento criado com sucesso!*\n\n"
            f"*{titulo}*\n"
            f"Início: {_formatar_datetime(data_inicio_str)}\n"
            f"Fim: {_formatar_datetime(data_fim_str)}\n"
            + (f"\n[Ver no Google Calendar]({link})" if link else ""),
            parse_mode="Markdown"
        )

    except Exception as e:
        logger.error(f"_handle_criar_evento: {e}")
        try:
            await processing_msg.delete()
        except Exception:
            pass
        await update.message.reply_text(
            "Erro ao criar o evento no calendário. Tente novamente."
        )


async def _handle_verificar_disponibilidade(update, context, user, parsed: dict):
    """Verifica horários livres de participantes."""
    if CalendarService is None:
        await update.message.reply_text(
            "CalendarService não disponível. Verifique se o Plano 2 foi implementado."
        )
        return

    periodo = parsed.get("periodo", "semana_atual")
    participantes_nomes = parsed.get("participantes", ["todos"])

    processing_msg = await update.message.reply_text(
        "Verificando disponibilidade no calendário..."
    )

    try:
        # Mapeia nomes para calendar_ids
        if "todos" in participantes_nomes:
            from src.services.user_service import UserService as US
            todos = US.get_all_active()
            calendar_ids = [u.calendar_id for u in todos if u.calendar_id]
        else:
            from src.services.user_service import UserService as US
            calendar_ids = []
            for nome in participantes_nomes:
                todos = US.get_all_active()
                match = next((u for u in todos if u.nome.lower() == nome.lower()), None)
                if match and match.calendar_id:
                    calendar_ids.append(match.calendar_id)

        slots = await asyncio.to_thread(
            CalendarService.find_free_slots,
            calendar_ids=calendar_ids,
            periodo=periodo
        )

        try:
            await processing_msg.delete()
        except Exception:
            pass

        if not slots:
            await update.message.reply_text(
                f"Não encontrei horários livres comuns para o período solicitado."
            )
            return

        nomes_str = "todos" if "todos" in participantes_nomes else ", ".join(participantes_nomes)
        linhas = [f"*Horários livres para {nomes_str}:*\n"]
        for slot in slots[:5]:  # Limita a 5 opções
            inicio = _formatar_datetime(slot.get("inicio", ""))
            fim = _formatar_datetime(slot.get("fim", ""))
            linhas.append(f"• {inicio} – {fim}")

        await update.message.reply_text(
            "\n".join(linhas),
            parse_mode="Markdown"
        )

    except Exception as e:
        logger.error(f"_handle_verificar_disponibilidade: {e}")
        try:
            await processing_msg.delete()
        except Exception:
            pass
        await update.message.reply_text(
            "Erro ao verificar disponibilidade. Tente novamente."
        )


async def _handle_listar_eventos(update, context, user, parsed: dict):
    """Lista eventos do calendário pessoal do usuário."""
    if CalendarService is None:
        await update.message.reply_text(
            "CalendarService não disponível. Verifique se o Plano 2 foi implementado."
        )
        return

    periodo = parsed.get("periodo", "hoje")

    try:
        eventos = await asyncio.to_thread(
            CalendarService.list_events,
            calendar_id=user.calendar_id or "primary",
            periodo=periodo
        )

        if not eventos:
            await update.message.reply_text(
                f"Nenhum evento encontrado para o período solicitado."
            )
            return

        linhas = [f"*Seus eventos ({periodo.replace('_', ' ')}):*\n"]
        for ev in eventos[:8]:
            inicio = _formatar_datetime(ev.get("start", {}).get("dateTime", ""))
            linhas.append(f"• {inicio} — {ev.get('summary', 'Sem título')}")

        await update.message.reply_text(
            "\n".join(linhas),
            parse_mode="Markdown"
        )

    except Exception as e:
        logger.error(f"_handle_listar_eventos: {e}")
        await update.message.reply_text(
            "Erro ao listar eventos. Tente novamente."
        )


def _formatar_datetime(iso_str: str) -> str:
    """Converte string ISO8601 para formato legível em pt-BR."""
    if not iso_str:
        return "—"
    try:
        # Remove offset para facilitar parse
        dt = datetime.fromisoformat(iso_str.replace("Z", "+00:00"))
        return dt.strftime("%d/%m/%Y %H:%M")
    except ValueError:
        return iso_str
```

- [ ] **Step 7.4: Rodar testes**

```bash
pytest tests/test_ai_agenda_handler.py -v
```
Esperado: 4 PASS

- [ ] **Step 7.5: Commit**

```bash
git add telegram-agenda-bot/src/bot/handlers/ai_agenda.py telegram-agenda-bot/tests/test_ai_agenda_handler.py
git commit -m "feat: handler de linguagem natural para agenda (criar evento, disponibilidade, listar)"
```

---

## Task 8: Integração no Bot Main — Registrar Novos Handlers

**Files:**
- Modify: `src/bot/main.py`

- [ ] **Step 8.1: Atualizar main.py para registrar os novos handlers**

Abrir `src/bot/main.py` e substituir a função `main()` completa pelo código abaixo:

```python
# src/bot/main.py
import logging
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
    MessageHandler,
    filters,
)
from src.bot.config import Config
from src.bot.handlers.start import start_command, button_select_user, help_command

# Plano 4: handlers de IA
from src.bot.handlers.ai_tasks import tarefas_command, tarefas_callback
from src.bot.handlers.ai_summary import (
    resumo_command,
    resumo_callback,
    resumo_receber_notas,
    AGUARDANDO_NOTAS,
)
from src.bot.handlers.ai_agenda import agenda_natural_handler

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO
)


def main():
    Config.validate()

    app = Application.builder().token(Config.TELEGRAM_TOKEN).build()

    # ---- Handlers de comando ----
    app.add_handler(CommandHandler("start", start_command))
    app.add_handler(CommandHandler("help", help_command))

    # Plano 4
    app.add_handler(CommandHandler("tarefas", tarefas_command))
    app.add_handler(CommandHandler("resumo", resumo_command))

    # ---- Handlers de callback (botões inline) ----
    app.add_handler(CallbackQueryHandler(button_select_user, pattern="^select_user_"))

    # Plano 4: callbacks de confirmação
    app.add_handler(CallbackQueryHandler(tarefas_callback, pattern="^tarefas_"))
    app.add_handler(CallbackQueryHandler(resumo_callback, pattern="^resumo_"))

    # ---- MessageHandler para notas brutas de resumo ----
    # Intercepta mensagens de texto quando o usuário está no fluxo de resumo
    async def _resumo_notas_filter(update, context):
        return bool(context.user_data.get(AGUARDANDO_NOTAS))

    app.add_handler(MessageHandler(
        filters.TEXT & ~filters.COMMAND,
        _dispatch_text_handler
    ))

    print("Bot iniciado! Aguardando mensagens...")
    app.run_polling()


async def _dispatch_text_handler(update, context):
    """
    Roteia mensagens de texto para o handler correto:
    - Se em fluxo de resumo: coleta notas brutas
    - Caso contrário: interpreta como linguagem natural de agenda
    """
    if context.user_data.get(AGUARDANDO_NOTAS):
        await resumo_receber_notas(update, context)
    else:
        await agenda_natural_handler(update, context)


if __name__ == "__main__":
    main()
```

- [ ] **Step 8.2: Verificar que o bot inicializa sem erros**

```bash
cd telegram-agenda-bot
# Certifique-se que .env tem ANTHROPIC_API_KEY preenchida
python -c "from src.bot.main import main; print('Import OK')"
```
Esperado: `Import OK`

- [ ] **Step 8.3: Commit**

```bash
git add telegram-agenda-bot/src/bot/main.py
git commit -m "feat: registrar handlers do Plano 4 no main.py"
```

---

## Task 9: Suíte Completa e Cobertura de Testes

**Files:**
- Modify: `pytest.ini` (adicionar cobertura)

- [ ] **Step 9.1: Atualizar pytest.ini para incluir cobertura (opcional mas recomendado)**

```ini
# telegram-agenda-bot/pytest.ini
[pytest]
asyncio_mode = auto
testpaths = tests
addopts = -v --tb=short
```

- [ ] **Step 9.2: Rodar suíte completa do Plano 4**

```bash
cd telegram-agenda-bot
pytest tests/test_ai_service.py tests/test_email_service.py tests/test_ai_tasks_handler.py tests/test_ai_summary_handler.py tests/test_ai_agenda_handler.py -v
```
Esperado: todos PASS (19 testes no total)

- [ ] **Step 9.3: Rodar suíte completa incluindo Planos anteriores**

```bash
cd telegram-agenda-bot
pytest tests/ -v --tb=short
```
Esperado: todos PASS — sem regressões nos testes dos Planos 1, 2 e 3

- [ ] **Step 9.4: Commit final**

```bash
git add telegram-agenda-bot/pytest.ini
git commit -m "test: suíte completa do Plano 4 passando (IA, resumos, tarefas, agenda natural)"
```

---

## Variáveis de Ambiente Necessárias para Produção

Adicionar ao `.env` (nunca ao controle de versão):

```env
# Plano 4 — obrigatório
ANTHROPIC_API_KEY=sk-ant-...          # Obtido em console.anthropic.com
RESEND_API_KEY=re_...                  # Obtido em resend.com/api-keys
RESEND_FROM_EMAIL=bot@suaempresa.com.br  # Deve ser domínio verificado no Resend
```

---

## Criterios de Conclusao do Plano 4

- [ ] `pytest tests/test_ai_service.py -v` — 7 PASS (extract_tasks, generate_summary, parse_natural_agenda)
- [ ] `pytest tests/test_email_service.py -v` — 4 PASS (sucesso, falha, múltiplos destinatários, sem destinatários)
- [ ] `pytest tests/test_ai_tasks_handler.py -v` — 4 PASS (preview, sem texto, confirmar, cancelar)
- [ ] `pytest tests/test_ai_summary_handler.py -v` — 4 PASS (lista reuniões, prévia, confirmar+distribuir, ver)
- [ ] `pytest tests/test_ai_agenda_handler.py -v` — 4 PASS (criar evento, disponibilidade, erro, sem registro)
- [ ] `pytest tests/ -v` — todos PASS sem regressões
- [ ] Comando `/tarefas <texto>` extrai tarefas e exibe prévia antes de criar no Trello
- [ ] Comando `/resumo novo` gera resumo profissional via Claude e o distribui por Telegram para participantes
- [ ] Resumo enviado por e-mail para lista de convidados externos via Resend
- [ ] Comando `/resumo ver` lista resumos de reuniões passadas do usuário
- [ ] Mensagens de texto livre relacionadas à agenda são interpretadas pela IA (criar evento, disponibilidade)
- [ ] Nenhum teste faz chamada real à API Anthropic ou Resend (todos mockados)
- [ ] `ANTHROPIC_API_KEY` e `RESEND_API_KEY` documentadas no `.env.example`

---

## Proximos Planos

| Plano | Conteúdo |
|-------|----------|
| **Plano 5** | Dashboard web (FastAPI + HTMX) para visualização de reuniões, tarefas e resumos |
| **Plano 6** | Notificações proativas: lembretes automáticos 24h/1h antes das reuniões via APScheduler |
| **Plano 7** | Relatórios mensais automáticos (PDF) enviados por e-mail para Bruno (Diretor) |
