# Caso Prático — Triagem de Alerta SOC N1 (Clínica de Saúde)

**Autor:** Josevel Alves Silva  
**Foco:** Analista SOC N1 (recebimento de alerta, triagem com evidência, classificação VP/FP, contenção inicial e escalonamento)  
> ⚠️ **Simulação:** clínica, usuários, IPs, domínios e logs são 100% fictícios, criados para estudo e portfólio.

## O que este projeto demonstra

Neste estudo de caso (`INC-2026-031`), eu conduzo o ciclo básico esperado de um **Analista SOC N1** em uma clínica de saúde com dados sensíveis (LGPD):

1. **Receber e registrar** o alerta com horário exato, fonte e descrição bruta;
2. **Validar com evidência** (logs de e-mail, proxy, PEP e EDR) antes de decidir;
3. **Classificar** como Verdadeiro Positivo (VP) ou Falso Positivo (FP) e correlacionar alertas do mesmo incidente;
4. **Conter o básico permitido ao N1** sem parar o atendimento da clínica;
5. **Escalar corretamente para N2/gestão** com resumo objetivo, linha do tempo e evidências.

## Resumo de Escalonamento (Handoff N1 → N2)

- **Incidente:** `INC-2026-031` — Cadeia de phishing, uso indevido de credencial e tentativa de ransomware
- **Classificação:** Verdadeiro Positivo | **Severidade:** Alta (Crítica no pico do alerta EDR)
- **Linha do tempo resumida:** `07:42` phishing recebido (4 caixas) → `07:51–07:52` clique e download de `atualizacao.exe` na `REC-02` → `08:03` relato do usuário → `08:21` login externo no PEP (`203.0.113.77`, sem MFA) → `08:52` renomeação em massa local (37 arquivos em Temp)
- **Contenção N1 aplicada:** e-mail removido das 4 caixas, domínio bloqueado, senha resetada/sessões revogadas (`m.costa`), conta bloqueada temporariamente e `REC-02` desconectada da rede (mantida ligada para preservar evidência)
- **Motivo do escalonamento:** risco a dado de paciente (acesso ao PEP) e tentativa de ransomware em estação da recepção
- **Status comprovado em log:** 0 prontuários abertos, sem exportação e sem propagação para outras estações/servidor
