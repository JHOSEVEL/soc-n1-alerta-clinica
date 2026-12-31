# 02 — Linha do Tempo e Análise de Logs (Força Bruta)

> **Simulação:** todos os eventos abaixo são fictícios (`Clínica Vida Plena`, `10/03/2026`), criados exclusivamente para estudo de SOC N1 focado em **ataques de força bruta**.

## 1. Linha do Tempo Consolidada (`2026-03-10`)

| Horário | Fonte | Usuário / Origem | Evento | Chamado |
| --- | --- | --- | --- | --- |
| `06:01:04–06:01:18` | `auth-gw` | `r.souza` / `198.51.100.44` | 5 falhas consecutivas (`bad_password`) em `portal-pep` | `INC-2026-032` |
| `06:01:25` | `pep-auth` | `r.souza` / `198.51.100.44` | `LOGIN_SUCCESS` externo (`mfa=none`) | `INC-2026-032` |
| `06:02:11` | `pep-audit` | `r.souza` | Consulta em `module=agenda` (`records=0`, `export=false`) | `INC-2026-032` |
| `06:03:40` | `siem` | `r.souza` / `198.51.100.44` | Alerta `BRUTE_FORCE_SUCCESS` (severidade `ALTA`) | `INC-2026-032` |
| `06:05:00` | `iam` | `r.souza` | `ACCOUNT_LOCK` temporário (`suspeita_forca_bruta`) | `INC-2026-032` |
| `06:12:30` | `firewall` | `198.51.100.44` | IP bloqueado (`reason=brute_force`) | `INC-2026-032` |
| `06:20:02–06:20:08` | `auth-gw` | `svc-backup` / `10.10.20.8` | 3 falhas internas (`expired_credential`) | `INC-2026-033` |
| `06:22:10` | `ti-note` | TI | Confirmação de rotação agendada de senha do backup | `INC-2026-033` |
| `11:02:19–11:02:29` | `auth-gw` | `admin.pep` / `198.51.100.99` | 6 falhas consecutivas em `admin-panel` | Bloqueio admin |
| `11:03:01` | `iam` | `admin.pep` | `ACCOUNT_LOCK` temporário (`threshold_exceeded`) | Bloqueio admin |
| `11:03:15` | `firewall` | `198.51.100.99` | IP bloqueado por 24h (`admin_brute_force`) | Bloqueio admin |
| `15:40:12–15:40:13` | `vpn-gw` / `iam` | `r.souza` / `198.51.100.44` | Nova tentativa negada (`account_locked`) | `INC-2026-032` |

## 2. Trechos-Chave Interpretados

### Força bruta com sucesso (`INC-2026-032` — VP)
```text
2026-03-10 06:01:04 auth-gw  FAILED_LOGIN  user=r.souza ip=198.51.100.44 service=portal-pep reason=bad_password
2026-03-10 06:01:25 pep-auth LOGIN_SUCCESS user=r.souza ip=198.51.100.44 external=true mfa=none
2026-03-10 06:03:40 siem     ALERT         rule=BRUTE_FORCE_SUCCESS user=r.souza ip=198.51.100.44 severity=ALTA
```
- **Leitura N1:** 5 tentativas em 14 segundos seguidas de login externo válido sem MFA. Risco direto de acesso indevido ao sistema da clínica.

### Falha de credencial expirada (`INC-2026-033` — FP)
```text
2026-03-10 06:20:02 auth-gw FAILED_LOGIN user=svc-backup ip=10.10.20.8 service=smb reason=expired_credential
2026-03-10 06:22:10 ti-note NOTE         ticket=INC-2026-033 summary="rotacao de senha do servico de backup agendada"
```
- **Leitura N1:** origem interna (`10.10.20.8`), motivo `expired_credential` e confirmação da TI caracterizam falso positivo.
