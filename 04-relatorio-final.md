# Relatório Final de Triagem SOC N1 — Clínica Vida Plena

**Data do turno:** `10/03/2026`  
**Analista:** Josevel Alves Silva (SOC N1)  
**Incidente principal:** `INC-2026-031`

> **Simulação:** clínica, usuários, IPs, domínios e logs são 100% fictícios, criados para estudo e portfólio.

---

## 1. O que aconteceu (em resumo simples)

Durante o turno da manhã, a recepção recebeu um e-mail falso se passando por convênio (`suporte@convenio-saude-seguro.example`). Na estação **`REC-02`**, a usuária **`m.costa`** clicou no link, digitou a senha e baixou um arquivo suspeito chamado `atualizacao.exe`.

Pouco depois, houve um login externo na conta dela no sistema da clínica (PEP) usando o IP **`203.0.113.77`** (sem MFA). Em seguida, o antivírus/EDR detectou o arquivo `atualizacao.exe` tentando renomear **37 arquivos** dentro da pasta temporária da estação (`C:\Users\m.costa\Temp`).

**Resultado:** o problema foi contido a tempo. **Nenhum prontuário de paciente foi aberto ou exportado**, e o arquivo não se espalhou para outros computadores ou para o servidor.

---

## 2. Linha do tempo resumida (`INC-2026-031`)

- **`07:42`** — E-mail de phishing chegou em 4 caixas da recepção (`spf=fail`, `dkim=none`).
- **`07:51–07:52`** — Clique no link, envio de senha e download de `atualizacao.exe` na `REC-02`.
- **`08:03`** — Recepção avisou o suporte por telefone e o chamado `INC-2026-031` foi aberto.
- **`08:18–08:19`** — E-mail removido das 4 caixas, domínio bloqueado, senha resetada e 2 sessões encerradas.
- **`08:21–08:25`** — Login externo (`203.0.113.77`) no módulo `agenda` (0 prontuários abertos).
- **`08:35`** — Conta `m.costa` bloqueada temporariamente e caso escalado para N2 e gestão.
- **`08:52`** — EDR alertou renomeação em massa de 37 arquivos em `Temp` (severidade Crítica).
- **`08:55`** — Estação `REC-02` desconectada da rede (mantida ligada para não perder evidências).
- **`09:10–09:40`** — N2 confirmou tentativa de ransomware apenas local; demais estações e servidor limpos, backup íntegro.
- **`16:00`** — Chamado encerrado como **Verdadeiro Positivo** (severidade final: **Alta**).

---

## 3. O que foi feito pelo N1 (Contenção inicial)

- Apagou o e-mail suspeito das 4 caixas de entrada.
- Bloqueou o domínio falso no firewall.
- Trocou a senha da conta `m.costa`, encerrou sessões abertas e depois bloqueou a conta temporariamente.
- Desconectou a `REC-02` da rede sem desligar o computador.
- Escalou o caso para o N2 e informou a gestão sobre o impacto (sem vazamento de dados / LGPD).

---

## 4. Outros chamados do mesmo turno

| Chamado | Tipo | O que era | Situação |
| --- | --- | --- | --- |
| `INC-2026-032` | Verdadeiro Positivo | Força bruta com sucesso na conta `r.souza` (`198.51.100.44`, sem MFA) | Conta e IP bloqueados; monitorar |
| `INC-2026-033` | Falso Positivo | Falhas de senha do `svc-backup` durante troca agendada pela TI | Encerrado |
| `INC-2026-034` | Atividade esperada | Exportação de 120 registros no faturamento (`recepcao3`), confirmada pela gestão | Encerrado |
| `INC-2026-035` | Em aberto (N2) | Tentativa de conexão bloqueada na `REC-04` para `93.184.216.34:4444` | Passado para o próximo turno |

---

## 5. Lições aprendidas e melhorias simples

1. **Ativar MFA (duplo fator) para todas as contas** — evitaria os logins externos em `m.costa` e `r.souza` mesmo com senha descoberta.
2. **Bloquear download/execução de `.exe` por e-mail e navegador na recepção.**
3. **Treinamento rápido contra phishing** — reforçar que a equipe pode avisar imediatamente sem culpa (como fez a `recepcao1`).
4. **Manter backup isolado e testado** — no turno, o backup de `SRV-ARQ` (`48.2 GB`) estava íntegro e salvo em cofre isolado.

---

## 6. Passagem de turno (N1 → N2)

- **`INC-2026-031`:** encerrado, com `REC-02` recolhida para análise e sem impacto em dados de pacientes.
- **Pendências para N2:** acompanhar o **`INC-2026-035`** (`REC-04`) e manter monitoramento da conta **`r.souza`** e do IP `198.51.100.44`.
