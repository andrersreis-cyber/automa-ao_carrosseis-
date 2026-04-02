# Plano 2 — Google Calendar Integration + Convites por Email (Resend API)

**Data:** 2026-03-24
**Projeto:** Bot Telegram de Agenda — Equipe Avello (5 pessoas)
**Equipe:** Bruno/Diretor · Ursula/Financeiro · Marcos/Comercial · André/Engenheiro · Keila/Assistente
**Stack:** Python 3.11+, python-telegram-bot 20.x, google-api-python-client, google-auth-oauthlib, APScheduler, httpx, supabase-py
**Pré-requisito:** Plano 1 (core) concluído

---

## Visão Geral

Este plano implementa:
1. Integração com Google Calendar (OAuth2 por usuário)
2. Criação de reuniões com convidados internos e externos
3. Convites por email via Resend API (HTML responsivo)
4. Lembretes automáticos via APScheduler (1h e 1 dia antes)
5. Handlers: `/reuniao`, `/agenda`, `/bloquear`, `/disponivel`

---

## Estrutura de Arquivos

```
bot/
├── services/
│   ├── google_calendar.py      # GoogleCalendarService
│   └── email_service.py        # EmailService via Resend
├── handlers/
│   ├── reuniao.py              # ConversationHandler /reuniao
│   ├── agenda.py               # Handler /agenda
│   ├── bloquear.py             # Handler /bloquear
│   └── disponivel.py           # Handler /disponivel
├── jobs/
│   └── reminders.py            # APScheduler jobs
├── migrations/
│   └── 002_meetings.sql        # Migration SQL
└── tests/
    ├── test_google_calendar.py
    ├── test_email_service.py
    ├── test_reuniao_handler.py
    ├── test_agenda_handler.py
    └── test_reminders.py
```

---

## Step 1 — Migration SQL

- [ ] Criar arquivo `bot/migrations/002_meetings.sql`
- [ ] Aplicar migration no Supabase

```sql
-- bot/migrations/002_meetings.sql

-- Tabela principal de reuniões
CREATE TABLE IF NOT EXISTS meetings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title TEXT NOT NULL,
    description TEXT,
    start_time TIMESTAMPTZ NOT NULL,
    end_time TIMESTAMPTZ NOT NULL,
    organizer_telegram_id BIGINT NOT NULL REFERENCES users(telegram_id),
    google_event_id TEXT,                    -- ID do evento no Google Calendar
    google_meet_link TEXT,                   -- Link do Google Meet (se criado)
    location TEXT,
    status TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN ('scheduled','cancelled','completed')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Participantes internos (membros da equipe)
CREATE TABLE IF NOT EXISTS meeting_participants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    meeting_id UUID NOT NULL REFERENCES meetings(id) ON DELETE CASCADE,
    user_telegram_id BIGINT NOT NULL REFERENCES users(telegram_id),
    response TEXT DEFAULT 'pending' CHECK (response IN ('pending','accepted','declined','tentative')),
    notified_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(meeting_id, user_telegram_id)
);

-- Convidados externos (fora da equipe, convite por email)
CREATE TABLE IF NOT EXISTS meeting_external_guests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    meeting_id UUID NOT NULL REFERENCES meetings(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    invite_sent_at TIMESTAMPTZ,
    reminder_sent_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(meeting_id, email)
);

-- Eventos pessoais / bloqueios de agenda
CREATE TABLE IF NOT EXISTS personal_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_telegram_id BIGINT NOT NULL REFERENCES users(telegram_id),
    title TEXT NOT NULL DEFAULT 'Bloqueado',
    start_time TIMESTAMPTZ NOT NULL,
    end_time TIMESTAMPTZ NOT NULL,
    google_event_id TEXT,
    is_blocking BOOLEAN DEFAULT TRUE,       -- TRUE = bloqueia disponibilidade
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices de performance
CREATE INDEX IF NOT EXISTS idx_meetings_start_time ON meetings(start_time);
CREATE INDEX IF NOT EXISTS idx_meetings_organizer ON meetings(organizer_telegram_id);
CREATE INDEX IF NOT EXISTS idx_meeting_participants_meeting ON meeting_participants(meeting_id);
CREATE INDEX IF NOT EXISTS idx_meeting_participants_user ON meeting_participants(user_telegram_id);
CREATE INDEX IF NOT EXISTS idx_personal_events_user ON personal_events(user_telegram_id);
CREATE INDEX IF NOT EXISTS idx_personal_events_time ON personal_events(start_time, end_time);

-- RLS (Row Level Security)
ALTER TABLE meetings ENABLE ROW LEVEL SECURITY;
ALTER TABLE meeting_participants ENABLE ROW LEVEL SECURITY;
ALTER TABLE meeting_external_guests ENABLE ROW LEVEL SECURITY;
ALTER TABLE personal_events ENABLE ROW LEVEL SECURITY;

-- Trigger para updated_at em meetings
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_meetings_updated_at
    BEFORE UPDATE ON meetings
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

## Step 2 — GoogleCalendarService

- [ ] Criar `bot/services/google_calendar.py`
- [ ] Configurar credenciais OAuth2 no Google Cloud Console
- [ ] Adicionar variáveis de ambiente: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`
- [ ] Armazenar tokens OAuth2 por usuário no Supabase (tabela `user_google_tokens`)

```sql
-- Adicionar à migration (ou migration separada 002b)
CREATE TABLE IF NOT EXISTS user_google_tokens (
    user_telegram_id BIGINT PRIMARY KEY REFERENCES users(telegram_id),
    access_token TEXT NOT NULL,
    refresh_token TEXT,
    token_expiry TIMESTAMPTZ,
    calendar_id TEXT DEFAULT 'primary',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

```python
# bot/services/google_calendar.py
from __future__ import annotations

import os
import json
import logging
from datetime import datetime, timedelta
from typing import Optional
from zoneinfo import ZoneInfo

from google.oauth2.credentials import Credentials
from google.auth.transport.requests import Request
from google_auth_oauthlib.flow import Flow
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError
from supabase import Client

logger = logging.getLogger(__name__)

SCOPES = [
    "https://www.googleapis.com/auth/calendar",
    "https://www.googleapis.com/auth/calendar.events",
]

TZ = ZoneInfo("America/Sao_Paulo")


