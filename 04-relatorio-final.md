# 04 — Relatório Final de Triagem e Resposta Inicial

> **Aviso de simulação:** Este relatório documenta um exercício **100% fictício** de triagem SOC N1 na "Clínica Saúde Vital". Os dados servem exclusivamente para demonstração técnica de portfólio.

## 1. Resumo Executivo

Na janela analisada (`2026-12-18`, de `06:40` a `08:15` UTC-3), foram triados **3 alertas** gerados pelo monitoramento simulado no Wazuh:

- **1 Verdadeiro Positivo (`ALT-2026-001` — Severidade Alta):** ataque automatizado de força bruta SSH contra `srv-portal-01` a partir do IP externo `203.0.113.45`. **Não houve acesso bem-sucedido**; o IP foi banido pelo `fail2ban` às `07:05:01` e o caso foi **escalado para N2**.
- **1 Falso Positivo (`ALT-2026-002` — Severidade Baixa):** falhas de digitação de senha pela usuária `maria.recepcao` na estação interna `estacao-recep-04`, encerrado em N1.
- **1 Atividade Benigna/Autorizada (`ALT-2026-003` — Severidade Média):** manutenção preventiva realizada por `carlos.ti` via VPN (`CHG-0412`), encerrado em N1.

## 2. Impacto e Risco Observado

- **Confidencialidade:** sem evidência de vazamento ou login não autorizado no período analisado.
- **Integridade:** nenhuma alteração indevida de serviço ou arquivo registrada nos logs coletados.
- **Disponibilidade:** nenhum impacto percebido no portal de agendamento (`srv-portal-01`), embora a exposição direta do SSH na internet mantenha risco elevado de ataques contínuos.

## 3. Ações Executadas pelo SOC N1

1. Correlação dos logs de SSH, firewall/VPN e portal web no arquivo `logs-simulados.log`.
2. Classificação e documentação dos 3 alertas nas fichas individuais (`03-fichas-de-triagem.md`).
3. Validação da mudança aprovada `CHG-0412` antes do encerramento do alerta fora do horário.
4. Preparação de pacote de evidências e escalonamento de `ALT-2026-001` ao Analista SOC N2.

## 4. Recomendações Priorizadas

| Prioridade | Recomendação | Objetivo |
| --- | --- | --- |
| **Alta** | Restringir a porta `22/TCP` (SSH) exclusivamente à rede interna e VPN | Eliminar superfície de força bruta vinda da internet |
| **Alta** | Bloquear permanentemente `203.0.113.45` no `fw-borda-01` (após validação N2) | Impedir reincidência após expiração do ban temporário |
| **Média** | Desabilitar login SSH por senha e exigir chave SSH + MFA na VPN | Reduzir risco de comprometimento de credenciais |
| **Média** | Revisar necessidade e expiração da conta `operador_backup` | Aplicar princípio do menor privilégio |
| **Baixa** | Ajustar regra do portal web para reduzir ruído de erros rápidos seguidos de login válido | Diminuir fadiga de alertas no N1 |

## 5. Passagem de Turno / Handoff para N2

- **Ticket em aberto:** `ALT-2026-001` (`203.0.113.45` → `srv-portal-01`).
- **Pendência para N2:** confirmar bloqueio permanente no firewall, verificar se há logs de outros hosts com o mesmo IP nos últimos 7 dias e validar endurecimento do `sshd_config`.
