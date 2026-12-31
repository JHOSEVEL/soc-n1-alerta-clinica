# Checklist Operacional — Analista SOC N1 (Clínica de Saúde)

**Base:** Clínica Vida Plena (simulação, LGPD)  
**Regra de ouro:** proteger o paciente e o dado, sem parar o atendimento.

> ⚠️ **Simulação:** checklist criado para estudo e portfólio de Analista SOC N1, alinhado ao playbook de 5 cenários e ao incidente `INC-2026-031`.

---

## 1. Receber e Registrar
- [ ] Abrir chamado com horário exato do log (não apenas a hora em que o alerta foi lido).
- [ ] Registrar fonte do alerta (`mail-gateway`, `proxy`, `auth-gw`, `pep-audit`, `firewall`, `edr`, `siem`).
- [ ] Copiar a descrição bruta do evento e definir severidade inicial (**na dúvida, escolha a maior**).

## 2. Triar com Evidências (7 perguntas)
- [ ] **O quê** aconteceu? (ex.: phishing, força bruta, renomeação em massa, sessão dupla, varredura)
- [ ] **Quando** começou e terminou? (horários exatos no log)
- [ ] **Quem** foi o usuário ou serviço envolvido?
- [ ] **De onde** veio? (IP interno/VPN/Wi-Fi guest ou IP externo)
- [ ] **Houve sucesso?** (comparar `FAILED_LOGIN` vs. `LOGIN_SUCCESS`, `POST` de senha ou execução de arquivo)
- [ ] **Qual o alcance?** (1 estação local ou alcançou outras estações / `SRV-ARQ` / PEP?)
- [ ] **Dado de paciente afetado?** (verificar `pep-audit`: prontuários abertos e `export=true/false`)

## 3. Classificar (VP vs. FP)
- [ ] Conferir se há janela de manutenção, rotação de senha ou justificativa confirmada pela TI/gestão (como `INC-2026-033` e `INC-2026-034`).
- [ ] Classificar explicitamente como **Verdadeiro Positivo (VP)**, **Falso Positivo (FP)** ou **Inconclusivo**.
- [ ] Se for **FP**, documentar a evidência e encerrar em N1.
- [ ] Se for **VP** ou **Inconclusivo**, seguir para contenção e escalonamento.

## 4. Conter o Básico Permitido ao N1
- [ ] **Phishing:** remover e-mail de todas as caixas, bloquear domínio/remetente e avisar a equipe sem culpa.
- [ ] **Credencial / Força Bruta:** forçar reset de senha, revogar sessões ativas, bloquear conta temporariamente e bloquear IP no firewall.
- [ ] **Ransomware / Malware:** desconectar a estação da rede **sem desligar** (para preservar evidência em memória) e isolar o arquivo suspeito.
- [ ] **Sem parar a clínica:** manter as demais estações da recepção e atendimento funcionando.

## 5. Escalonar para N2 / Gestão (Handoff)
- [ ] Resumo em 3 linhas (o que aconteceu, qual o risco, status atual).
- [ ] Linha do tempo com horários exatos do log.
- [ ] Evidências anexadas (logs, IPs, usuário, estação, processo/hash).
- [ ] Contenção já aplicada e quem autorizou.
- [ ] Motivo do escalonamento e impacto comprovado em dados de pacientes (LGPD).

## 6. O que o N1 NÃO pode fazer sem autorização
- [ ] Não desligar servidor.
- [ ] Não apagar logs.
- [ ] Não formatar estação antes da coleta de evidências.
- [ ] Não pagar resgate.
- [ ] Não comunicar pacientes ou ANPD por iniciativa própria.

## 7. Fechamento de Turno
- [ ] Atualizar fichas de triagem (`03-fichas-de-triagem.md`).
- [ ] Listar chamados ainda abertos e pontos para o N2 monitorar no próximo turno (ex.: `INC-2026-035` e conta `r.souza`).
