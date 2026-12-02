# Fundamentos de CRM

Este guia apresenta conceitos introdutórios usados nos estudos de Salesforce CRM. Os exemplos são didáticos; os exercícios efetivamente informados estão documentados nos relatórios [Mondocorp](../../projetos/mondocorp/README.md) e [Get Cloudy](../../projetos/get-cloudy/README.md).

## O que é CRM

CRM (*Customer Relationship Management*, ou gestão do relacionamento com clientes) é a combinação de práticas e ferramentas usadas para organizar informações e interações com clientes atuais e potenciais. Uma visão compartilhada e atualizada pode ajudar equipes a acompanhar relacionamentos e atividades comerciais.

Salesforce é uma plataforma de CRM em nuvem que organiza esses dados em objetos, registros e campos, além de oferecer recursos que podem ser configurados para diferentes processos. A disponibilidade e o uso de recursos dependem da edição, da configuração da organização e das permissões do usuário.

## Objetos padrão estudados

Um **objeto** representa um tipo de informação; um **registro** é uma ocorrência individual desse tipo.

| Objeto | O que representa | Uso comercial |
|---|---|---|
| **Account (Conta)** | Uma empresa ou outra organização com a qual existe ou pode existir uma relação comercial | Reunir informações sobre a organização e servir de contexto para contatos e oportunidades |
| **Contact (Contato)** | Uma pessoa relacionada a uma conta | Registrar com qual pessoa a equipe se comunica e qual é sua relação com a organização |
| **Opportunity (Oportunidade)** | Uma possibilidade de negócio acompanhada no processo comercial | Organizar a etapa e a previsão de fechamento de um negócio potencial |

Em um cenário comum, uma conta pode estar relacionada a vários contatos e oportunidades. O contato representa a pessoa, enquanto a oportunidade acompanha uma possibilidade comercial. Campos de relacionamento conectam registros sem tornar os dados intercambiáveis.

## Por que a integridade dos dados importa

Registros corretos ajudam a evitar duplicidades, contatos associados à empresa errada e previsões comerciais inconsistentes. Na prática, a qualidade depende de informações atualizadas, campos preenchidos de forma coerente, regras de validação adequadas e acesso controlado. A configuração concreta dessas regras não foi documentada como parte dos laboratórios registrados aqui.

## Exemplo conceitual

Uma conta fictícia pode representar uma empresa; seus contatos representam pessoas relacionadas a ela; oportunidades registram negócios potenciais associados ao contexto comercial. Esse modelo ajuda a consultar a relação entre organização, pessoas e atividade comercial sem afirmar que uma oportunidade foi ganha ou que houve receita.

Para a execução efetivamente relatada, consulte o [laboratório Mondocorp](../../projetos/mondocorp/README.md). Para o exercício de conta e contato, consulte [Get Cloudy](../../projetos/get-cloudy/README.md).

## Continuidade dos estudos

- [Módulo Salesforce CRM](../../trailhead/salesforce-crm/README.md)
- [Unidades de Contas e contatos](../../trailhead/contas-e-contatos/README.md)

Esta documentação registra aprendizagem introdutória e não constitui certificação ou alegação de domínio profissional avançado.
