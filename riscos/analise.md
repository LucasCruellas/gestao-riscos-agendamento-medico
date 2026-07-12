# Etapa 2 — Análise dos Riscos

Análise qualitativa dos riscos identificados na Etapa 1. Para cada risco são avaliados **probabilidade** e **impacto** (Baixo / Médio / Alto), resultando em um **nível de exposição**. Em seguida, são detalhados os impactos e os fatores condicionantes que influenciam a ocorrência.

## Critérios adotados

- **Probabilidade:** chance de o risco se materializar no horizonte do projeto.
- **Impacto:** severidade das consequências para prazo, custo, qualidade ou escopo.
- **Exposição:** combinação de probabilidade × impacto, usada para priorização.

| Probabilidade \ Impacto | Baixo | Médio | Alto |
|---|---|---|---|
| **Alta** | Médio | Alto | **Crítico** |
| **Média** | Baixo | Médio | Alto |
| **Baixa** | Baixo | Baixo | Médio |

## Quadro-resumo

| ID | Risco | Probabilidade | Impacto | Exposição |
|----|-------|:-------------:|:-------:|:---------:|
| R1 | Instabilidade na integração com o prontuário | Alta | Alto | **Crítico** |
| R2 | Documentação de API ausente / ruim | Alta | Médio | Alto |
| R3 | Mudanças frequentes no sistema externo | Média | Alto | Alto |
| R4 | Volatilidade de requisitos no agendamento | Alta | Médio | Alto |
| R5 | Estouro de prazo | Alta | Alto | **Crítico** |
| R6 | Sobrecarga da equipe | Alta | Médio | Alto |
| R7 | Gargalo em testes/qualidade | Média | Médio | Médio |
| R8 | Defeitos em funcionalidades críticas | Média | Alto | Alto |
| R9 | Segurança e privacidade de dados de saúde | Baixa | Alto | Médio |
| R10 | Falha de comunicação com stakeholders | Média | Médio | Médio |

---

## Análise detalhada

### R1 — Instabilidade na integração com o prontuário — *Crítico*
- **Impacto:** compromete uma funcionalidade crítica para a entrega; pode inviabilizar o agendamento que dependa de dados do prontuário e gerar retrabalho contínuo.
- **Fatores condicionantes:** ausência de documentação (R2), mudanças do fornecedor (R3) e falta de controle sobre o ambiente externo.

### R2 — Documentação de API ausente / ruim — *Alto*
- **Impacto:** aumenta o tempo de desenvolvimento e depuração; eleva a probabilidade de erros de implementação.
- **Fatores condicionantes:** dependência do fornecedor externo; canais de suporte lentos ou inexistentes.

### R3 — Mudanças frequentes no sistema externo — *Alto*
- **Impacto:** quebra integrações já concluídas, gerando retrabalho não planejado e atrasos.
- **Fatores condicionantes:** ausência de versionamento/contrato estável de API; falta de comunicação prévia do terceiro.

### R4 — Volatilidade de requisitos no agendamento — *Alto*
- **Impacto:** revisão de código e testes já feitos; risco de "scope creep" e de perda de foco no essencial.
- **Fatores condicionantes:** requisitos não congelados; ausência de processo formal de controle de mudanças; múltiplos stakeholders com prioridades distintas.

### R5 — Estouro de prazo — *Crítico*
- **Impacto:** atraso na entrega, aumento de custo e possível perda de confiança dos stakeholders.
- **Fatores condicionantes:** efeito cumulativo de R1, R3, R4 e R6; estimativas iniciais otimistas.

### R6 — Sobrecarga da equipe — *Alto*
- **Impacto:** queda de produtividade e de qualidade; maior chance de defeitos; risco de desmotivação e turnover.
- **Fatores condicionantes:** aumento de escopo sem ajuste de prazo/recursos; equipe enxuta.

### R7 — Gargalo em testes/qualidade — *Médio*
- **Impacto:** acúmulo de itens aguardando validação; defeitos podem chegar a produção.
- **Fatores condicionantes:** relação de 4 devs para 1 tester; entregas concentradas no fim do ciclo.

### R8 — Defeitos em funcionalidades críticas — *Alto*
- **Impacto:** afeta diretamente a experiência do usuário e a confiabilidade do produto (agendamento, notificações).
- **Fatores condicionantes:** regras de negócio recém-alteradas (R4) e dependências instáveis (R1).

### R9 — Segurança e privacidade de dados de saúde — *Médio*
- **Impacto:** exposição de dados sensíveis, sanções legais e dano reputacional — impacto alto se ocorrer, ainda que a probabilidade seja mais baixa.
- **Fatores condicionantes:** pressão por prazo levando a atalhos; requisitos de conformidade (LGPD) tratados tardiamente.

### R10 — Falha de comunicação com stakeholders — *Médio*
- **Impacto:** decisões tardias, desalinhamento de expectativas e priorização inadequada.
- **Fatores condicionantes:** ausência de rotina de reporte de status; mudanças e riscos não comunicados a tempo.

---

> **Observação:** os riscos com maior exposição (**R1, R5, R2, R3, R4, R6 e R8**) são tratados prioritariamente na Etapa 3.
