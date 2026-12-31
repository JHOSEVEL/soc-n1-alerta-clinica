# 02 — Linha do Tempo e Análise de Logs

> **Aviso:** Todos os eventos abaixo foram extraídos do arquivo `logs-simulados.log` (ambiente fictício de laboratório). IPs externos utilizam faixa de documentação RFC 5737 (`203.0.113.0/24`).

## 1. Linha do Tempo Consolidada (`2026-12-18`, UTC-3)

| Horário | Ativo | Origem | Usuário | Evento | Alerta |
| --- | --- | --- | --- | --- | --- |
| `06:45:10` | `srv-portal-01` | `10.20.50.12` (VPN) | `carlos.ti` | Login SSH bem-sucedido (fora do horário comercial) | `ALT-2026-003` |
| `06:46:02` | `srv-portal-01` | `10.20.50.12` (VPN) | `carlos.ti` | Execução de verificação de serviço (`systemctl status`) | `ALT-2026-003` |
| `06:51:44` | `srv-portal-01` | `10.20.50.12` (VPN) | `carlos.ti` | Sessão SSH encerrada | `ALT-2026-003` |
| `07:02:11` | `srv-portal-01` | `203.0.113.45` (Ext) | `root`, `admin`, `suporte`, `clinica` | Início de rajada de falhas SSH (18 tentativas em 2m47s) | `ALT-2026-001` |
| `07:04:58` | `srv-portal-01` | `203.0.113.45` (Ext) | `operador_backup` | Tentativa negada (senha expirada/inválida) | `ALT-2026-001` |
| `07:05:01` | `fw-borda-01` | `203.0.113.45` (Ext) | — | Regra automática/sugerida: bloqueio temporário (ban) | `ALT-2026-001` |
| `07:31:05` | `srv-portal-01` | `10.20.2.34` (LAN) | `maria.recepcao` | 6 falhas consecutivas de senha no Portal Web | `ALT-2026-002` |
| `07:33:40` | `srv-portal-01` | `10.20.2.34` (LAN) | `maria.recepcao` | Login bem-sucedido no Portal Web | `ALT-2026-002` |
| `07:40:15` | `srv-portal-01` | — | `soc-n1` | Registro de encerramento de `ALT-2026-002` e `ALT-2026-003`; escalonamento de `ALT-2026-001` | — |

## 2. Trechos-Chave Interpretados

### Caso A — Acesso fora do horário (`ALT-2026-003`)
```text
2026-12-18T06:45:10-03:00 srv-portal-01 sshd[4102]: Accepted publickey for carlos.ti from 10.20.50.12 port 51204 ssh2
```
- **Leitura N1:** autenticação por chave SSH (`publickey`) a partir do range interno de VPN (`10.20.50.x`), com ticket de mudança `CHG-0412` previamente aprovado para manutenção preventiva. Sem indício de comprometimento.

### Caso B — Força bruta externa em SSH (`ALT-2026-001`)
```text
2026-12-18T07:02:11-03:00 srv-portal-01 sshd[4210]: Failed password for invalid user admin from 203.0.113.45 port 44102 ssh2
2026-12-18T07:04:58-03:00 srv-portal-01 sshd[4249]: Failed password for operador_backup from 203.0.113.45 port 44139 ssh2
2026-12-18T07:05:01-03:00 fw-borda-01 fail2ban[1820]: [sshd] Ban 203.0.113.45 (threshold=10, window=300s)
```
- **Leitura N1:** padrão clássico de dicionário/força bruta automatizada vindo de IP externo (`203.0.113.45`), testando contas genéricas e tentando a conta `operador_backup`. Não houve autenticação bem-sucedida, e o `fail2ban` baniu o IP às `07:05:01`. Exige escalonamento ao N2 para bloqueio definitivo e revisão de exposição da porta 22.

### Caso C — Erro de digitação na recepção (`ALT-2026-002`)
```text
2026-12-18T07:31:05-03:00 srv-portal-01 portal-auth[884]: FAILED login user=maria.recepcao src=10.20.2.34 reason=bad_password
2026-12-18T07:33:40-03:00 srv-portal-01 portal-auth[884]: SUCCESS login user=maria.recepcao src=10.20.2.34
```
- **Leitura N1:** 6 erros seguidos de login válido a partir da mesma estação física da recepção (`estacao-recep-04`), compatível com troca recente de senha / Caps Lock ativado.
