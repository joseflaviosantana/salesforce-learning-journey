# Fundamentos de CRM e objetos padrão

## Apresentação

Este guia autoral fornece a base conceitual para os módulos e laboratórios Salesforce documentados no repositório. As explicações não substituem a configuração prática de uma organização.

## Objetivos de aprendizagem

- Explicar o papel de um CRM no acompanhamento de clientes.
- Diferenciar Account, Contact e Opportunity.
- Compreender relações entre registros, qualidade de dados e limites de exemplos conceituais.

## Tecnologias e escopo

Os conceitos são estudados no contexto do Salesforce e do Trailhead. Os laboratórios relacionados usam o Playground de treinamento conforme informado; nome e edição da organização não estão documentados. Este guia não relata código, consultas SOQL, Flow ou integrações executados.

## Fundamentação teórica

**CRM** (*Customer Relationship Management*, gestão do relacionamento com clientes) combina práticas e ferramentas para organizar informações e interações com clientes atuais e potenciais. O Salesforce organiza informações em objetos, registros e campos e oferece recursos configuráveis conforme a edição, as permissões e as necessidades da organização.

Um **objeto** representa uma categoria de informação; um **registro** é uma ocorrência dessa categoria.

| Objeto | Representação | Contexto de uso |
|---|---|---|
| **Account (Conta)** | Empresa ou organização | Agrupa informações da organização e fornece contexto a contatos e oportunidades |
| **Contact (Contato)** | Pessoa relacionada a uma conta | Identifica a pessoa com quem a equipe se relaciona |
| **Opportunity (Oportunidade)** | Negócio potencial acompanhado no processo comercial | Registra a etapa do processo e uma data prevista de fechamento |

Uma conta pode estar relacionada a vários contatos e oportunidades. Um contato representa uma pessoa; uma oportunidade representa uma possibilidade de negócio. Uma etapa comercial não significa que houve venda ou receita.

### Outros relacionamentos estudados

- **Direto e indireto:** o relacionamento direto liga o contato a uma conta principal; o recurso de contatos associados a várias contas pode representar relações adicionais.
- **Hierarquia de contas:** **Conta pai** pode organizar contas relacionadas, por exemplo, uma organização e unidades locais.
- **Equipes de conta:** permitem organizar colaboradores associados à conta; funções e permissões dependem da configuração e dos níveis de acesso definidos.

Esses três temas são conceituais nos registros atuais. A documentação não afirma que tenham sido configurados nos laboratórios.

## Atividades práticas relacionadas

- [Salesforce CRM — LAB 001: Cadastro de clientes e oportunidades](../../projetos/mondocorp/README.md) registra o exercício informado com Account, Contact e Opportunity.
- [Contas e contatos — LAB 002: Organização dos relacionamentos comerciais](../../projetos/get-cloudy/README.md) registra o exercício informado com uma conta e um contato.

Os relatórios indicam quais informações foram fornecidas e identificam os procedimentos reconstruídos didaticamente; não existe um registro integral dos cliques.

## Conhecimentos adquiridos

O modelo dos objetos ajuda a reconhecer que empresa, pessoa e negócio potencial são entidades diferentes e que relacionamentos preservam contexto. A importância profissional está em manter informações coerentes para equipes, consultas e acompanhamento comercial.

## Resultados e limites

Este documento consolida conceitos; não é, por si só, evidência de configuração prática. Regras de validação, relatórios, automações e permissões específicas não foram documentados como configurados nos laboratórios.

## Dificuldades e soluções

Não foram documentadas dificuldades ou soluções específicas para este guia.

## Aplicações profissionais

Esses conceitos podem orientar a administração de dados e decisões de modelagem. Flow, SOQL, análise de dados, Engenharia de Dados e integrações são possíveis caminhos de aplicação futura, que dependem de estudo, prática e requisitos reais; não são competências ou implementações declaradas como concluídas.

## Próximos passos

- Consultar o [módulo Salesforce CRM](../../trailhead/salesforce-crm/README.md) e as unidades de [Contas e contatos](../../trailhead/contas-e-contatos/README.md).
- Praticar configurações somente em ambiente autorizado e com dados fictícios.
- Registrar resultados verificáveis sem confundir estudo conceitual com execução.

## Segurança e supervisão humana

Dados de clientes exigem cuidado, qualidade e controle de acesso. Use dados fictícios em estudos; confirme ambiente e permissões antes de alterações; revise impactos com supervisão humana. Não publique dados reais, credenciais, tokens ou IDs internos.
