# Fichas de Triagem SOC N1 — Clínica Vida Plena

> **Simulação:** clínica, usuários, estações, IPs, domínios e logs são 100% fictícios, criados para estudo e portfólio de Analista SOC N1.

---

## Ficha 1 — `INC-2026-031` (Phishing + Uso de Credencial + Tentativa de Ransomware)

| Campo | Detalhe |
| --- | --- |
| **Data / Hora do alerta** | `2026-03-10 08:03:45` (relato por telefone) · pico EDR em `08:52:17` |
| **Fonte(s)** | `mail-gateway`, `proxy`, `pep-auth`, `pep-audit`, `siem`, `edr` |
| **Ativo / Estação** | `REC-02` (`10.10.10.12`) |
| **Usuário afetado** | `m.costa` (`recepcao2`) |
| **IP / Domínio suspeito** | `convenio-saude-seguro.example` · `203.0.113.77` |
| **Severidade** | **Alta** (**Crítica** no pico do alerta EDR) |
| **Classificação** | **Verdadeiro Positivo (VP)** |
| **Status** | Encerrado às `16:00:00` (após análise N2 e validação de gestão/LGPD) |

### Evidências principais
- `07:42:11–07:42:14`: e-mail `suporte@convenio-saude-seguro.example` entregue em 4 caixas (`spf=fail`, `dkim=none`, `<phish-0742>`).
- `07:51:37–07:52:31`: na `REC-02`, `m.costa` acessou `/login`, enviou credencial (`POST`, `bytes_out=184`) e baixou `atualizacao.exe` (`482113` bytes).
- `08:21:03–08:25:12`: `LOGIN_SUCCESS` externo no PEP (`203.0.113.77`, `mfa=none`), apenas `module=agenda`, `records=0`, `export=false`.
- `08:52:17`: EDR detectou `atualizacao.exe` com `mass_rename` em `C:\Users\m.costa\Temp` (`37` arquivos, `severity=CRITICA`).
- `09:10:22`: N2 confirmou `ransomware_attempt`, restrito à pasta local (`server_reached=false`).

### Contenção N1 aplicada
- `08:18:20`: e-mail removido das 4 caixas (`PURGE`).
- `08:18:44`: domínio bloqueado no firewall.
- `08:19:10`: reset forçado de senha e revogação de `2` sessões (`m.costa`).
- `08:35:08`: bloqueio temporário da conta.
- `08:55:41`: `REC-02` desconectada da rede (**mantida ligada** para preservar evidência em memória).

### Escalonamento (N1 → N2/Gestão)
- **Horário:** `08:35:30`
- **Motivo:** risco a dado de paciente (login externo no PEP) e tentativa de ransomware na recepção.
- **Impacto comprovado:** `0` prontuários abertos, sem exportação e sem propagação para `REC-01`, `REC-03`, `REC-04` ou `SRV-ARQ`.

---

## Ficha 2 — `INC-2026-032` (Força Bruta com Sucesso)

| Campo | Detalhe |
| --- | --- |
| **Data / Hora do alerta** | `2026-03-10 06:03:40` (início das falhas: `06:01:04`) |
| **Fonte(s)** | `auth-gw`, `pep-auth`, `pep-audit`, `siem` |
| **Serviço alvo** | `portal-pep` |
| **Usuário afetado** | `r.souza` |
| **IP de origem** | `198.51.100.44` (externo, `mfa=none`) |
| **Severidade** | **Alta** |
| **Classificação** | **Verdadeiro Positivo (VP)** |
| **Status** | Contido em N1 e monitorado (nova tentativa negada às `15:40:13`) |

### Evidências principais
- `06:01:04–06:01:18`: `5` tentativas `FAILED_LOGIN` (`reason=bad_password`) do IP `198.51.100.44`.
- `06:01:25`: `LOGIN_SUCCESS` externo sem MFA (`mfa=none`).
- `06:02:11`: acesso limitado a `module=agenda` (`records=0`, `export=false`).

### Contenção N1 aplicada
- `06:05:00`: bloqueio temporário da conta `r.souza`.
- `06:12:30`: bloqueio do IP `198.51.100.44` no firewall.

### Escalonamento (N1 → N2)
- **Motivo:** login externo válido após rajada de falhas em conta sem MFA.
- **Ação recomendada ao N2:** habilitar MFA para `r.souza`, revisar histórico de sessões e manter monitoramento do IP.

---

## Ficha 3 — `INC-2026-033` (Falha de Credencial Expirada — Falso Positivo)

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
- `3` falhas consecutivas com `reason=expired_credential` a partir de origem interna conhecida.
- `06:22:10`: registro de TI confirmando rotação de senha agendada do serviço de backup.
- Sem sucesso posterior anômalo e sem impacto em dados de pacientes.

---

## Modelo em Branco (para novos alertas)

| Campo | Detalhe |
| --- | --- |
| **ID do chamado** | `INC-YYYY-NNN` |
| **Data / Hora (log)** | `AAAA-MM-DD HH:MM:SS` |
| **Fonte(s)** | `firewall / proxy / auth-gw / pep-audit / edr / siem` |
| **Ativo / Usuário** | `[Estação ou serviço]` / `[Usuário]` |
| **IP / Domínio de origem** | `[Interno ou externo]` |
| **Severidade** | `Baixa / Média / Alta / Crítica` |
| **Classificação** | `VP / FP / Inconclusivo` |
| **Status** | `Aberto / Contido / Escalado / Encerrado` |

- **Evidências (linhas de log):**
- **Houve acesso a dado de paciente (PEP)?** `Sim / Não (comprovação)`
- **Contenção N1 aplicada:**
- **Escalonamento para N2 (se aplicável):** `Motivo + horário + pendências`
