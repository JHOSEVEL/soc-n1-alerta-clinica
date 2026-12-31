# Fichas de Triagem SOC N1 — Força Bruta (Clínica Vida Plena)

> **Simulação:** clínica, usuários, IPs e logs são 100% fictícios, criados para estudo e portfólio de Analista SOC N1.

---

## Ficha 1 — `INC-2026-032` (Força Bruta com Sucesso)

| Campo | Detalhe |
| --- | --- |
| **Data / Hora do alerta** | `2026-03-10 06:03:40` (início das falhas: `06:01:04`) |
| **Fonte(s)** | `auth-gw`, `pep-auth`, `pep-audit`, `iam`, `firewall`, `siem` |
| **Serviço alvo** | `portal-pep` |
| **Usuário afetado** | `r.souza` |
| **IP de origem** | `198.51.100.44` (externo, `mfa=none`) |
| **Severidade** | **Alta** |
| **Classificação** | **Verdadeiro Positivo (VP)** |
| **Status** | Contido em N1 e escalonado ao N2 (nova tentativa negada às `15:40:13`) |

### Evidências principais
- `06:01:04–06:01:18`: 5 tentativas `FAILED_LOGIN` (`bad_password`) vindas de `198.51.100.44`.
- `06:01:25`: `LOGIN_SUCCESS` externo sem MFA (`mfa=none`).
- `06:02:11`: acesso limitado a `module=agenda`, `records=0`, `export=false`.

### Contenção N1 aplicada
- `06:05:00`: bloqueio temporário da conta `r.souza`.
- `06:12:30`: bloqueio do IP `198.51.100.44` no firewall.

### Escalonamento (N1 → N2)
- **Motivo:** login externo válido após rajada de falhas em conta sem MFA.
- **Pendência para N2:** ativar MFA para `r.souza`, revisar sessões anteriores e manter monitoramento do IP.

---

## Ficha 2 — `INC-2026-033` (Credencial Expirada — Falso Positivo)

| Campo | Detalhe |
| --- | --- |
| **Data / Hora** | `2026-03-10 06:20:02` a `06:20:08` |
| **Fonte(s)** | `auth-gw`, `ti-note` |
| **Usuário / Serviço** | `svc-backup` (`smb`) |
| **IP de origem** | `10.10.20.8` (interno) |
| **Severidade** | **Baixa** |
| **Classificação** | **Falso Positivo (FP)** |
| **Status** | Encerrado em N1 |

### Evidências e justificativa
- 3 falhas consecutivas com `reason=expired_credential` de origem interna conhecida.
- `06:22:10`: registro de TI confirmando rotação de senha agendada do serviço de backup.

---

## Ficha 3 — Força Bruta em Painel Administrativo (`admin.pep`)

| Campo | Detalhe |
| --- | --- |
| **Data / Hora** | `2026-03-10 11:02:19` a `11:03:15` |
| **Fonte(s)** | `auth-gw`, `iam`, `firewall` |
| **Serviço alvo** | `admin-panel` |
| **Usuário alvo** | `admin.pep` |
| **IP de origem** | `198.51.100.99` (externo) |
| **Severidade** | **Alta** |
| **Classificação** | **Verdadeiro Positivo (VP)** |
| **Status** | Bloqueado automaticamente / contido |

### Evidências e ação
- 6 falhas consecutivas (`bad_password`) em 10 segundos sem login bem-sucedido.
- `11:03:01`: conta bloqueada temporariamente (`threshold_exceeded`).
- `11:03:15`: IP bloqueado por 24h no firewall (`admin_brute_force`).

---

## Modelo em Branco (para novos alertas de força bruta)

| Campo | Detalhe |
| --- | --- |
| **ID do chamado** | `INC-YYYY-NNN` |
| **Data / Hora (log)** | `AAAA-MM-DD HH:MM:SS` |
| **Fonte(s)** | `auth-gw / pep-auth / pep-audit / iam / firewall / siem` |
| **Serviço / Usuário** | `[Serviço]` / `[Usuário]` |
| **IP de origem** | `[Interno ou externo]` |
| **Houve LOGIN_SUCCESS?** | `Sim / Não` |
| **MFA ativo?** | `Sim / Não` |
| **Classificação** | `VP / FP / Inconclusivo` |
| **Contenção N1** | `[Bloqueio de conta / IP]` |
