# SOC N1 — Triagem de Alertas em Clínica Fictícia

> **Aviso de simulação:** Todos os logs, IPs (RFC 5737 / RFC 1918), nomes de usuários, ativos e incidentes deste repositório são **100% fictícios**, criados exclusivamente para estudo e portfólio de Analista SOC N1. Nenhum sistema real foi acessado ou afetado.

## O que este projeto prova em 30 segundos

Este laboratório demonstra, de ponta a ponta, o fluxo operacional de um **Analista SOC N1** usando um cenário realista de uma clínica médica fictícia com monitoramento via **Wazuh (básico)**:

- **Detecção e coleta:** leitura estruturada de logs simulados de SSH, VPN e portal web (`logs-simulados.log`).
- **Triagem e classificação:** diferenciação objetiva entre **Verdadeiro Positivo** (força bruta externa em SSH), **Falso Positivo** (erro de digitação da recepção) e **Atividade Benigna/Autorizada** (manutenção agendada de TI).
- **Documentação auditável:** linha do tempo correlacionada, fichas individuais de triagem, checklist operacional N1 e relatório final pronto para passagem de turno e escalonamento ao N2.
- **Playbook reutilizável:** guia prático de resposta inicial com critérios claros de severidade e SLA.

## Estrutura do repositório

| Arquivo | Descrição |
| --- | --- |
| `01-playbook-triagem-soc-clinica.md` | Playbook operacional N1 com fluxo de triagem, matriz de severidade e critérios de escalonamento. |
| `02-linha-do-tempo-e-logs.md` | Linha do tempo consolidada dos eventos correlacionados e interpretação dos trechos principais do log. |
| `03-fichas-de-triagem.md` | Três fichas estruturadas (ALT-2026-001, ALT-2026-002 e ALT-2026-003) com evidências e veredito. |
| `04-relatorio-final.md` | Relatório executivo e técnico final com recomendações de contenção, erradicação e melhoria contínua. |
| `05-checklist-analista-n1.md` | Checklist rápido de verificação para execução e fechamento de alertas em turno SOC N1. |
| `logs-simulados.log` | Arquivo bruto de logs simulados usados como evidência primária da investigação. |
| `playbook-e-relatorio.pdf` | Versão consolidada e formatada para leitura e impressão do playbook e relatório final. |

## Resumo do cenário analisado

- **Ambiente fictício:** Clínica Saúde Vital (`srv-portal-01`, `fw-borda-01`, `estacao-recep-04`).
- **Janela analisada:** `2026-12-18`, de `06:40` a `08:15` (UTC-3).
- **Resultado da triagem:**
  - `ALT-2026-001` — **Verdadeiro Positivo (Alta):** força bruta SSH externa (`203.0.113.45`) → **Escalado para N2**.
  - `ALT-2026-002` — **Falso Positivo (Baixa):** falhas de senha na recepção (`10.20.2.34`) → **Encerrado em N1**.
  - `ALT-2026-003` — **Benigno / Autorizado (Média):** acesso SSH via VPN fora do horário com mudança aprovada (`CHG-0412`) → **Encerrado em N1**.

## Autor

**Josevel Silva** — [GitHub](https://github.com/JHOSEVEL) | Foco em Análise SOC N1 (Wazuh básico, triagem, detecção, identificação e escalonamento de alertas).