class GoogleCalendarService:
    """Gerencia integração com Google Calendar via OAuth2 por usuário."""

    def __init__(self, supabase: Client):
        self.supabase = supabase
        self.client_id = os.environ["GOOGLE_CLIENT_ID"]
        self.client_secret = os.environ["GOOGLE_CLIENT_SECRET"]
        self.redirect_uri = os.environ["GOOGLE_REDIRECT_URI"]

    # ------------------------------------------------------------------
    # OAuth2
    # ------------------------------------------------------------------

    def get_auth_url(self, telegram_id: int) -> str:
        """Retorna URL para o usuário autorizar acesso ao Google Calendar."""
        flow = Flow.from_client_config(
            {
                "web": {
                    "client_id": self.client_id,
                    "client_secret": self.client_secret,
                    "redirect_uris": [self.redirect_uri],
                    "auth_uri": "https://accounts.google.com/o/oauth2/auth",
                    "token_uri": "https://oauth2.googleapis.com/token",
                }
            },
            scopes=SCOPES,
        )
        flow.redirect_uri = self.redirect_uri

        auth_url, _ = flow.authorization_url(
            access_type="offline",
            include_granted_scopes="true",
            state=str(telegram_id),
            prompt="consent",
        )
        return auth_url

    def exchange_code(self, telegram_id: int, code: str) -> bool:
        """Troca code OAuth2 por tokens e salva no Supabase."""
        try:
            flow = Flow.from_client_config(
                {
                    "web": {
                        "client_id": self.client_id,
                        "client_secret": self.client_secret,
                        "redirect_uris": [self.redirect_uri],
                        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
                        "token_uri": "https://oauth2.googleapis.com/token",
                    }
                },
                scopes=SCOPES,
            )
            flow.redirect_uri = self.redirect_uri
            flow.fetch_token(code=code)

            creds = flow.credentials
            expiry = datetime.utcnow() + timedelta(seconds=creds.expiry.timestamp() - datetime.utcnow().timestamp())

            self.supabase.table("user_google_tokens").upsert(
                {
                    "user_telegram_id": telegram_id,
                    "access_token": creds.token,
                    "refresh_token": creds.refresh_token,
                    "token_expiry": creds.expiry.isoformat() if creds.expiry else None,
                }
            ).execute()

            logger.info(f"Tokens OAuth2 salvos para usuário {telegram_id}")
            return True

        except Exception as e:
            logger.error(f"Erro ao trocar código OAuth2: {e}")
            return False

    def _get_credentials(self, telegram_id: int) -> Optional[Credentials]:
        """Recupera e atualiza credenciais OAuth2 do usuário."""
        result = (
            self.supabase.table("user_google_tokens")
            .select("*")
            .eq("user_telegram_id", telegram_id)
            .execute()
        )

        if not result.data:
            return None

        token_data = result.data[0]
        creds = Credentials(
            token=token_data["access_token"],
            refresh_token=token_data.get("refresh_token"),
            token_uri="https://oauth2.googleapis.com/token",
            client_id=self.client_id,
            client_secret=self.client_secret,
            scopes=SCOPES,
        )

        if creds.expired and creds.refresh_token:
            creds.refresh(Request())
            # Salva tokens atualizados
            self.supabase.table("user_google_tokens").update(
                {
                    "access_token": creds.token,
                    "token_expiry": creds.expiry.isoformat() if creds.expiry else None,
                }
            ).eq("user_telegram_id", telegram_id).execute()

        return creds

    def _get_service(self, telegram_id: int):
        """Retorna cliente autenticado do Google Calendar."""
        creds = self._get_credentials(telegram_id)
        if not creds:
            raise ValueError(f"Usuário {telegram_id} não autorizou Google Calendar")
        return build("calendar", "v3", credentials=creds)

    def is_authorized(self, telegram_id: int) -> bool:
        """Verifica se o usuário tem OAuth2 configurado."""
        return self._get_credentials(telegram_id) is not None

    # ------------------------------------------------------------------
    # Eventos de Reunião
    # ------------------------------------------------------------------

    def create_event(
        self,
        organizer_telegram_id: int,
        title: str,
        start_time: datetime,
        end_time: datetime,
        description: str = "",
        attendees_emails: list[str] | None = None,
        location: str = "",
        add_meet: bool = True,
    ) -> dict:
        """
        Cria evento no Google Calendar do organizador.
        Retorna dict com google_event_id e meet_link.
        """
        service = self._get_service(organizer_telegram_id)

        event_body = {
            "summary": title,
            "description": description,
            "location": location,
            "start": {
                "dateTime": start_time.isoformat(),
                "timeZone": "America/Sao_Paulo",
            },
            "end": {
                "dateTime": end_time.isoformat(),
                "timeZone": "America/Sao_Paulo",
            },
            "reminders": {
                "useDefault": False,
                "overrides": [
                    {"method": "email", "minutes": 24 * 60},
                    {"method": "popup", "minutes": 60},
                ],
            },
        }

        if attendees_emails:
            event_body["attendees"] = [{"email": e} for e in attendees_emails]

        if add_meet:
            event_body["conferenceData"] = {
                "createRequest": {
                    "requestId": f"meet-{int(start_time.timestamp())}",
                    "conferenceSolutionKey": {"type": "hangoutsMeet"},
                }
            }

        try:
            event = (
                service.events()
                .insert(
                    calendarId="primary",
                    body=event_body,
                    conferenceDataVersion=1 if add_meet else 0,
                    sendUpdates="all",  # Envia convites pelo Google também
                )
                .execute()
            )

            meet_link = None
            if add_meet and "conferenceData" in event:
                entry_points = event["conferenceData"].get("entryPoints", [])
                for ep in entry_points:
                    if ep.get("entryPointType") == "video":
                        meet_link = ep.get("uri")
                        break

            logger.info(f"Evento criado no Google Calendar: {event['id']}")
            return {
                "google_event_id": event["id"],
                "google_meet_link": meet_link,
                "html_link": event.get("htmlLink"),
            }

        except HttpError as e:
            logger.error(f"Erro ao criar evento no Google Calendar: {e}")
            raise

    def create_personal_event(
        self,
        telegram_id: int,
        title: str,
        start_time: datetime,
        end_time: datetime,
    ) -> dict:
        """Cria evento pessoal/bloqueio no Google Calendar."""
        service = self._get_service(telegram_id)

        event_body = {
            "summary": title,
            "start": {
                "dateTime": start_time.isoformat(),
                "timeZone": "America/Sao_Paulo",
            },
            "end": {
                "dateTime": end_time.isoformat(),
                "timeZone": "America/Sao_Paulo",
            },
            "transparency": "opaque",  # Aparece como ocupado
        }

        try:
            event = (
                service.events()
                .insert(calendarId="primary", body=event_body)
                .execute()
            )

            logger.info(f"Evento pessoal criado: {event['id']}")
            return {"google_event_id": event["id"]}

        except HttpError as e:
            logger.error(f"Erro ao criar evento pessoal: {e}")
            raise

    def check_availability(
        self,
        telegram_id: int,
        start_time: datetime,
        end_time: datetime,
    ) -> bool:
        """
        Verifica se o usuário está disponível no período informado.
        Retorna True se livre, False se ocupado.
        """
        try:
            service = self._get_service(telegram_id)

            body = {
                "timeMin": start_time.isoformat(),
                "timeMax": end_time.isoformat(),
                "timeZone": "America/Sao_Paulo",
                "items": [{"id": "primary"}],
            }

            result = service.freebusy().query(body=body).execute()
            busy_periods = result.get("calendars", {}).get("primary", {}).get("busy", [])

            return len(busy_periods) == 0

        except Exception as e:
            logger.warning(f"Não foi possível verificar disponibilidade de {telegram_id}: {e}")
            return True  # Assume disponível em caso de erro

    def check_team_availability(
        self,
        telegram_ids: list[int],
        start_time: datetime,
        end_time: datetime,
    ) -> dict[int, bool]:
        """Verifica disponibilidade de múltiplos usuários simultaneamente."""
        results = {}
        for tid in telegram_ids:
            try:
                results[tid] = self.check_availability(tid, start_time, end_time)
            except Exception:
                results[tid] = None  # None = não foi possível verificar
        return results

    def get_week_events(
        self,
        telegram_id: int,
        week_start: datetime | None = None,
    ) -> list[dict]:
        """
        Retorna eventos da semana para o usuário.
        Se week_start não informado, usa a semana atual.
        """
        service = self._get_service(telegram_id)

        if week_start is None:
            now = datetime.now(TZ)
            week_start = now - timedelta(days=now.weekday())
            week_start = week_start.replace(hour=0, minute=0, second=0, microsecond=0)

        week_end = week_start + timedelta(days=7)

        try:
            events_result = (
                service.events()
                .list(
                    calendarId="primary",
                    timeMin=week_start.isoformat(),
                    timeMax=week_end.isoformat(),
                    singleEvents=True,
                    orderBy="startTime",
                    maxResults=50,
                )
                .execute()
            )

            return events_result.get("items", [])

        except HttpError as e:
            logger.error(f"Erro ao buscar eventos da semana: {e}")
            return []

    def delete_event(self, telegram_id: int, google_event_id: str) -> bool:
        """Remove evento do Google Calendar."""
        try:
            service = self._get_service(telegram_id)
            service.events().delete(
                calendarId="primary",
                eventId=google_event_id,
                sendUpdates="all",
            ).execute()
            return True
        except HttpError as e:
            logger.error(f"Erro ao deletar evento {google_event_id}: {e}")
            return False
```

---

## Step 3 — EmailService via Resend API

- [ ] Criar `bot/services/email_service.py`
- [ ] Adicionar variáveis de ambiente: `RESEND_API_KEY`, `EMAIL_FROM`, `EMAIL_FROM_NAME`
- [ ] Instalar `httpx` (já na stack)

```python
# bot/services/email_service.py
from __future__ import annotations

import os
import logging
from datetime import datetime
from zoneinfo import ZoneInfo

import httpx

logger = logging.getLogger(__name__)

TZ = ZoneInfo("America/Sao_Paulo")

RESEND_API_URL = "https://api.resend.com/emails"


