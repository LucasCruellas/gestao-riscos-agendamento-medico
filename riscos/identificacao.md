# Etapa 1 — Identificação de Riscos

Com base no cenário do projeto de agendamento de consultas médicas, foram identificados os riscos abaixo. Cada risco recebeu um identificador (`R1`, `R2`, ...) para referência nas etapas seguintes.

---

## R1 — Instabilidade na integração com o sistema de prontuário

**Descrição:** A integração com o sistema externo de prontuário apresenta comportamento instável, com falhas intermitentes de comunicação e respostas inconsistentes.

**Contexto de ocorrência:** Ocorre principalmente durante o consumo da API do prontuário, agravado pela ausência de documentação clara e por mudanças recentes no sistema externo, sobre as quais a equipe não tem controle. Como essa integração é crítica para a entrega, qualquer instabilidade compromete funcionalidades centrais.

---

## R2 — Ausência ou baixa qualidade da documentação de API

**Descrição:** A API do sistema de prontuário não possui documentação adequada, dificultando o entendimento de contratos, parâmetros, formatos de resposta e códigos de erro.

**Contexto de ocorrência:** Manifesta-se sempre que a equipe precisa implementar, ajustar ou depurar a integração. Aumenta o tempo de desenvolvimento por depender de tentativa e erro ou de contato direto com o fornecedor externo.

---

## R3 — Mudanças frequentes no sistema externo (dependência de terceiros)

**Descrição:** Alterações realizadas pelo fornecedor do prontuário, sem aviso ou versionamento adequado, podem quebrar a integração já desenvolvida.

**Contexto de ocorrência:** Pode acontecer a qualquer momento, pois o cronograma do terceiro é independente do projeto. Retrabalho não planejado é gerado quando o contrato da API muda.

---

## R4 — Volatilidade de requisitos no fluxo de agendamento

**Descrição:** Stakeholders solicitaram novas validações e regras de negócio no fluxo de agendamento, alterando requisitos já em desenvolvimento.

**Contexto de ocorrência:** Ocorre em fase intermediária, quando parte do fluxo já foi implementada. Novas regras exigem revisão de código, testes e, possivelmente, redesenho de partes do sistema.

---

## R5 — Estouro de prazo (atraso no cronograma)

**Descrição:** As estimativas iniciais podem não ser cumpridas devido ao acúmulo de fatores como retrabalho, mudanças de escopo e problemas de integração.

**Contexto de ocorrência:** Tende a se materializar à medida que instabilidades técnicas e mudanças de requisitos consomem tempo não previsto no planejamento original.

---

## R6 — Sobrecarga da equipe

**Descrição:** A equipe (4 desenvolvedores e 1 tester) relata aumento da carga de trabalho e dificuldade para cumprir prazos.

**Contexto de ocorrência:** Intensifica-se quando o escopo cresce sem ajuste de prazo/recursos. Pode levar a queda de produtividade, erros e, no limite, ao afastamento de membros.

---

## R7 — Gargalo na qualidade / testes

**Descrição:** Com apenas 1 tester para uma equipe de 4 desenvolvedores, a capacidade de teste pode não acompanhar o ritmo de desenvolvimento.

**Contexto de ocorrência:** Ocorre quando várias funcionalidades ficam prontas em paralelo e formam fila de validação, aumentando o risco de defeitos escaparem para produção.

---

## R8 — Defeitos em funcionalidades críticas (notificações e agendamento)

**Descrição:** Falhas em notificações ou no núcleo de agendamento afetam diretamente a proposta de valor do aplicativo.

**Contexto de ocorrência:** Podem surgir tanto de regras de negócio recém-alteradas quanto de dependências instáveis (ex.: dado do prontuário que alimenta o agendamento).

---

## R9 — Risco de segurança e privacidade de dados de saúde

**Descrição:** O aplicativo lida com dados sensíveis de saúde, o que exige cuidados de segurança, consentimento e conformidade (por exemplo, LGPD).

**Contexto de ocorrência:** A integração instável e a pressão por prazos podem levar a atalhos que exponham dados ou descumpram exigências legais.

---

## R10 — Falha de comunicação com stakeholders

**Descrição:** Expectativas desalinhadas sobre escopo, prazos e impacto das mudanças podem gerar insatisfação e decisões tardias.

**Contexto de ocorrência:** Ocorre quando mudanças de requisitos e riscos técnicos não são comunicados a tempo, dificultando priorização e apoio à decisão.

---

> **Nota sobre uso de LLM:** a lista acima foi construída com apoio de um LLM, usado para ampliar a cobertura de categorias de risco (técnicos, de escopo, de cronograma, de pessoas, de fornecedor e de conformidade) a partir do cenário descrito. As descrições foram revisadas e adaptadas ao contexto específico do projeto.
