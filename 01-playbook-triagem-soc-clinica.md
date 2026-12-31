# 01 — Playbook de Triagem SOC N1 (Ambiente Clínica Fictícia)

> **Aviso:** Playbook elaborado para cenário **simulado** de portfólio (Clínica Saúde Vital). Não representa procedimentos internos de uma organização real.

## 1. Objetivo

Padronizar a análise inicial, classificação, documentação e escalonamento de alertas de autenticação (SSH, VPN e Portal de Agendamento) coletados pelo **Wazuh SIEM (uso básico)** em ambiente clínico.

## 2. Escopo e Ativos Críticos

| Ativo | IP (RFC 1918) | Papel no ambiente | Criticidade |
| --- | --- | --- | --- |
| `srv-portal-01` | `10.20.1.15` | Portal web de agendamentos e acesso administrativo Linux | Alta |
| `fw-borda-01` | `10.20.0.1` | Firewall de borda e concentrador VPN | Alta |
| `estacao-recep-04` | `10.20.2.34` | Estação de trabalho da recepção | Média |

## 3. Fluxo de Triagem (5 Etapas)

1. **Coleta e confirmação do alerta:** registrar ID do alerta, timestamp (UTC-3), regra Wazuh acionada, ativo afetado, IP de origem e usuário.
2. **Enriquecimento inicial:** verificar se o IP de origem é interno (LAN/VPN) ou externo, checar histórico recente no mesmo host e validar se há janela de mudança (`CHG`) aprovada.
3. **Correlação temporal:** analisar eventos nos 10 minutos anteriores e posteriores no `logs-simulados.log` (falhas seguidas de sucesso, múltiplos usuários testados, ação do Fail2ban/firewall).
4. **Classificação:**
   - **Verdadeiro Positivo (VP):** tentativa maliciosa confirmada ou comportamento anômalo sem autorização.
   - **Falso Positivo (FP):** alerta gerado por erro humano operacional ou comportamento legítimo que disparou a regra.
   - **Benigno / Autorizado:** atividade real fora do padrão habitual, porém validada por mudança ou solicitação formal.
5. **Ação e encerramento/escalonamento:** documentar na ficha de triagem, fechar em N1 (FP/Benigno) ou escalar ao N2 (VP Médio/Alto/Crítico) com pacote completo de evidências.

## 4. Matriz de Severidade e SLA (Simulados)

| Severidade | Critério de disparo | SLA de triagem N1 | Ação esperada |
| --- | --- | --- | --- |
| **Crítica** | Login administrativo externo bem-sucedido sem autorização ou suspeita de ransomware | 5 min | Escalonamento imediato ao N2 e coordenação |
| **Alta** | Força bruta externa (>= 10 falhas SSH em 5 min) ou tentativa em contas privilegiadas (`root`, `admin`) | 15 min | Recomendar bloqueio do IP e escalonar ao N2 |
| **Média** | Acesso administrativo fora do horário comercial ou múltiplas falhas internas sem sucesso | 30 min | Validar janela de mudança; se sem justificativa, escalar ao N2 |
| **Baixa** | Poucas falhas isoladas seguidas de login legítimo em estação interna | 60 min | Validar usuário/contexto e encerrar em N1 |

## 5. Critérios Obrigatórios de Escalonamento para N2

Escalone **imediatamente** se qualquer uma das condições abaixo for verdadeira:
- IP externo realizando varredura ou força bruta persistente em serviços administrativos (`SSH`/`VPN`).
- Tentativa de acesso a contas privilegiadas (`root`, `admin`, `suporte`) ou de serviço (`operador_backup`) a partir de origem não autorizada.
- Suspeita de comprometimento de credencial (falhas seguidas de sucesso de origem desconhecida).
- Ausência de registro de manutenção (`CHG`) para acesso administrativo fora do horário.
