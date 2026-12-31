# Relatório Final de Triagem SOC N1 — Ataque de Força Bruta

**Data do turno:** `10/03/2026`  
**Analista:** Josevel Alves Silva (SOC N1)  
**Incidente principal:** `INC-2026-032`

> **Simulação:** clínica, usuários, IPs e logs são 100% fictícios, criados para estudo e portfólio.

---

## 1. O que aconteceu (em resumo simples)

Durante o turno de `10/03/2026` na clínica fictícia **Clínica Vida Plena**, identificamos tentativas de **ataque de força bruta** (várias tentativas seguidas de senha) contra o sistema de login.

No caso principal (**`INC-2026-032`**), o IP externo **`198.51.100.44`** errou a senha da conta **`r.souza`** 5 vezes em 14 segundos e conseguiu entrar às **`06:01:25`** porque a conta não tinha MFA (duplo fator).

**Resultado:** a conta foi bloqueada às `06:05`, o IP foi bloqueado no firewall às `06:12`, e os logs provaram que **nenhum prontuário de paciente foi aberto ou exportado**.

---

## 2. Chamados de força bruta analisados no turno

| Chamado / Evento | Tipo | O que aconteceu | Situação |
| --- | --- | --- | --- |
| `INC-2026-032` (`r.souza`) | Verdadeiro Positivo (Alta) | 5 falhas + login externo (`198.51.100.44`, sem MFA); nova tentativa negada às `15:40` | Contido e escalado ao N2 |
| `admin.pep` (`198.51.100.99`) | Verdadeiro Positivo (Alta) | 6 falhas rápidas no `admin-panel`, sem sucesso | Conta bloqueada e IP bloqueado por 24h |
| `INC-2026-033` (`svc-backup`) | Falso Positivo (Baixa) | 3 falhas internas (`10.10.20.8`) por credencial expirada em rotação agendada pela TI | Encerrado em N1 |

---

## 3. O que foi feito pelo N1

- Identificou as rajadas de `FAILED_LOGIN` e checou se houve `LOGIN_SUCCESS`.
- Conferiu os logs do `pep-audit` para validar impacto em dados de pacientes (`records=0`, `export=false`).
- Bloqueou temporariamente a conta `r.souza` e bloqueou os IPs atacantes no firewall.
- Validou com a TI o falso positivo do `svc-backup` antes de encerrar.
- Preparou o escalonamento objetivo para o N2.

---

## 4. Melhorias simples recomendadas

1. **Ativar MFA em todas as contas** (principalmente `r.souza` e contas administrativas).
2. **Manter bloqueio automático após múltiplas falhas** (`threshold` de tentativas em poucos segundos).
3. **Monitorar tentativas em contas já bloqueadas** (como ocorreu às `15:40:13`).