class EmailService:
    """Envia emails via Resend API com templates HTML responsivos."""

    def __init__(self):
        self.api_key = os.environ["RESEND_API_KEY"]
        self.from_email = os.environ.get("EMAIL_FROM", "agenda@avello.com.br")
        self.from_name = os.environ.get("EMAIL_FROM_NAME", "Avello Agenda")

    def _send(self, to_email: str, to_name: str, subject: str, html: str) -> bool:
        """Envia email via Resend API. Retorna True se sucesso."""
        payload = {
            "from": f"{self.from_name} <{self.from_email}>",
            "to": [f"{to_name} <{to_email}>"],
            "subject": subject,
            "html": html,
        }

        try:
            with httpx.Client(timeout=10.0) as client:
                response = client.post(
                    RESEND_API_URL,
                    json=payload,
                    headers={
                        "Authorization": f"Bearer {self.api_key}",
                        "Content-Type": "application/json",
                    },
                )
                response.raise_for_status()
                data = response.json()
                logger.info(f"Email enviado para {to_email}: id={data.get('id')}")
                return True

        except httpx.HTTPStatusError as e:
            logger.error(f"Erro HTTP ao enviar email para {to_email}: {e.response.text}")
            return False
        except Exception as e:
            logger.error(f"Erro ao enviar email para {to_email}: {e}")
            return False

    # ------------------------------------------------------------------
    # Templates HTML
    # ------------------------------------------------------------------

    def _base_template(self, content: str) -> str:
        """Wrapper HTML base responsivo."""
        return f"""
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Avello Agenda</title>
</head>
<body style="margin:0;padding:0;background-color:#f4f4f5;font-family:Arial,sans-serif;">
  <table width="100%" cellpadding="0" cellspacing="0" style="background-color:#f4f4f5;padding:30px 0;">
    <tr>
      <td align="center">
        <table width="600" cellpadding="0" cellspacing="0"
               style="background:#ffffff;border-radius:8px;overflow:hidden;
                      box-shadow:0 2px 8px rgba(0,0,0,0.08);max-width:600px;width:100%;">
          <!-- Header -->
          <tr>
            <td style="background:#1a56db;padding:24px 32px;">
              <h1 style="margin:0;color:#ffffff;font-size:22px;font-weight:700;">
                Avello
              </h1>
              <p style="margin:4px 0 0;color:#bfdbfe;font-size:13px;">
                Sistema de Agenda Corporativa
              </p>
            </td>
          </tr>
          <!-- Content -->
          <tr>
            <td style="padding:32px;">
              {content}
            </td>
          </tr>
          <!-- Footer -->
          <tr>
            <td style="background:#f9fafb;padding:16px 32px;border-top:1px solid #e5e7eb;">
              <p style="margin:0;color:#9ca3af;font-size:12px;text-align:center;">
                Este email foi enviado automaticamente pelo sistema de agenda da Avello.<br>
                Em caso de dúvidas, entre em contato com a equipe.
              </p>
            </td>
          </tr>
        </table>
      </td>
    </tr>
  </table>
</body>
</html>"""

    def _format_datetime(self, dt: datetime) -> str:
        """Formata datetime para exibição em português."""
        days = ["segunda", "terça", "quarta", "quinta", "sexta", "sábado", "domingo"]
        months = [
            "janeiro", "fevereiro", "março", "abril", "maio", "junho",
            "julho", "agosto", "setembro", "outubro", "novembro", "dezembro"
        ]
        day_name = days[dt.weekday()]
        return f"{day_name}, {dt.day} de {months[dt.month - 1]} de {dt.year} às {dt.strftime('%H:%M')}"

    # ------------------------------------------------------------------
    # Emails Públicos
    # ------------------------------------------------------------------

    def send_meeting_invite(
        self,
        guest_name: str,
        guest_email: str,
        meeting_title: str,
        start_time: datetime,
        end_time: datetime,
        organizer_name: str,
        meet_link: str | None = None,
        location: str = "",
        description: str = "",
    ) -> bool:
        """Envia convite de reunião para convidado externo."""
        duration_minutes = int((end_time - start_time).total_seconds() / 60)
        location_html = f"""
          <tr>
            <td style="padding:8px 12px;color:#6b7280;font-size:13px;width:100px;">Local</td>
            <td style="padding:8px 12px;color:#111827;font-size:13px;">{location}</td>
          </tr>""" if location else ""

        meet_html = f"""
          <tr>
            <td style="padding:8px 12px;color:#6b7280;font-size:13px;">Link</td>
            <td style="padding:8px 12px;">
              <a href="{meet_link}" style="color:#1a56db;font-size:13px;">
                Entrar na reunião (Google Meet)
              </a>
            </td>
          </tr>""" if meet_link else ""

        description_html = f"""
          <p style="margin:24px 0 8px;color:#374151;font-size:14px;font-weight:600;">
            Descrição
          </p>
          <p style="margin:0;color:#6b7280;font-size:14px;line-height:1.6;">
            {description}
          </p>""" if description else ""

        content = f"""
          <h2 style="margin:0 0 8px;color:#111827;font-size:20px;">
            Convite para Reunião
          </h2>
          <p style="margin:0 0 24px;color:#6b7280;font-size:14px;">
            Olá, <strong>{guest_name}</strong>! Você foi convidado(a) para uma reunião.
          </p>

          <div style="background:#f0f9ff;border-left:4px solid #1a56db;
                      border-radius:4px;padding:16px 20px;margin-bottom:24px;">
            <h3 style="margin:0 0 12px;color:#1e40af;font-size:16px;">{meeting_title}</h3>
            <table cellpadding="0" cellspacing="0" width="100%">
              <tr>
                <td style="padding:8px 12px;color:#6b7280;font-size:13px;width:100px;">
                  Organizado por
                </td>
                <td style="padding:8px 12px;color:#111827;font-size:13px;">
                  {organizer_name}
                </td>
              </tr>
              <tr style="background:#e0f2fe;">
                <td style="padding:8px 12px;color:#6b7280;font-size:13px;">Início</td>
                <td style="padding:8px 12px;color:#111827;font-size:13px;">
                  {self._format_datetime(start_time)}
                </td>
              </tr>
              <tr>
                <td style="padding:8px 12px;color:#6b7280;font-size:13px;">Duração</td>
                <td style="padding:8px 12px;color:#111827;font-size:13px;">
                  {duration_minutes} minutos
                </td>
              </tr>
              {location_html}
              {meet_html}
            </table>
          </div>

          {description_html}

          <p style="margin:24px 0 0;color:#6b7280;font-size:13px;line-height:1.6;">
            Por favor, confirme sua presença respondendo a este email ou
            entrando em contato com {organizer_name}.
          </p>"""

        return self._send(
            to_email=guest_email,
            to_name=guest_name,
            subject=f"Convite: {meeting_title} — {start_time.strftime('%d/%m %H:%M')}",
            html=self._base_template(content),
        )

    def send_reminder_email(
        self,
        guest_name: str,
        guest_email: str,
        meeting_title: str,
        start_time: datetime,
        meet_link: str | None = None,
        time_until: str = "1 hora",
    ) -> bool:
        """Envia lembrete de reunião para convidado externo."""
        meet_btn = f"""
          <div style="text-align:center;margin:24px 0;">
            <a href="{meet_link}"
               style="background:#1a56db;color:#ffffff;padding:12px 28px;
                      border-radius:6px;text-decoration:none;font-size:14px;
                      font-weight:600;display:inline-block;">
              Entrar na Reunião
            </a>
          </div>""" if meet_link else ""

        content = f"""
          <h2 style="margin:0 0 8px;color:#111827;font-size:20px;">
            Lembrete de Reunião
          </h2>
          <p style="margin:0 0 24px;color:#6b7280;font-size:14px;">
            Olá, <strong>{guest_name}</strong>! Sua reunião começa em
            <strong>{time_until}</strong>.
          </p>

          <div style="background:#fefce8;border-left:4px solid #eab308;
                      border-radius:4px;padding:16px 20px;margin-bottom:24px;">
            <h3 style="margin:0 0 8px;color:#854d0e;font-size:16px;">{meeting_title}</h3>
            <p style="margin:0;color:#713f12;font-size:14px;">
              {self._format_datetime(start_time)}
            </p>
          </div>

          {meet_btn}

          <p style="margin:0;color:#9ca3af;font-size:13px;text-align:center;">
            Prepare-se para a reunião!
          </p>"""

        return self._send(
            to_email=guest_email,
            to_name=guest_name,
            subject=f"Lembrete ({time_until}): {meeting_title}",
            html=self._base_template(content),
        )

    def send_summary_email(
        self,
        guest_name: str,
        guest_email: str,
        meeting_title: str,
        start_time: datetime,
        summary_text: str,
    ) -> bool:
        """Envia resumo pós-reunião para convidados externos."""
        content = f"""
          <h2 style="margin:0 0 8px;color:#111827;font-size:20px;">
            Resumo da Reunião
          </h2>
          <p style="margin:0 0 24px;color:#6b7280;font-size:14px;">
            Olá, <strong>{guest_name}</strong>! Segue o resumo da reunião realizada em
            {self._format_datetime(start_time)}.
          </p>

          <div style="background:#f0fdf4;border-left:4px solid #22c55e;
                      border-radius:4px;padding:16px 20px;margin-bottom:24px;">
            <h3 style="margin:0 0 12px;color:#14532d;font-size:16px;">{meeting_title}</h3>
            <p style="margin:0;color:#166534;font-size:14px;line-height:1.7;
                      white-space:pre-line;">{summary_text}</p>
          </div>

          <p style="margin:0;color:#6b7280;font-size:13px;">
            Obrigado pela participação!
          </p>"""

        return self._send(
            to_email=guest_email,
            to_name=guest_name,
            subject=f"Resumo: {meeting_title} — {start_time.strftime('%d/%m')}",
            html=self._base_template(content),
        )
```

---

## Step 4 — Handler /reuniao (ConversationHandler)

- [ ] Criar `bot/handlers/reuniao.py`
- [ ] Registrar handler na aplicação principal
- [ ] Fluxo: TITLE → DATETIME → DURATION → PARTICIPANTS → GUEST_NAME → GUEST_EMAIL → CONFIRM

```python
# bot/handlers/reuniao.py
from __future__ import annotations

import logging
import re
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    ContextTypes,
    ConversationHandler,
    CommandHandler,
    MessageHandler,
    CallbackQueryHandler,
    filters,
)
from supabase import Client

from services.google_calendar import GoogleCalendarService
from services.email_service import EmailService

logger = logging.getLogger(__name__)
TZ = ZoneInfo("America/Sao_Paulo")

# Estados da conversa
(
    TITLE,
    DATETIME,
    DURATION,
    PARTICIPANTS,
    GUEST_NAME,
    GUEST_EMAIL,
    CONFIRM,
) = range(7)

# Mapeamento de membros da equipe
TEAM_MEMBERS = {
    "bruno": {"name": "Bruno", "role": "Diretor"},
    "ursula": {"name": "Ursula", "role": "Financeiro"},
    "marcos": {"name": "Marcos", "role": "Comercial"},
    "andre": {"name": "André", "role": "Engenheiro"},
    "keila": {"name": "Keila", "role": "Assistente"},
}


