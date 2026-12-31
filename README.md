# Caso Prático — Triagem de Alerta SOC N1 (Força Bruta em Clínica de Saúde)

**Autor:** Josevel Alves Silva  
**Foco:** Analista SOC N1 (detecção, triagem com evidência, classificação VP/FP, contenção inicial e escalonamento de ataque de **força bruta**)  
> ⚠️ **Simulação:** clínica, usuários, IPs e logs são 100% fictícios, criados para estudo e portfólio.

## O que este projeto demonstra

Neste estudo de caso (`INC-2026-032`), conduzo o ciclo completo de um **Analista SOC N1** diante de alertas de **força bruta (brute force)** em uma clínica de saúde fictícia (`Clínica Vida Plena`, dados sensíveis / LGPD):

1. **Detectar e registrar** o alerta com horário exato do log, fonte e descrição bruta;
2. **Validar com evidência** (logs de autenticação, PEP, IAM, firewall e SIEM) antes de decidir;
3. **Classificar** como Verdadeiro Positivo (VP) ou Falso Positivo (FP);
4. **Conter o básico permitido ao N1** (bloqueio temporário de conta e bloqueio de IP no firewall);
5. **Escalar corretamente para o N2** com linha do tempo, evidências e impacto comprovado.

## Resumo de Escalonamento (Handoff N1 → N2)

- **Incidente principal:** `INC-2026-032` — Ataque de força bruta com login bem-sucedido (`portal-pep`)
- **Classificação:** Verdadeiro Positivo | **Severidade:** Alta
- **Linha do tempo resumida:** `06:01:04–06:01:18` 5 falhas de senha para `r.souza` (`198.51.100.44`) → `06:01:25` `LOGIN_SUCCESS` externo sem MFA → `06:02:11` consulta apenas em `agenda` (`records=0`, `export=false`) → `06:03:40` alerta SIEM `BRUTE_FORCE_SUCCESS` → `06:05:00` bloqueio temporário da conta → `06:12:30` IP bloqueado no firewall
- **Outros eventos de força bruta analisados:**
  - `INC-2026-033` — **Falso Positivo (Baixa):** 3 falhas de `svc-backup` por credencial expirada em rotação agendada pela TI (`10.10.20.8`)
  - `admin.pep` (`198.51.100.99`) — **Verdadeiro Positivo (Alta):** 6 falhas em `admin-panel`, conta bloqueada temporariamente e IP bloqueado por 24h
- **Status comprovado em log:** 0 prontuários abertos e sem exportação de dados no `INC-2026-032`.
