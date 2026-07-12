# Etapa 3 — Definição de Estratégias de Resposta

Para os riscos mais relevantes (maior exposição na Etapa 2), foram definidas estratégias de resposta. Cada estratégia utiliza uma das quatro abordagens clássicas: **evitar**, **mitigar**, **transferir** ou **aceitar**.

## Quadro-resumo das estratégias

| ID | Risco | Estratégia |
|----|-------|-----------|
| R1 | Instabilidade na integração com o prontuário | Mitigar |
| R2 | Documentação de API ausente / ruim | Mitigar |
| R3 | Mudanças frequentes no sistema externo | Transferir + Mitigar |
| R4 | Volatilidade de requisitos no agendamento | Evitar (controle de mudanças) |
| R5 | Estouro de prazo | Mitigar |
| R6 | Sobrecarga da equipe | Mitigar |
| R8 | Defeitos em funcionalidades críticas | Mitigar |
| R9 | Segurança e privacidade de dados | Mitigar |
| R7 | Gargalo em testes | Aceitar (com monitoramento) |

---

## R1 — Instabilidade na integração com o prontuário → **Mitigar**
- **Justificativa:** a integração é crítica e não pode ser eliminada, mas o risco pode ser reduzido com desacoplamento e resiliência.
- **Ações associadas:**
  - Implementar camada de abstração (adapter) entre o app e a API do prontuário;
  - Adotar timeouts, *retries* com *backoff* e *circuit breaker*;
  - Criar mecanismo de fila/reprocessamento e um modo de contingência (fallback) quando o prontuário estiver indisponível;
  - Monitorar disponibilidade e registrar logs de falha da integração.

## R2 — Documentação de API ausente / ruim → **Mitigar**
- **Justificativa:** não é possível obrigar o fornecedor a documentar, mas é possível reduzir a dependência dessa lacuna.
- **Ações associadas:**
  - Produzir documentação interna a partir de engenharia reversa dos contratos observados;
  - Manter uma coleção de requisições (ex.: Postman) e testes de contrato;
  - Formalizar canal de dúvidas com o fornecedor e registrar respostas.

## R3 — Mudanças frequentes no sistema externo → **Transferir + Mitigar**
- **Justificativa:** parte do risco deve ser formalizada contratualmente com o fornecedor (transferência), enquanto a equipe se protege tecnicamente (mitigação).
- **Ações associadas:**
  - Negociar SLA e política de versionamento/aviso prévio de mudanças com o fornecedor;
  - Criar testes automatizados de contrato que acusem quebras rapidamente;
  - Isolar a integração para limitar o impacto de mudanças ao adapter.

## R4 — Volatilidade de requisitos no agendamento → **Evitar** (via controle de mudanças)
- **Justificativa:** evitar o descontrole de escopo estabelecendo um processo formal, sem impedir mudanças legítimas — apenas ordenando-as.
- **Ações associadas:**
  - Instituir processo de controle de mudanças (avaliação de impacto em prazo/custo antes de aceitar);
  - Congelar requisitos por sprint e priorizar mudanças em backlog;
  - Registrar decisões e obter aprovação dos stakeholders para cada alteração.

## R5 — Estouro de prazo → **Mitigar**
- **Justificativa:** o prazo é sensível ao efeito cumulativo de outros riscos; a resposta é reduzir probabilidade e impacto.
- **Ações associadas:**
  - Repriorizar escopo (MVP) e negociar entregas incrementais;
  - Replanejar cronograma com folga para retrabalho de integração;
  - Acompanhar velocidade (burndown) e antecipar desvios.

## R6 — Sobrecarga da equipe → **Mitigar**
- **Justificativa:** manter a equipe produtiva e saudável é essencial para a entrega.
- **Ações associadas:**
  - Ajustar escopo/prazo ao invés de exigir horas extras;
  - Redistribuir tarefas e proteger o time de novas demandas não priorizadas;
  - Avaliar reforço temporário (ex.: apoio pontual em QA) e monitorar sinais de esgotamento.

## R8 — Defeitos em funcionalidades críticas → **Mitigar**
- **Justificativa:** falhas em agendamento e notificações afetam diretamente o valor do produto.
- **Ações associadas:**
  - Aumentar cobertura de testes automatizados nas regras críticas;
  - Revisar código (code review) e usar ambientes de homologação;
  - Definir *definition of done* clara para funcionalidades críticas.

## R9 — Segurança e privacidade de dados de saúde → **Mitigar**
- **Justificativa:** o impacto legal/reputacional é alto demais para ser aceito passivamente.
- **Ações associadas:**
  - Aplicar criptografia em trânsito e em repouso; controle de acesso por perfil;
  - Revisar conformidade (LGPD), consentimento e minimização de dados;
  - Incluir requisitos de segurança no *definition of done*.

## R7 — Gargalo em testes → **Aceitar** (com monitoramento)
- **Justificativa:** com equipe enxuta, reforçar QA imediatamente pode não ser viável; o risco é tolerável se monitorado e apoiado por automação (ligada ao R8).
- **Ações associadas:**
  - Monitorar a fila de testes e o tempo de validação;
  - Compensar com automação e testes feitos pelos próprios desenvolvedores;
  - Reavaliar a necessidade de reforço caso o gargalo cresça.

---

> **Nota:** as estratégias devem ser revisadas periodicamente. Riscos aceitos (R7) precisam de gatilhos de reavaliação; riscos mitigados exigem verificação da eficácia das ações ao longo das sprints.
