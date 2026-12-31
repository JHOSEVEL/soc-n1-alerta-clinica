# Checklist Operacional — Analista SOC N1 (Força Bruta)

**Base:** Clínica Vida Plena (simulação, LGPD)  
**Foco:** triagem, classificação, contenção inicial e escalonamento de ataques de **força bruta**.

> ⚠️ **Simulação:** checklist criado para estudo e portfólio de Analista SOC N1.

---

## 1. Receber e Registrar
- [ ] Abrir chamado com horário exato do log (não apenas a hora em que o alerta foi lido).
- [ ] Registrar fonte (`auth-gw`, `pep-auth`, `pep-audit`, `iam`, `firewall`, `siem`).
- [ ] Copiar a descrição bruta do evento e definir severidade inicial.

## 2. Investigar (Força Bruta)
- [ ] Verificar usuário alvo e quantidade de falhas (`FAILED_LOGIN`) em curto intervalo.
- [ ] Identificar se o IP de origem é interno (`10.x.x.x`) ou externo.
- [ ] Conferir se houve **`LOGIN_SUCCESS`** após a rajada de falhas.
- [ ] Checar se a conta possui **MFA** ativo (`mfa=ok` vs. `mfa=none`).
- [ ] Verificar se houve acesso a dados de paciente (`pep-audit`: prontuários abertos e `export=true/false`).
- [ ] Confirmar com a TI se existe rotação de senha ou manutenção agendada.

## 3. Classificar (VP vs. FP)
- [ ] **VP:** rajada externa, tentativa em conta administrativa ou sucesso após falhas.
- [ ] **FP:** erro legítimo interno ou credencial expirada confirmada pela TI (`INC-2026-033`).

## 4. Conter o Básico Permitido ao N1
- [ ] Bloquear a conta afetada temporariamente (`ACCOUNT_LOCK`).
- [ ] Revogar sessões ativas e solicitar troca de senha (se houve sucesso).
- [ ] Bloquear o IP de origem no firewall (`BLOCK`).

## 5. Escalonar para N2 (Handoff)
- [ ] Enviar resumo curto (o que aconteceu, risco e status atual).
- [ ] Anexar linha do tempo, IPs, usuário e linhas de log.
- [ ] Informar se houve impacto em dados de pacientes (LGPD) e o que ainda precisa ser monitorado.

## 6. O que o N1 NÃO pode fazer sem autorização
- [ ] Não desligar servidor.
- [ ] Não apagar logs.
- [ ] Não comunicar pacientes ou ANPD por iniciativa própria.