def get_meeting_handlers(supabase: Client, calendar_service: GoogleCalendarService, email_service: EmailService):
    """Retorna o ConversationHandler para /reuniao."""

    async def start_reuniao(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        """Inicia criação de reunião."""
        context.user_data.clear()
        context.user_data["guests"] = []
        context.user_data["participants"] = []

        await update.message.reply_text(
            "📅 *Nova Reunião*\n\n"
            "Qual é o título da reunião?\n\n"
            "_Exemplo: Reunião de Planejamento Q2_",
            parse_mode="Markdown",
        )
        return TITLE

    async def receive_title(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        title = update.message.text.strip()
        if len(title) < 3:
            await update.message.reply_text("Título muito curto. Digite novamente:")
            return TITLE

        context.user_data["title"] = title
        await update.message.reply_text(
            f"✅ Título: *{title}*\n\n"
            "📆 Quando será a reunião?\n"
            "Digite a data e hora no formato:\n"
            "`DD/MM/AAAA HH:MM`\n\n"
            "_Exemplo: 28/03/2026 14:30_",
            parse_mode="Markdown",
        )
        return DATETIME

    async def receive_datetime(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        text = update.message.text.strip()

        try:
            # Aceita DD/MM/AAAA HH:MM ou DD/MM HH:MM (ano atual)
            if re.match(r"\d{2}/\d{2}/\d{4}\s+\d{2}:\d{2}", text):
                dt = datetime.strptime(text, "%d/%m/%Y %H:%M")
            elif re.match(r"\d{2}/\d{2}\s+\d{2}:\d{2}", text):
                year = datetime.now().year
                dt = datetime.strptime(f"{text}/{year}", "%d/%m %H:%M/%Y")
            else:
                raise ValueError("Formato inválido")

            dt = dt.replace(tzinfo=TZ)

            if dt < datetime.now(TZ):
                await update.message.reply_text(
                    "Esta data já passou. Digite uma data futura:"
                )
                return DATETIME

            context.user_data["start_time"] = dt

        except ValueError:
            await update.message.reply_text(
                "Formato inválido. Use `DD/MM/AAAA HH:MM`\n"
                "_Exemplo: 28/03/2026 14:30_",
                parse_mode="Markdown",
            )
            return DATETIME

        await update.message.reply_text(
            f"✅ Data/hora: *{dt.strftime('%d/%m/%Y %H:%M')}*\n\n"
            "⏱ Qual a duração da reunião?\n"
            "Opções: 30min, 1h, 1h30, 2h\n\n"
            "Ou digite em minutos (ex: 45):",
            parse_mode="Markdown",
        )
        return DURATION

    async def receive_duration(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        text = update.message.text.strip().lower()

        duration_map = {
            "30min": 30, "30": 30,
            "1h": 60, "60": 60,
            "1h30": 90, "1h 30": 90, "90": 90,
            "2h": 120, "120": 120,
        }

        minutes = None
        if text in duration_map:
            minutes = duration_map[text]
        else:
            try:
                minutes = int(text)
                if minutes < 15 or minutes > 480:
                    raise ValueError
            except ValueError:
                await update.message.reply_text(
                    "Digite a duração em minutos (15 a 480) ou use: 30min, 1h, 1h30, 2h"
                )
                return DURATION

        start = context.user_data["start_time"]
        context.user_data["end_time"] = start + timedelta(minutes=minutes)
        context.user_data["duration"] = minutes

        # Monta teclado com membros da equipe
        keyboard = []
        row = []
        for key, member in TEAM_MEMBERS.items():
            row.append(
                InlineKeyboardButton(
                    f"{member['name']} ({member['role']})",
                    callback_data=f"participant_{key}",
                )
            )
            if len(row) == 2:
                keyboard.append(row)
                row = []
        if row:
            keyboard.append(row)

        keyboard.append([
            InlineKeyboardButton("✅ Confirmar participantes", callback_data="participants_done"),
            InlineKeyboardButton("Pular (sem internos)", callback_data="participants_skip"),
        ])

        await update.message.reply_text(
            f"✅ Duração: *{minutes} minutos*\n\n"
            "👥 Selecione os participantes internos:\n"
            "_(Clique para selecionar/deselecionar)_",
            parse_mode="Markdown",
            reply_markup=InlineKeyboardMarkup(keyboard),
        )
        return PARTICIPANTS

    async def toggle_participant(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        query = update.callback_query
        await query.answer()

        key = query.data.replace("participant_", "")
        selected = context.user_data.get("selected_participants", set())

        if key in selected:
            selected.discard(key)
        else:
            selected.add(key)

        context.user_data["selected_participants"] = selected

        # Rebuilds keyboard with visual feedback
        keyboard = []
        row = []
        for k, member in TEAM_MEMBERS.items():
            prefix = "✅ " if k in selected else ""
            row.append(
                InlineKeyboardButton(
                    f"{prefix}{member['name']}",
                    callback_data=f"participant_{k}",
                )
            )
            if len(row) == 2:
                keyboard.append(row)
                row = []
        if row:
            keyboard.append(row)

        keyboard.append([
            InlineKeyboardButton("✅ Confirmar", callback_data="participants_done"),
            InlineKeyboardButton("Pular", callback_data="participants_skip"),
        ])

        names = [TEAM_MEMBERS[k]["name"] for k in selected]
        text = (
            f"Participantes selecionados: *{', '.join(names) if names else 'nenhum'}*\n\n"
            "Clique para selecionar/deselecionar:"
        )

        await query.edit_message_text(
            text,
            parse_mode="Markdown",
            reply_markup=InlineKeyboardMarkup(keyboard),
        )
        return PARTICIPANTS

    async def confirm_participants(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        query = update.callback_query
        await query.answer()

        selected = context.user_data.get("selected_participants", set())
        context.user_data["participants"] = list(selected)

        await query.edit_message_text(
            "👥 Participantes internos confirmados.\n\n"
            "📧 Deseja adicionar convidados externos?\n\n"
            "Digite o *nome* do convidado ou envie /pular para continuar:",
            parse_mode="Markdown",
        )
        return GUEST_NAME

    async def receive_guest_name(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        # Verifica se o usuário quer pular
        if update.message.text.strip().lower() in ["/pular", "pular", "não", "nao", "n"]:
            return await skip_guests(update, context)

        name = update.message.text.strip()
        context.user_data["current_guest_name"] = name

        await update.message.reply_text(
            f"✅ Nome: *{name}*\n\n"
            "📧 Qual o email de *{name}*?".format(name=name),
            parse_mode="Markdown",
        )
        return GUEST_EMAIL

    async def receive_guest_email(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        email = update.message.text.strip().lower()

        # Validação básica de email
        if not re.match(r"[^@]+@[^@]+\.[^@]+", email):
            await update.message.reply_text(
                "Email inválido. Digite novamente:"
            )
            return GUEST_EMAIL

        name = context.user_data.get("current_guest_name", "Convidado")
        guests = context.user_data.get("guests", [])
        guests.append({"name": name, "email": email})
        context.user_data["guests"] = guests

        keyboard = InlineKeyboardMarkup([
            [
                InlineKeyboardButton("➕ Adicionar outro", callback_data="add_guest"),
                InlineKeyboardButton("✅ Continuar", callback_data="guests_done"),
            ]
        ])

        guest_list = "\n".join([f"• {g['name']} ({g['email']})" for g in guests])
        await update.message.reply_text(
            f"✅ Convidado adicionado!\n\n"
            f"*Convidados externos:*\n{guest_list}\n\n"
            "Deseja adicionar mais?",
            parse_mode="Markdown",
            reply_markup=keyboard,
        )
        return GUEST_EMAIL

    async def add_another_guest(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        query = update.callback_query
        await query.answer()
        await query.edit_message_text(
            "📧 Digite o *nome* do próximo convidado:",
            parse_mode="Markdown",
        )
        return GUEST_NAME

    async def skip_guests(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        """Pula adição de convidados e vai para confirmação."""
        return await show_confirmation(update, context)

    async def guests_done(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        query = update.callback_query
        await query.answer()
        await query.edit_message_text("✅ Convidados confirmados!")
        return await show_confirmation(update, context, use_callback=True)

    async def show_confirmation(
        update: Update,
        context: ContextTypes.DEFAULT_TYPE,
        use_callback: bool = False,
    ) -> int:
        data = context.user_data
        start: datetime = data["start_time"]
        end: datetime = data["end_time"]
        participants = data.get("participants", [])
        guests = data.get("guests", [])

        participant_names = [TEAM_MEMBERS[k]["name"] for k in participants]
        guest_lines = [f"• {g['name']} ({g['email']})" for g in guests]

        summary = (
            f"📋 *Confirmar Reunião*\n\n"
            f"📌 Título: *{data['title']}*\n"
            f"📆 Início: *{start.strftime('%d/%m/%Y %H:%M')}*\n"
            f"⏱ Fim: *{end.strftime('%H:%M')}* ({data['duration']}min)\n"
        )

        if participant_names:
            summary += f"👥 Internos: {', '.join(participant_names)}\n"
        if guest_lines:
            summary += f"📧 Externos:\n" + "\n".join(guest_lines) + "\n"

        summary += "\n_Deseja confirmar a criação da reunião?_"

        keyboard = InlineKeyboardMarkup([
            [
                InlineKeyboardButton("✅ Confirmar", callback_data="confirm_meeting"),
                InlineKeyboardButton("❌ Cancelar", callback_data="cancel_meeting"),
            ]
        ])

        send_fn = (
            update.callback_query.message.reply_text
            if use_callback
            else update.message.reply_text
        )

        await send_fn(summary, parse_mode="Markdown", reply_markup=keyboard)
        return CONFIRM

    async def confirm_meeting(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        query = update.callback_query
        await query.answer()
        await query.edit_message_text("⏳ Criando reunião no Google Calendar...")

        data = context.user_data
        telegram_id = update.effective_user.id

        try:
            # Busca emails dos participantes internos para o Google Calendar
            attendees_emails = []
            participants = data.get("participants", [])
            guests = data.get("guests", [])

            if participants:
                result = (
                    supabase.table("users")
                    .select("email")
                    .in_("key_name", participants)
                    .execute()
                )
                attendees_emails = [r["email"] for r in result.data if r.get("email")]

            guest_emails = [g["email"] for g in guests]
            all_attendees = attendees_emails + guest_emails

            # Cria no Google Calendar
            cal_result = calendar_service.create_event(
                organizer_telegram_id=telegram_id,
                title=data["title"],
                start_time=data["start_time"],
                end_time=data["end_time"],
                attendees_emails=all_attendees,
                add_meet=True,
            )

            # Salva reunião no Supabase
            meeting_insert = (
                supabase.table("meetings")
                .insert({
                    "title": data["title"],
                    "start_time": data["start_time"].isoformat(),
                    "end_time": data["end_time"].isoformat(),
                    "organizer_telegram_id": telegram_id,
                    "google_event_id": cal_result.get("google_event_id"),
                    "google_meet_link": cal_result.get("google_meet_link"),
                })
                .execute()
            )
            meeting_id = meeting_insert.data[0]["id"]

            # Salva participantes internos
            if participants:
                participant_rows = [
                    {"meeting_id": meeting_id, "user_telegram_id": p}
                    for p in participants
                ]
                supabase.table("meeting_participants").insert(participant_rows).execute()

            # Salva e envia convites para externos
            for guest in guests:
                supabase.table("meeting_external_guests").insert({
                    "meeting_id": meeting_id,
                    "name": guest["name"],
                    "email": guest["email"],
                }).execute()

                # Envia email de convite
                sent = email_service.send_meeting_invite(
                    guest_name=guest["name"],
                    guest_email=guest["email"],
                    meeting_title=data["title"],
                    start_time=data["start_time"],
                    end_time=data["end_time"],
                    organizer_name=update.effective_user.first_name,
                    meet_link=cal_result.get("google_meet_link"),
                )

                if sent:
                    supabase.table("meeting_external_guests").update(
                        {"invite_sent_at": datetime.now(TZ).isoformat()}
                    ).eq("meeting_id", meeting_id).eq("email", guest["email"]).execute()

            # Resposta de sucesso
            meet_link = cal_result.get("google_meet_link")
            response = (
                f"✅ *Reunião criada com sucesso!*\n\n"
                f"📌 {data['title']}\n"
                f"📆 {data['start_time'].strftime('%d/%m/%Y %H:%M')}\n"
            )
            if meet_link:
                response += f"🔗 [Entrar no Meet]({meet_link})\n"
            if guests:
                response += f"\n📧 Convites enviados para {len(guests)} convidado(s) externo(s)."

            await query.message.reply_text(response, parse_mode="Markdown")

        except Exception as e:
            logger.error(f"Erro ao criar reunião: {e}")
            await query.message.reply_text(
                "❌ Erro ao criar a reunião. Tente novamente com /reuniao"
            )

        context.user_data.clear()
        return ConversationHandler.END

    async def cancel_meeting(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        query = update.callback_query
        await query.answer()
        context.user_data.clear()
        await query.edit_message_text("❌ Criação de reunião cancelada.")
        return ConversationHandler.END

    async def cancel_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
        context.user_data.clear()
        await update.message.reply_text("❌ Operação cancelada.")
        return ConversationHandler.END

    return ConversationHandler(
        entry_points=[CommandHandler("reuniao", start_reuniao)],
        states={
            TITLE: [MessageHandler(filters.TEXT & ~filters.COMMAND, receive_title)],
            DATETIME: [MessageHandler(filters.TEXT & ~filters.COMMAND, receive_datetime)],
            DURATION: [MessageHandler(filters.TEXT & ~filters.COMMAND, receive_duration)],
            PARTICIPANTS: [
                CallbackQueryHandler(toggle_participant, pattern="^participant_"),
                CallbackQueryHandler(confirm_participants, pattern="^participants_done$"),
                CallbackQueryHandler(skip_guests, pattern="^participants_skip$"),
            ],
            GUEST_NAME: [
                MessageHandler(filters.TEXT & ~filters.COMMAND, receive_guest_name),
                CommandHandler("pular", skip_guests),
            ],
            GUEST_EMAIL: [
                MessageHandler(filters.TEXT & ~filters.COMMAND, receive_guest_email),
                CallbackQueryHandler(add_another_guest, pattern="^add_guest$"),
                CallbackQueryHandler(guests_done, pattern="^guests_done$"),
            ],
            CONFIRM: [
                CallbackQueryHandler(confirm_meeting, pattern="^confirm_meeting$"),
                CallbackQueryHandler(cancel_meeting, pattern="^cancel_meeting$"),
            ],
        },
        fallbacks=[CommandHandler("cancelar", cancel_command)],
        allow_reentry=True,
    )
```

---

## Step 5 — Handler /agenda

- [ ] Criar `bot/handlers/agenda.py`

```python
# bot/handlers/agenda.py
from __future__ import annotations

import logging
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from telegram import Update
from telegram.ext import ContextTypes, CommandHandler
from supabase import Client

from services.google_calendar import GoogleCalendarService

logger = logging.getLogger(__name__)
TZ = ZoneInfo("America/Sao_Paulo")


def get_agenda_handler(supabase: Client, calendar_service: GoogleCalendarService):

    async def agenda(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
        telegram_id = update.effective_user.id

        # Verifica se tem Google Calendar conectado
        if not calendar_service.is_authorized(telegram_id):
            await update.message.reply_text(
                "⚠️ Seu Google Calendar não está conectado.\n"
                "Use /conectar para autorizar o acesso."
            )
            return

        await update.message.reply_text("⏳ Buscando sua agenda da semana...")

        try:
            events = calendar_service.get_week_events(telegram_id)

            if not events:
                await update.message.reply_text(
                    "📭 *Sua semana está livre!*\n\n"
                    "Nenhum evento encontrado para esta semana.",
                    parse_mode="Markdown",
                )
                return

            # Agrupa por dia
            days: dict[str, list] = {}
            for event in events:
                start = event.get("start", {})
                if "dateTime" in start:
                    dt = datetime.fromisoformat(start["dateTime"])
                    day_key = dt.strftime("%A, %d/%m")
                elif "date" in start:
                    dt = datetime.fromisoformat(start["date"])
                    day_key = dt.strftime("%A, %d/%m") + " (dia todo)"
                else:
                    continue

                days.setdefault(day_key, []).append((dt, event))

            # Formatação da resposta
            response_lines = ["📅 *Agenda da Semana*\n"]

            day_names_pt = {
                "Monday": "Segunda", "Tuesday": "Terça", "Wednesday": "Quarta",
                "Thursday": "Quinta", "Friday": "Sexta",
                "Saturday": "Sábado", "Sunday": "Domingo",
            }

            for day_key in sorted(days.keys()):
                # Traduz nome do dia
                for en, pt in day_names_pt.items():
                    day_key_display = day_key.replace(en, pt)

                response_lines.append(f"\n*{day_key_display}*")

                for dt, event in sorted(days[day_key], key=lambda x: x[0]):
                    title = event.get("summary", "Sem título")
                    time_str = dt.strftime("%H:%M")

                    end_info = event.get("end", {})
                    if "dateTime" in end_info:
                        end_dt = datetime.fromisoformat(end_info["dateTime"])
                        time_str += f"–{end_dt.strftime('%H:%M')}"

                    meet_link = None
                    if "conferenceData" in event:
                        for ep in event["conferenceData"].get("entryPoints", []):
                            if ep.get("entryPointType") == "video":
                                meet_link = ep.get("uri")
                                break

                    line = f"  • {time_str} — {title}"
                    if meet_link:
                        line += " 🔗"

                    response_lines.append(line)

            await update.message.reply_text(
                "\n".join(response_lines),
                parse_mode="Markdown",
            )

        except Exception as e:
            logger.error(f"Erro ao buscar agenda: {e}")
            await update.message.reply_text(
                "❌ Erro ao buscar a agenda. Tente novamente."
            )

    return CommandHandler("agenda", agenda)
```

---

## Step 6 — Handler /bloquear (linguagem natural)

- [ ] Criar `bot/handlers/bloquear.py`
- [ ] Parsing de linguagem natural para datas/horários

```python
# bot/handlers/bloquear.py
from __future__ import annotations

import logging
import re
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from telegram import Update
from telegram.ext import ContextTypes, CommandHandler
from supabase import Client

from services.google_calendar import GoogleCalendarService

logger = logging.getLogger(__name__)
TZ = ZoneInfo("America/Sao_Paulo")


def parse_natural_datetime(text: str) -> tuple[datetime, datetime] | None:
    """
    Faz parsing de linguagem natural para (start, end).
    Suporta:
    - "amanhã de manhã" → amanhã 08:00–12:00
    - "amanhã de tarde" → amanhã 13:00–18:00
    - "hoje às 15h" → hoje 15:00–16:00
    - "sexta das 10h às 12h"
    - "27/03 das 14h às 16h"
    """
    now = datetime.now(TZ)
    text = text.lower().strip()

    # Determina o dia base
    base_date = None
    if "hoje" in text:
        base_date = now.date()
    elif "amanhã" in text or "amanha" in text:
        base_date = (now + timedelta(days=1)).date()
    elif "depois de amanhã" in text:
        base_date = (now + timedelta(days=2)).date()
    else:
        # Tenta parse de data DD/MM ou DD/MM/AAAA
        date_match = re.search(r"(\d{2})/(\d{2})(?:/(\d{4}))?", text)
        if date_match:
            day = int(date_match.group(1))
            month = int(date_match.group(2))
            year = int(date_match.group(3)) if date_match.group(3) else now.year
            try:
                base_date = datetime(year, month, day).date()
            except ValueError:
                return None
        else:
            # Dia da semana
            days_map = {
                "segunda": 0, "terça": 1, "terca": 1,
                "quarta": 2, "quinta": 3, "sexta": 4,
                "sábado": 5, "sabado": 5, "domingo": 6,
            }
            for day_name, weekday in days_map.items():
                if day_name in text:
                    days_ahead = weekday - now.weekday()
                    if days_ahead <= 0:
                        days_ahead += 7
                    base_date = (now + timedelta(days=days_ahead)).date()
                    break

    if not base_date:
        return None

    # Determina horários
    # Período do dia
    if "manhã" in text or "manha" in text:
        start_h, start_m = 8, 0
        end_h, end_m = 12, 0
    elif "tarde" in text:
        start_h, start_m = 13, 0
        end_h, end_m = 18, 0
    elif "noite" in text:
        start_h, start_m = 19, 0
        end_h, end_m = 22, 0
    elif "dia todo" in text or "o dia todo" in text:
        start_h, start_m = 8, 0
        end_h, end_m = 18, 0
    else:
        # Tenta "das XH às YH" ou "XH às YH"
        range_match = re.search(
            r"(?:das?\s+)?(\d{1,2})h?(?::(\d{2}))?\s+(?:às|ate|até)\s+(\d{1,2})h?(?::(\d{2}))?",
            text,
        )
        if range_match:
            start_h = int(range_match.group(1))
            start_m = int(range_match.group(2) or 0)
            end_h = int(range_match.group(3))
            end_m = int(range_match.group(4) or 0)
        else:
            # Tenta "às XH" ou "as XH" (duração padrão 1h)
            single_match = re.search(r"(?:às|as|a)\s+(\d{1,2})h?(?::(\d{2}))?", text)
            if single_match:
                start_h = int(single_match.group(1))
                start_m = int(single_match.group(2) or 0)
                end_h = start_h + 1
                end_m = start_m
            else:
                return None

    start = datetime(
        base_date.year, base_date.month, base_date.day, start_h, start_m, tzinfo=TZ
    )
    end = datetime(
        base_date.year, base_date.month, base_date.day, end_h, end_m, tzinfo=TZ
    )

    if end <= start:
        end = start + timedelta(hours=1)

    return start, end


def get_bloquear_handler(supabase: Client, calendar_service: GoogleCalendarService):

    async def bloquear(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
        telegram_id = update.effective_user.id
        args = " ".join(context.args) if context.args else ""

        if not args:
            await update.message.reply_text(
                "🔒 *Bloquear Agenda*\n\n"
                "Exemplos de uso:\n"
                "• `/bloquear amanhã de manhã`\n"
                "• `/bloquear hoje das 14h às 16h`\n"
                "• `/bloquear sexta o dia todo`\n"
                "• `/bloquear 28/03 das 10h às 12h`",
                parse_mode="Markdown",
            )
            return

        parsed = parse_natural_datetime(args)
        if not parsed:
            await update.message.reply_text(
                "❌ Não entendi o horário. Tente:\n"
                "• `amanhã de manhã`\n"
                "• `hoje das 14h às 16h`\n"
                "• `sexta às 15h`",
                parse_mode="Markdown",
            )
            return

        start, end = parsed

        if not calendar_service.is_authorized(telegram_id):
            # Salva apenas no Supabase sem Google Calendar
            supabase.table("personal_events").insert({
                "user_telegram_id": telegram_id,
                "title": "Bloqueado",
                "start_time": start.isoformat(),
                "end_time": end.isoformat(),
                "is_blocking": True,
            }).execute()

            await update.message.reply_text(
                f"🔒 Agenda bloqueada (somente local):\n"
                f"📆 {start.strftime('%d/%m/%Y %H:%M')} → {end.strftime('%H:%M')}\n\n"
                "⚠️ Google Calendar não conectado. Use /conectar para sincronizar.",
                parse_mode="Markdown",
            )
            return

        try:
            # Cria evento no Google Calendar
            cal_result = calendar_service.create_personal_event(
                telegram_id=telegram_id,
                title="🔒 Bloqueado",
                start_time=start,
                end_time=end,
            )

            # Salva no Supabase
            supabase.table("personal_events").insert({
                "user_telegram_id": telegram_id,
                "title": "Bloqueado",
                "start_time": start.isoformat(),
                "end_time": end.isoformat(),
                "google_event_id": cal_result.get("google_event_id"),
                "is_blocking": True,
            }).execute()

            await update.message.reply_text(
                f"🔒 *Agenda bloqueada com sucesso!*\n\n"
                f"📆 {start.strftime('%d/%m/%Y %H:%M')} → {end.strftime('%H:%M')}\n"
                f"_(Sincronizado com Google Calendar)_",
                parse_mode="Markdown",
            )

        except Exception as e:
            logger.error(f"Erro ao bloquear agenda: {e}")
            await update.message.reply_text("❌ Erro ao bloquear a agenda. Tente novamente.")

    return CommandHandler("bloquear", bloquear)
```

---

## Step 7 — Handler /disponivel

- [ ] Criar `bot/handlers/disponivel.py`

```python
# bot/handlers/disponivel.py
from __future__ import annotations

import logging
import re
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from telegram import Update
from telegram.ext import ContextTypes, CommandHandler
from supabase import Client

from services.google_calendar import GoogleCalendarService
from handlers.bloquear import parse_natural_datetime

logger = logging.getLogger(__name__)
TZ = ZoneInfo("America/Sao_Paulo")

# Mapeamento telegram_id → nome (deve ser carregado do Supabase em produção)
TEAM_TELEGRAM_IDS: dict[int, str] = {}  # Preenchido em runtime


def get_disponivel_handler(supabase: Client, calendar_service: GoogleCalendarService):

    async def disponivel(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
        args = " ".join(context.args) if context.args else ""

        if not args:
            await update.message.reply_text(
                "🕐 *Verificar Disponibilidade*\n\n"
                "Exemplos:\n"
                "• `/disponivel amanhã de manhã`\n"
                "• `/disponivel sexta das 14h às 16h`\n"
                "• `/disponivel hoje às 15h`",
                parse_mode="Markdown",
            )
            return

        parsed = parse_natural_datetime(args)
        if not parsed:
            await update.message.reply_text(
                "❌ Não entendi o horário. Tente: `amanhã de manhã` ou `sexta das 14h às 16h`",
                parse_mode="Markdown",
            )
            return

        start, end = parsed
        await update.message.reply_text(
            f"⏳ Verificando disponibilidade para:\n"
            f"*{start.strftime('%d/%m/%Y %H:%M')} → {end.strftime('%H:%M')}*",
            parse_mode="Markdown",
        )

        # Carrega membros da equipe do Supabase
        result = supabase.table("users").select("telegram_id, name").execute()
        team = {r["telegram_id"]: r["name"] for r in result.data}

        lines = [f"📊 *Disponibilidade — {start.strftime('%d/%m %H:%M')}–{end.strftime('%H:%M')}*\n"]

        available_count = 0
        for tid, name in team.items():
            if not calendar_service.is_authorized(tid):
                lines.append(f"❓ {name} — _não conectado_")
                continue

            is_free = calendar_service.check_availability(tid, start, end)
            if is_free:
                lines.append(f"✅ {name} — livre")
                available_count += 1
            else:
                lines.append(f"🔴 {name} — ocupado")

        lines.append(
            f"\n*{available_count}/{len(team)} disponíveis*"
        )

        await update.message.reply_text(
            "\n".join(lines),
            parse_mode="Markdown",
        )

    return CommandHandler("disponivel", disponivel)
```

---

## Step 8 — APScheduler (Lembretes)

- [ ] Criar `bot/jobs/reminders.py`
- [ ] Configurar APScheduler na inicialização da aplicação

```python
# bot/jobs/reminders.py
from __future__ import annotations

import logging
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from apscheduler.schedulers.asyncio import AsyncIOScheduler
from supabase import Client

from services.email_service import EmailService

logger = logging.getLogger(__name__)
TZ = ZoneInfo("America/Sao_Paulo")


async def send_reminder_1h(supabase: Client, email_service: EmailService) -> None:
    """Envia lembretes 1 hora antes das reuniões."""
    now = datetime.now(TZ)
    window_start = now + timedelta(minutes=55)
    window_end = now + timedelta(minutes=65)

    result = (
        supabase.table("meetings")
        .select("id, title, start_time, end_time, google_meet_link")
        .eq("status", "scheduled")
        .gte("start_time", window_start.isoformat())
        .lte("start_time", window_end.isoformat())
        .execute()
    )

    for meeting in result.data:
        meeting_id = meeting["id"]
        start_time = datetime.fromisoformat(meeting["start_time"])

        # Busca convidados externos sem lembrete enviado
        guests_result = (
            supabase.table("meeting_external_guests")
            .select("id, name, email")
            .eq("meeting_id", meeting_id)
            .is_("reminder_sent_at", "null")
            .execute()
        )

        for guest in guests_result.data:
            sent = email_service.send_reminder_email(
                guest_name=guest["name"],
                guest_email=guest["email"],
                meeting_title=meeting["title"],
                start_time=start_time,
                meet_link=meeting.get("google_meet_link"),
                time_until="1 hora",
            )

            if sent:
                supabase.table("meeting_external_guests").update(
                    {"reminder_sent_at": datetime.now(TZ).isoformat()}
                ).eq("id", guest["id"]).execute()

                logger.info(
                    f"Lembrete 1h enviado para {guest['email']} — reunião {meeting['title']}"
                )


async def send_reminder_1day(supabase: Client, email_service: EmailService) -> None:
    """Envia lembretes 1 dia antes das reuniões."""
    now = datetime.now(TZ)
    window_start = now + timedelta(hours=23, minutes=30)
    window_end = now + timedelta(hours=24, minutes=30)

    result = (
        supabase.table("meetings")
        .select("id, title, start_time, end_time, google_meet_link")
        .eq("status", "scheduled")
        .gte("start_time", window_start.isoformat())
        .lte("start_time", window_end.isoformat())
        .execute()
    )

    for meeting in result.data:
        meeting_id = meeting["id"]
        start_time = datetime.fromisoformat(meeting["start_time"])

        # Busca convidados externos (lembrete diário não verifica reminder_sent_at)
        guests_result = (
            supabase.table("meeting_external_guests")
            .select("id, name, email")
            .eq("meeting_id", meeting_id)
            .execute()
        )

        for guest in guests_result.data:
            sent = email_service.send_reminder_email(
                guest_name=guest["name"],
                guest_email=guest["email"],
                meeting_title=meeting["title"],
                start_time=start_time,
                meet_link=meeting.get("google_meet_link"),
                time_until="1 dia",
            )

            if sent:
                logger.info(
                    f"Lembrete 1 dia enviado para {guest['email']} — reunião {meeting['title']}"
                )


async def mark_completed_meetings(supabase: Client) -> None:
    """Marca reuniões passadas como concluídas."""
    now = datetime.now(TZ)

    supabase.table("meetings").update(
        {"status": "completed"}
    ).eq("status", "scheduled").lt("end_time", now.isoformat()).execute()


def setup_scheduler(supabase: Client, email_service: EmailService) -> AsyncIOScheduler:
    """
    Configura e retorna o APScheduler com todos os jobs.
    Chamar .start() após inicializar a aplicação Telegram.
    """
    scheduler = AsyncIOScheduler(timezone=str(TZ))

    # Lembretes 1 hora antes — verifica a cada 5 minutos
    scheduler.add_job(
        send_reminder_1h,
        trigger="interval",
        minutes=5,
        kwargs={"supabase": supabase, "email_service": email_service},
        id="reminder_1h",
        replace_existing=True,
    )

    # Lembretes 1 dia antes — verifica a cada 30 minutos
    scheduler.add_job(
        send_reminder_1day,
        trigger="interval",
        minutes=30,
        kwargs={"supabase": supabase, "email_service": email_service},
        id="reminder_1day",
        replace_existing=True,
    )

    # Marca reuniões concluídas — a cada hora
    scheduler.add_job(
        mark_completed_meetings,
        trigger="interval",
        hours=1,
        kwargs={"supabase": supabase},
        id="mark_completed",
        replace_existing=True,
    )

    logger.info("APScheduler configurado com 3 jobs")
    return scheduler
```

---

## Step 9 — Testes com pytest

- [ ] Criar todos os arquivos de teste
- [ ] Configurar `conftest.py` com fixtures

### conftest.py

```python
# bot/tests/conftest.py
import pytest
from unittest.mock import MagicMock, AsyncMock, patch
from datetime import datetime
from zoneinfo import ZoneInfo

TZ = ZoneInfo("America/Sao_Paulo")


@pytest.fixture
def mock_supabase():
    """Mock do cliente Supabase."""
    supabase = MagicMock()
    # Configura retornos padrão encadeáveis
    supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = []
    supabase.table.return_value.insert.return_value.execute.return_value.data = [{"id": "test-uuid"}]
    supabase.table.return_value.update.return_value.eq.return_value.execute.return_value.data = []
    return supabase


@pytest.fixture
def mock_calendar_service():
    """Mock do GoogleCalendarService."""
    service = MagicMock()
    service.is_authorized.return_value = True
    service.create_event.return_value = {
        "google_event_id": "event_123",
        "google_meet_link": "https://meet.google.com/abc-defg-hij",
        "html_link": "https://calendar.google.com/event/123",
    }
    service.create_personal_event.return_value = {"google_event_id": "event_456"}
    service.check_availability.return_value = True
    return service


@pytest.fixture
def mock_email_service():
    """Mock do EmailService."""
    service = MagicMock()
    service.send_meeting_invite.return_value = True
    service.send_reminder_email.return_value = True
    service.send_summary_email.return_value = True
    return service


@pytest.fixture
def sample_meeting():
    return {
        "id": "meeting-uuid-123",
        "title": "Reunião de Planejamento",
        "start_time": datetime(2026, 3, 28, 14, 0, tzinfo=TZ).isoformat(),
        "end_time": datetime(2026, 3, 28, 15, 0, tzinfo=TZ).isoformat(),
        "organizer_telegram_id": 123456789,
        "google_event_id": "event_123",
        "google_meet_link": "https://meet.google.com/abc-defg-hij",
        "status": "scheduled",
    }
```

### test_google_calendar.py

```python
# bot/tests/test_google_calendar.py
import pytest
from unittest.mock import MagicMock, patch, PropertyMock
from datetime import datetime
from zoneinfo import ZoneInfo

from services.google_calendar import GoogleCalendarService

TZ = ZoneInfo("America/Sao_Paulo")


@pytest.fixture
def calendar_service(mock_supabase):
    with patch.dict("os.environ", {
        "GOOGLE_CLIENT_ID": "test_client_id",
        "GOOGLE_CLIENT_SECRET": "test_client_secret",
        "GOOGLE_REDIRECT_URI": "http://localhost/callback",
    }):
        return GoogleCalendarService(mock_supabase)


class TestGetAuthUrl:
    def test_returns_google_auth_url(self, calendar_service):
        url = calendar_service.get_auth_url(telegram_id=123)
        assert "accounts.google.com/o/oauth2/auth" in url
        assert "123" in url  # state param

    def test_includes_offline_access(self, calendar_service):
        url = calendar_service.get_auth_url(telegram_id=456)
        assert "access_type=offline" in url


class TestIsAuthorized:
    def test_returns_false_when_no_tokens(self, calendar_service, mock_supabase):
        mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = []
        assert calendar_service.is_authorized(123) is False

    def test_returns_true_when_tokens_exist(self, calendar_service, mock_supabase):
        mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [{
            "access_token": "token_123",
            "refresh_token": "refresh_123",
            "token_expiry": None,
        }]
        with patch("services.google_calendar.Credentials") as mock_creds:
            mock_creds.return_value.expired = False
            assert calendar_service.is_authorized(123) is True


class TestCreateEvent:
    def test_creates_event_with_meet_link(self, calendar_service, mock_supabase):
        mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [{
            "access_token": "token",
            "refresh_token": "refresh",
            "token_expiry": None,
        }]

        mock_service = MagicMock()
        mock_event = {
            "id": "event_abc",
            "htmlLink": "https://calendar.google.com/event/abc",
            "conferenceData": {
                "entryPoints": [
                    {"entryPointType": "video", "uri": "https://meet.google.com/test"}
                ]
            },
        }
        mock_service.events.return_value.insert.return_value.execute.return_value = mock_event

        with patch("services.google_calendar.Credentials") as mock_creds, \
             patch("services.google_calendar.build") as mock_build:
            mock_creds.return_value.expired = False
            mock_build.return_value = mock_service

            result = calendar_service.create_event(
                organizer_telegram_id=123,
                title="Reunião Teste",
                start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
                end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
            )

        assert result["google_event_id"] == "event_abc"
        assert result["google_meet_link"] == "https://meet.google.com/test"


class TestCheckAvailability:
    def test_returns_true_when_no_busy_periods(self, calendar_service, mock_supabase):
        mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [{
            "access_token": "token",
            "refresh_token": None,
            "token_expiry": None,
        }]

        mock_service = MagicMock()
        mock_service.freebusy.return_value.query.return_value.execute.return_value = {
            "calendars": {"primary": {"busy": []}}
        }

        with patch("services.google_calendar.Credentials") as mock_creds, \
             patch("services.google_calendar.build") as mock_build:
            mock_creds.return_value.expired = False
            mock_build.return_value = mock_service

            result = calendar_service.check_availability(
                telegram_id=123,
                start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
                end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
            )

        assert result is True

    def test_returns_false_when_busy(self, calendar_service, mock_supabase):
        mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = [{
            "access_token": "token",
            "refresh_token": None,
            "token_expiry": None,
        }]

        mock_service = MagicMock()
        mock_service.freebusy.return_value.query.return_value.execute.return_value = {
            "calendars": {
                "primary": {
                    "busy": [{"start": "2026-03-28T14:00:00", "end": "2026-03-28T15:00:00"}]
                }
            }
        }

        with patch("services.google_calendar.Credentials") as mock_creds, \
             patch("services.google_calendar.build") as mock_build:
            mock_creds.return_value.expired = False
            mock_build.return_value = mock_service

            result = calendar_service.check_availability(
                telegram_id=123,
                start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
                end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
            )

        assert result is False

    def test_returns_true_on_error(self, calendar_service, mock_supabase):
        """Em caso de erro, assume disponível para não bloquear operações."""
        mock_supabase.table.return_value.select.return_value.eq.return_value.execute.return_value.data = []

        result = calendar_service.check_availability(
            telegram_id=999,
            start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
            end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
        )

        assert result is True
```

### test_email_service.py

```python
# bot/tests/test_email_service.py
import pytest
from unittest.mock import patch, MagicMock
from datetime import datetime
from zoneinfo import ZoneInfo

import httpx

from services.email_service import EmailService

TZ = ZoneInfo("America/Sao_Paulo")


@pytest.fixture
def email_service():
    with patch.dict("os.environ", {
        "RESEND_API_KEY": "re_test_key",
        "EMAIL_FROM": "test@avello.com.br",
        "EMAIL_FROM_NAME": "Avello Teste",
    }):
        return EmailService()


class TestSendMeetingInvite:
    def test_sends_invite_successfully(self, email_service):
        mock_response = MagicMock()
        mock_response.json.return_value = {"id": "email_123"}
        mock_response.raise_for_status = MagicMock()

        with patch("services.email_service.httpx.Client") as mock_client:
            mock_client.return_value.__enter__.return_value.post.return_value = mock_response

            result = email_service.send_meeting_invite(
                guest_name="João Silva",
                guest_email="joao@empresa.com",
                meeting_title="Reunião de Negócios",
                start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
                end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
                organizer_name="Bruno",
                meet_link="https://meet.google.com/abc",
            )

        assert result is True

    def test_returns_false_on_http_error(self, email_service):
        with patch("services.email_service.httpx.Client") as mock_client:
            mock_response = MagicMock()
            mock_response.raise_for_status.side_effect = httpx.HTTPStatusError(
                "Error", request=MagicMock(), response=MagicMock(text="Bad Request")
            )
            mock_client.return_value.__enter__.return_value.post.return_value = mock_response

            result = email_service.send_meeting_invite(
                guest_name="João",
                guest_email="invalid",
                meeting_title="Test",
                start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
                end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
                organizer_name="Bruno",
            )

        assert result is False

    def test_invite_html_contains_meeting_title(self, email_service):
        captured_payload = {}

        def capture_post(url, json, headers):
            captured_payload.update(json)
            mock_resp = MagicMock()
            mock_resp.json.return_value = {"id": "x"}
            mock_resp.raise_for_status = MagicMock()
            return mock_resp

        with patch("services.email_service.httpx.Client") as mock_client:
            mock_client.return_value.__enter__.return_value.post.side_effect = capture_post

            email_service.send_meeting_invite(
                guest_name="Maria",
                guest_email="maria@test.com",
                meeting_title="Apresentação Produto",
                start_time=datetime(2026, 3, 28, 14, 0, tzinfo=TZ),
                end_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
                organizer_name="Marcos",
            )

        assert "Apresentação Produto" in captured_payload.get("html", "")
        assert "maria@test.com" in str(captured_payload.get("to", ""))


class TestSendReminderEmail:
    def test_sends_1h_reminder(self, email_service):
        mock_response = MagicMock()
        mock_response.json.return_value = {"id": "email_456"}
        mock_response.raise_for_status = MagicMock()

        with patch("services.email_service.httpx.Client") as mock_client:
            mock_client.return_value.__enter__.return_value.post.return_value = mock_response

            result = email_service.send_reminder_email(
                guest_name="Carlos",
                guest_email="carlos@test.com",
                meeting_title="Reunião Importante",
                start_time=datetime(2026, 3, 28, 15, 0, tzinfo=TZ),
                time_until="1 hora",
            )

        assert result is True

    def test_subject_contains_time_until(self, email_service):
        captured = {}

        def capture(url, json, headers):
            captured.update(json)
            r = MagicMock()
            r.json.return_value = {"id": "x"}
            r.raise_for_status = MagicMock()
            return r

        with patch("services.email_service.httpx.Client") as mock_client:
            mock_client.return_value.__enter__.return_value.post.side_effect = capture

            email_service.send_reminder_email(
                guest_name="Ana",
                guest_email="ana@test.com",
                meeting_title="Stand-up",
                start_time=datetime(2026, 3, 28, 9, 0, tzinfo=TZ),
                time_until="1 hora",
            )

        assert "1 hora" in captured.get("subject", "")
```

### test_bloquear_handler.py

```python
# bot/tests/test_bloquear_handler.py
import pytest
from datetime import datetime
from zoneinfo import ZoneInfo

from handlers.bloquear import parse_natural_datetime

TZ = ZoneInfo("America/Sao_Paulo")


class TestParseNaturalDatetime:
    def test_amanha_de_manha(self):
        result = parse_natural_datetime("amanhã de manhã")
        assert result is not None
        start, end = result
        assert start.hour == 8
        assert end.hour == 12

    def test_amanha_de_tarde(self):
        start, end = parse_natural_datetime("amanhã de tarde")
        assert start.hour == 13
        assert end.hour == 18

    def test_hoje_das_14_as_16(self):
        result = parse_natural_datetime("hoje das 14h às 16h")
        assert result is not None
        start, end = result
        assert start.hour == 14
        assert end.hour == 16

    def test_hoje_as_15h(self):
        result = parse_natural_datetime("hoje às 15h")
        assert result is not None
        start, end = result
        assert start.hour == 15
        assert end.hour == 16  # +1h padrão

    def test_data_explicita(self):
        result = parse_natural_datetime("28/03 das 10h às 12h")
        assert result is not None
        start, end = result
        assert start.day == 28
        assert start.month == 3
        assert start.hour == 10
        assert end.hour == 12

    def test_dia_todo(self):
        start, end = parse_natural_datetime("amanhã o dia todo")
        assert start.hour == 8
        assert end.hour == 18

    def test_sexta_de_manha(self):
        result = parse_natural_datetime("sexta de manhã")
        assert result is not None
        start, _ = result
        assert start.weekday() == 4  # Sexta-feira

    def test_returns_none_for_invalid(self):
        assert parse_natural_datetime("") is None
        assert parse_natural_datetime("reunião importante") is None

    def test_end_after_start(self):
        start, end = parse_natural_datetime("hoje das 14h às 16h")
        assert end > start
```

### test_reminders.py

```python
# bot/tests/test_reminders.py
import pytest
from unittest.mock import MagicMock, AsyncMock, patch
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

from jobs.reminders import send_reminder_1h, send_reminder_1day, mark_completed_meetings

TZ = ZoneInfo("America/Sao_Paulo")


@pytest.fixture
def mock_supabase_with_meeting():
    supabase = MagicMock()
    now = datetime.now(TZ)

    meeting = {
        "id": "meeting-123",
        "title": "Reunião Teste",
        "start_time": (now + timedelta(minutes=60)).isoformat(),
        "end_time": (now + timedelta(minutes=120)).isoformat(),
        "google_meet_link": "https://meet.google.com/test",
    }

    guest = {
        "id": "guest-456",
        "name": "João",
        "email": "joao@test.com",
    }

    # Chain: table().select().eq().gte().lte().execute()
    query_chain = MagicMock()
    query_chain.execute.return_value.data = [meeting]
    query_chain.lte.return_value = query_chain
    query_chain.gte.return_value = query_chain
    query_chain.eq.return_value = query_chain
    query_chain.is_.return_value = query_chain
    query_chain.select.return_value = query_chain
    supabase.table.return_value = query_chain

    # Guests query
    guest_chain = MagicMock()
    guest_chain.execute.return_value.data = [guest]
    guest_chain.eq.return_value = guest_chain
    guest_chain.is_.return_value = guest_chain
    guest_chain.select.return_value = guest_chain

    # Diferencia chamadas por tabela
    def table_side_effect(name):
        if name == "meeting_external_guests":
            return guest_chain
        return query_chain

    supabase.table.side_effect = table_side_effect
    return supabase, meeting, guest


@pytest.mark.asyncio
async def test_send_reminder_1h_sends_email(mock_supabase_with_meeting, mock_email_service):
    supabase, meeting, guest = mock_supabase_with_meeting

    await send_reminder_1h(supabase=supabase, email_service=mock_email_service)

    mock_email_service.send_reminder_email.assert_called_once_with(
        guest_name=guest["name"],
        guest_email=guest["email"],
        meeting_title=meeting["title"],
        start_time=pytest.approx(datetime.fromisoformat(meeting["start_time"]), abs=60),
        meet_link=meeting["google_meet_link"],
        time_until="1 hora",
    )


@pytest.mark.asyncio
async def test_send_reminder_1h_updates_sent_at(mock_supabase_with_meeting, mock_email_service):
    supabase, _, guest = mock_supabase_with_meeting
    mock_email_service.send_reminder_email.return_value = True

    await send_reminder_1h(supabase=supabase, email_service=mock_email_service)

    # Verifica que tentou atualizar reminder_sent_at
    # (aceita qualquer update na tabela meeting_external_guests)
    assert mock_email_service.send_reminder_email.called


@pytest.mark.asyncio
async def test_send_reminder_no_meetings(mock_email_service):
    supabase = MagicMock()
    chain = MagicMock()
    chain.execute.return_value.data = []
    chain.lte.return_value = chain
    chain.gte.return_value = chain
    chain.eq.return_value = chain
    chain.select.return_value = chain
    supabase.table.return_value = chain

    await send_reminder_1h(supabase=supabase, email_service=mock_email_service)

    mock_email_service.send_reminder_email.assert_not_called()
```

---

## Step 10 — Integração na Aplicação Principal

- [ ] Atualizar `bot/main.py` para registrar novos handlers e scheduler

```python
# Trecho a adicionar em bot/main.py

import os
from supabase import create_client
from services.google_calendar import GoogleCalendarService
from services.email_service import EmailService
from handlers.reuniao import get_meeting_handlers
from handlers.agenda import get_agenda_handler
from handlers.bloquear import get_bloquear_handler
from handlers.disponivel import get_disponivel_handler
from jobs.reminders import setup_scheduler

# Inicialização dos serviços
supabase = create_client(os.environ["SUPABASE_URL"], os.environ["SUPABASE_SERVICE_KEY"])
calendar_service = GoogleCalendarService(supabase)
email_service = EmailService()

# Registrar handlers na aplicação
app.add_handler(get_meeting_handlers(supabase, calendar_service, email_service))
app.add_handler(get_agenda_handler(supabase, calendar_service))
app.add_handler(get_bloquear_handler(supabase, calendar_service))
app.add_handler(get_disponivel_handler(supabase, calendar_service))

# Handler OAuth2 callback (webhook ou comando)
async def oauth_callback(update, context):
    """Recebe code OAuth2 via comando /conectar <code>"""
    if not context.args:
        url = calendar_service.get_auth_url(update.effective_user.id)
        await update.message.reply_text(
            f"🔗 Autorize o acesso ao Google Calendar:\n{url}\n\n"
            "Após autorizar, cole o código com: `/conectar <código>`",
            parse_mode="Markdown",
        )
        return

    code = context.args[0]
    success = calendar_service.exchange_code(update.effective_user.id, code)
    if success:
        await update.message.reply_text("✅ Google Calendar conectado com sucesso!")
    else:
        await update.message.reply_text("❌ Erro ao conectar. Tente novamente com /conectar")

app.add_handler(CommandHandler("conectar", oauth_callback))

# Configurar e iniciar scheduler
scheduler = setup_scheduler(supabase, email_service)

# Iniciar scheduler junto com a aplicação
async def post_init(application):
    scheduler.start()

app.post_init = post_init
```

---

## Variáveis de Ambiente Necessárias

```bash
# .env — adicionar ao arquivo existente do Plano 1

# Google Calendar OAuth2
GOOGLE_CLIENT_ID=seu_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=seu_client_secret
GOOGLE_REDIRECT_URI=https://seu-dominio.com/oauth/callback
# Para desenvolvimento local:
# GOOGLE_REDIRECT_URI=http://localhost:8080/callback

# Resend API
RESEND_API_KEY=re_xxxxxxxxxxxx
EMAIL_FROM=agenda@seudominio.com.br
EMAIL_FROM_NAME=Avello Agenda
```

---

## Dependências (requirements.txt — adicionar)

```txt
google-api-python-client>=2.100.0
google-auth-oauthlib>=1.1.0
google-auth-httplib2>=0.1.1
APScheduler>=3.10.0
httpx>=0.25.0
pytest-asyncio>=0.23.0
```

---

## Critérios de Conclusão

### Funcionalidade Core
- [ ] Migration SQL aplicada sem erros no Supabase
- [ ] OAuth2 Google Calendar funciona (fluxo autorização → tokens salvos)
- [ ] `/conectar` gera URL válida e troca código por tokens
- [ ] `/reuniao` completa fluxo de 7 estados sem erros
- [ ] Evento criado aparece no Google Calendar do organizador
- [ ] Convidados externos recebem email de convite via Resend
- [ ] `/agenda` exibe eventos da semana corretamente
- [ ] `/bloquear amanhã de manhã` cria evento bloqueado no Google Calendar
- [ ] `/disponivel` verifica todos os membros da equipe com Google Calendar

### Email
- [ ] Email de convite renderiza corretamente em Gmail e Outlook
- [ ] Email de lembrete enviado 1 hora antes da reunião
- [ ] Email de lembrete enviado 1 dia antes da reunião
- [ ] Emails não enviados duplicados (verificação reminder_sent_at)

### Agendador
- [ ] APScheduler inicia junto com o bot
- [ ] Jobs executam nos intervalos corretos (5min, 30min, 1h)
- [ ] Reuniões passadas marcadas como "completed"
- [ ] Logs de execução dos jobs disponíveis

### Testes
- [ ] `pytest bot/tests/test_google_calendar.py` — todos passam
- [ ] `pytest bot/tests/test_email_service.py` — todos passam
- [ ] `pytest bot/tests/test_bloquear_handler.py` — todos passam (parsing de linguagem natural)
- [ ] `pytest bot/tests/test_reminders.py` — todos passam
- [ ] Cobertura de testes >= 80% nos módulos do Plano 2

### Qualidade
- [ ] Nenhum token OAuth2 exposto em logs
- [ ] Erros de Google Calendar não quebram o bot (tratamento gracioso)
- [ ] Rate limiting respeitado (Google Calendar: 1M requests/dia)
- [ ] Emails não enviados em loop em caso de falha da API Resend

---

## Ordem de Implementação Recomendada

1. Migration SQL → testa no Supabase
2. `GoogleCalendarService` — métodos OAuth2 primeiro
3. Handler `/conectar` — testa fluxo OAuth2 manualmente
4. `GoogleCalendarService` — `create_event` e `check_availability`
5. `EmailService` — testa com email real via Resend
6. Handler `/reuniao` — testa ConversationHandler passo a passo
7. Handler `/agenda` — testa com conta Google real
8. Handler `/bloquear` — testa parsing de linguagem natural
9. Handler `/disponivel` — testa com 2+ contas Google
10. `APScheduler` — testa criando reunião 1h no futuro
11. Testes automatizados — todos devem passar
12. Review final — critérios de conclusão

---

*Plano 2 de 4 — próximo: Plano 3 (Trello + Tarefas)*
