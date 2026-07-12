# Gestão de Riscos — Aplicativo de Agendamento de Consultas Médicas

## Descrição do projeto

Este repositório documenta uma atividade prática de **gestão de riscos em projetos de software**, aplicada ao desenvolvimento de um aplicativo móvel para **agendamento de consultas médicas**.

O sistema contempla funcionalidades como:

- Cadastro de usuários;
- Gestão de agenda médica;
- Agendamento de consultas;
- Notificações;
- Integração com um sistema externo de prontuário.

O projeto está em **fase intermediária de desenvolvimento**: parte das funcionalidades já foi implementada e outras seguem em progresso. A equipe é composta por **4 desenvolvedores e 1 tester**, e a **integração com o sistema externo de prontuário é crítica** para a entrega.

Nas últimas semanas surgiram desafios relevantes: instabilidade na integração com o prontuário (falta de documentação de API e mudanças no sistema externo), solicitações de alteração de requisitos no fluxo de agendamento por parte dos stakeholders e aumento da carga de trabalho da equipe, com dificuldade de cumprir prazos.

## Objetivo do exercício

O objetivo é aplicar, de ponta a ponta, o processo de **gerenciamento de riscos** de um projeto de software, produzindo os seguintes entregáveis:

1. **Identificação de riscos** — levantamento dos riscos associados ao projeto, com descrição e contexto de ocorrência.
2. **Análise dos riscos** — análise qualitativa de probabilidade e impacto, com fatores condicionantes.
3. **Estratégias de resposta** — definição de estratégias (evitar, mitigar, transferir ou aceitar) para os riscos mais relevantes, com justificativa e ações associadas.
4. **Comunicação para stakeholders** — elaboração de uma comunicação clara e acessível sobre a situação do projeto, com foco em tomada de decisão.

O apoio de um **LLM (Large Language Model)** foi utilizado como ferramenta de suporte à identificação de riscos e à elaboração da comunicação.

## Organização do repositório

```
gestao-riscos-agendamento-medico/
├── README.md                      # Este arquivo: descrição, objetivo e organização
├── riscos/
│   ├── identificacao.md           # Etapa 1 — Identificação de riscos
│   ├── analise.md                 # Etapa 2 — Análise qualitativa dos riscos
│   └── respostas.md               # Etapa 3 — Estratégias de resposta aos riscos
└── comunicacao/
    └── status-stakeholders.md     # Etapa 4 — Comunicação da situação aos stakeholders
```

- A pasta **`riscos/`** concentra o ciclo analítico do gerenciamento de riscos: identificar, analisar e responder.
- A pasta **`comunicacao/`** contém o material voltado aos stakeholders, com linguagem acessível a público não técnico.
- O **histórico de commits** representa a evolução da atividade ao longo das etapas.
