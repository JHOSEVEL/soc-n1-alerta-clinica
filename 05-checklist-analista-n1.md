# 05 — Checklist Operacional do Analista SOC N1

Use este checklist para padronizar a triagem, documentação e passagem de turno em alertas de autenticação.

## Etapa 1 — Recepção e Registro
- [ ] Confirmar ID do alerta, timestamp (com fuso horário) e regra Wazuh acionada.
- [ ] Identificar ativo alvo, hostname, IP interno e criticidade do serviço.
- [ ] Registrar IP de origem, porta de destino e usuário envolvido.

## Etapa 2 — Investigação e Correlação
- [ ] Diferenciar se a origem é externa (Internet), interna (LAN) ou VPN corporativa.
- [ ] Checar eventos nos 10 minutos anteriores e posteriores ao alerta.
- [ ] Verificar se houve **sucesso** após múltiplas falhas de autenticação.
- [ ] Conferir se há janela de mudança (`CHG`) ou manutenção programada autorizada.
- [ ] Validar se controles automáticos (ex.: `fail2ban` / firewall) atuaram sobre o IP.

## Etapa 3 — Classificação e Decisão
- [ ] Classificar explicitamente como **Verdadeiro Positivo**, **Falso Positivo** ou **Benigno/Autorizado**.
- [ ] Definir severidade conforme matriz do playbook (`Baixa`, `Média`, `Alta` ou `Crítica`).
- [ ] Para **VP Médio/Alto/Crítico**, preparar escalonamento imediato ao N2.

## Etapa 4 — Documentação e Handoff
- [ ] Preencher ficha de triagem com evidências copiadas fielmente do log.
- [ ] Registrar ações executadas e recomendações objetivas de contenção.
- [ ] Garantir que não há dados sensíveis reais expostos em relatórios de laboratório/portfólio.
- [ ] Atualizar resumo de passagem de turno com tickets ainda abertos e pendências do N2.
