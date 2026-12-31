# Playbook de Triagem SOC N1 — 5 Cenários (Clínica de Saúde)

**Base:** Clínica Vida Plena (simulação, LGPD)  
**Público:** Analista SOC N1  
**Regra de ouro:** proteger o paciente e o dado, sem parar o atendimento.

> ⚠️ **Simulação:** todos os cenários, logs, usuários e IPs deste documento são fictícios, criados para estudo e portfólio.

---

## Fluxo Geral do Alerta (N1)

1. **Registrar** — abrir chamado com hora exata (relógio do log), fonte e descrição bruta.
2. **Classificar** — definir severidade inicial (na dúvida, escolha a maior).
3. **Triar** — responder com evidências: *o quê, quando, quem, de onde, houve sucesso, alcance e dado de paciente afetado*.
4. **Decidir** — Falso Positivo (documentar e encerrar) ou Verdadeiro Positivo / Inconclusivo (conter e escalonar).
5. **Conter** — aplicar apenas ações permitidas ao N1.
6. **Escalonar** — entregar fatos objetivos ao N2/gestão.

---

## 1. Força Bruta (foco de estudo)

* **Sinal:** falhas repetidas de senha, login externo incomum ou sucesso após rajada de tentativas.
* **Triagem N1:**
  * Checar usuário, IP de origem (interno/externo) e horário exato no log.
  * Comparar quantidade de falhas vs. se houve **sucesso** (`LOGIN_SUCCESS`).
  * Verificar se a conta possui MFA ativo e se houve acesso ao prontuário eletrônico (PEP).
  * Confirmar com o usuário/escala se foi erro legítimo ou tentativa de acesso real.
* **VP vs. FP:**
  * **Verdadeiro Positivo (VP):** rajada vinda de IP externo/incomum, conta ativa ou login bem-sucedido após várias falhas.
  * **Falso Positivo (FP):** erro legítimo de digitação do próprio usuário na rede interna ou atualização/serviço mal configurado.
* **Contenção N1:** bloquear conta temporariamente, revogar sessões ativas, forçar reset de senha e bloquear o IP no firewall.
* **Escalonar N2:** se houver login válido externo, conta com privilégio alto ou qualquer acesso a dado de paciente.

---

## 2. Phishing com Credencial

* **Sinal:** e-mail suspeito se passando por convênio/fornecedor, relato de usuário, clique ou login em página externa.
* **Triagem N1:**
  * Validar cabeçalho/autenticação (SPF/DKIM) e domínio do remetente.
  * Levantar quantas caixas receberam a mensagem.
  * Checar logs de proxy para confirmar quem clicou, enviou credencial ou baixou anexo.
* **Contenção N1:** remover o e-mail de todas as caixas, bloquear remetente/domínio, resetar senha de quem digitou credencial, revogar sessões e enviar aviso curto (sem culpa) para a equipe.
* **Escalonar N2:** se houver envio de credencial ou download/execução de anexo.

---

## 3. Tentativa de Ransomware / Malware

* **Sinal:** alerta de EDR/antivírus indicando renomeação em massa de arquivos, criptografia ou processo suspeito.
* **Triagem N1:**
  * Confirmar a estação, o processo e o caminho afetado.
  * Verificar se o escopo está restrito a pasta local ou se alcançou servidor de arquivos/PEP.
  * Checar integridade e isolamento do backup.
* **Contenção N1:** **desconectar a estação da rede imediatamente (sem desligar, para preservar evidência em memória)**, isolar/etiquetar e colocar arquivo suspeito em quarentena (sem executar). Manter o restante da recepção operando.
* **Escalonar N2:** **imediato** (severidade Crítica e risco LGPD).

---

## 4. Acesso Indevido / Sessão Dupla

* **Sinal:** mesma conta autenticada em dois locais/IPs ao mesmo tempo ou login fora do expediente.
* **Triagem N1:**
  * Confirmar se o usuário estava trabalhando, de folga ou de férias.
  * Validar IP de origem e histórico recente.
  * Auditar logs do PEP para checar módulos acessados, abertura de prontuários ou exportação de dados.
* **Contenção N1:** bloquear conta temporariamente e revogar sessões ativas.
* **Escalonar N2:** se houver leitura/exportação de prontuários ou se a triagem não for concluída em 30 minutos.

---

## 5. Varredura de Rede / Tráfego Anômalo

* **Sinal:** múltiplas conexões/portas fora do padrão, tráfego para IP desconhecido ou dispositivo do Wi-Fi de pacientes tentando acessar a rede interna.
* **Triagem N1:**
  * Identificar IP de origem, destino, porta e se o firewall já bloqueou o tráfego.
  * Checar mudanças recentes (manutenção, fornecedor ou novo equipamento).
  * Confirmar se houve comunicação bem-sucedida com servidores críticos ou PEP.
* **Contenção N1:** bloquear IP/origem no firewall e registrar horário e motivo.
* **Escalonar N2:** se houver movimentação lateral na rede interna ou alcance em servidor/PEP.

---

## Resumo de Escalonamento (Handoff N1 → N2)

Ao escalonar qualquer Verdadeiro Positivo, entregar sempre:

1. **Resumo em 3 linhas** (o que aconteceu, qual o risco, qual o status atual).
2. **Linha do tempo** com horários do log.
3. **Evidências** (logs, IPs, usuário, estação, processo).
4. **Contenção já aplicada** e quem autorizou.
5. **Motivo do escalonamento** e impacto comprovado em dados de pacientes.

**Proibido ao N1 sem autorização do N2/gestão:** desligar servidor, apagar logs, formatar estação antes da coleta, pagar resgate ou comunicar pacientes/ANPD por iniciativa própria.
