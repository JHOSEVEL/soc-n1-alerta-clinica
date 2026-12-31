# 03 — Fichas de Triagem SOC N1

> **Aviso:** Fichas referentes a um cenário **simulado** para portfólio técnico.

## Ficha 1 — `ALT-2026-001` (Força Bruta SSH Externa)

| Campo | Detalhe |
| --- | --- |
| **ID do alerta** | `ALT-2026-001` |
| **Data / Hora** | `2026-12-18 07:02:11` a `07:05:01` (UTC-3) |
| **Regra Wazuh (simulada)** | `5712` / `5763` — Múltiplas falhas de autenticação SSH (brute force) |
| **Ativo alvo** | `srv-portal-01` (`10.20.1.15`) |
| **IP de origem** | `203.0.113.45` (externo — faixa de documentação RFC 5737) |
| **Usuários tentados** | `root`, `admin`, `suporte`, `clinica`, `operador_backup` |
| **Severidade** | **Alta** |
| **Classificação** | **Verdadeiro Positivo (VP)** |
| **Status** | **Escalado para N2** |

- **Evidências:** 18 falhas de senha em 2 minutos e 47 segundos vindas do mesmo IP externo; tentativa negada na conta `operador_backup`; banimento temporário aplicado pelo `fail2ban` às `07:05:01`. Nenhum login bem-sucedido identificado.
- **Ação N1 executada:** correlação com firewall (`fw-borda-01`), confirmação de ausência de login bem-sucedido, abertura de ticket para N2 com recomendação de bloqueio permanente no firewall, remoção da exposição direta da porta `22/TCP` para a internet e revisão de política da conta `operador_backup`.

## Ficha 2 — `ALT-2026-002` (Múltiplas Falhas no Portal Web)

| Campo | Detalhe |
| --- | --- |
| **ID do alerta** | `ALT-2026-002` |
| **Data / Hora** | `2026-12-18 07:31:05` a `07:33:40` (UTC-3) |
| **Regra Wazuh (simulada)** | `31151` — Múltiplas falhas de autenticação em aplicação web |
| **Ativo alvo** | `srv-portal-01` (`10.20.1.15`) |
| **IP de origem** | `10.20.2.34` (`estacao-recep-04`, LAN interna) |
| **Usuário** | `maria.recepcao` |
| **Severidade** | **Baixa** |
| **Classificação** | **Falso Positivo (FP)** |
| **Status** | **Encerrado em N1** |

- **Evidências:** 6 falhas de senha em cerca de 2 minutos na abertura do turno, seguidas de autenticação legítima às `07:33:40` no mesmo IP interno.
- **Ação N1 executada:** validação de origem interna (`estacao-recep-04`) e registro de encerramento sem escalonamento. Sem indício de tentativa de acesso lateral ou origem suspeita.

## Ficha 3 — `ALT-2026-003` (Acesso SSH Fora do Horário)

| Campo | Detalhe |
| --- | --- |
| **ID do alerta** | `ALT-2026-003` |
| **Data / Hora** | `2026-12-18 06:45:10` a `06:51:44` (UTC-3) |
| **Regra Wazuh (simulada)** | `5715` — Login SSH bem-sucedido fora do horário comercial |
| **Ativo alvo** | `srv-portal-01` (`10.20.1.15`) |
| **IP de origem** | `10.20.50.12` (rede interna VPN) |
| **Usuário** | `carlos.ti` |
| **Severidade** | **Média** |
| **Classificação** | **Benigno / Atividade Autorizada** |
| **Status** | **Encerrado em N1** |

- **Evidências:** autenticação via chave SSH (`publickey`), execução apenas de checagem de status de serviço e encerramento limpo da sessão após 6 minutos. Compatível com janela de manutenção `CHG-0412`.
- **Ação N1 executada:** conferência do ticket de mudança `CHG-0412` e encerramento documentado em N1.
