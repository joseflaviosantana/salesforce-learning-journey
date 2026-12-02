# Salesforce CRM — LAB 001: Cadastro de clientes e oportunidades

## Apresentação

Este laboratório introdutório usa dados fictícios da Mondocorp para estudar como uma empresa, uma pessoa de contato e uma oportunidade comercial podem ser representadas no Salesforce. O exercício foi informado como realizado; a sequência exata de interações na interface não foi registrada.

## Objetivos de aprendizagem

- Diferenciar os objetos padrão Account, Contact e Opportunity.
- Entender o contexto que cada registro fornece a uma atividade comercial.
- Relacionar registros sem confundir uma oportunidade potencial com uma venda concluída.

## Tecnologias utilizadas

- Salesforce Playground, identificado como ambiente de treinamento do exercício; o nome e a edição da organização não foram documentados.
- Trailhead, como plataforma de aprendizagem. A conclusão do módulo Salesforce CRM está registrada separadamente em [seu relatório](../../trailhead/salesforce-crm/README.md).

## Fundamentação teórica

- **Account (Conta):** representa uma empresa ou organização.
- **Contact (Contato):** representa uma pessoa relacionada a uma conta.
- **Opportunity (Oportunidade):** representa um negócio potencial acompanhado no processo comercial.

No modelo padrão, a conta dá contexto aos contatos e às oportunidades. A etapa `Value Proposition` descreve a fase registrada da oportunidade; não comprova fechamento ou receita. Consulte também [Fundamentos de CRM](../../docs/fundamentos-crm/README.md).

## Atividades práticas e dados registrados

Foi informado o uso dos três objetos padrão com os seguintes dados fictícios:

| Registro | Campos e valores informados |
|---|---|
| **Account** | Name: `Mondocorp`; Industry: `Energy`; Employees: `10000` |
| **Contact** | Name: `Shawn Corbin` |
| **Opportunity** | Name: `Replacement gas generator`; Type: `New Customer`; Stage: `Value Proposition`; Close Date: `26/11/2026` |

O contato foi tratado no exercício como relacionado à Mondocorp. Não há registro de que Shawn tenha sido associado diretamente à oportunidade por um papel *Opportunity Contact Role*; essa ligação não é afirmada.

## Procedimentos

Os dados e objetos utilizados foram informados pelo autor. A lista a seguir é uma **reconstrução didática**, não um histórico exato de cliques:

1. Registrar a conta Mondocorp com setor Energy e 10000 funcionários.
2. Registrar Shawn Corbin como contato da conta.
3. Registrar a oportunidade Replacement gas generator ligada à conta, com tipo New Customer, etapa Value Proposition e data de fechamento 26/11/2026.
4. Conferir o papel de cada objeto e a coerência das relações entre registros.

## Conhecimentos adquiridos

O exercício ajuda a perceber que a conta representa a organização, o contato representa uma pessoa e a oportunidade acompanha uma possibilidade comercial. A separação facilita a leitura do contexto e evita interpretar uma etapa de vendas como resultado financeiro.

## Resultados verificados e marcos registrados

- Os nomes, campos e valores acima foram informados como utilizados no exercício.
- A data é o valor do campo Close Date, não uma confirmação de que o negócio foi fechado nessa data.
- Nenhum valor monetário, venda concluída ou pontuação do laboratório foi informado.
- Captura de tela, URL de validação e sequência exata de cliques: **não documentadas**.

## Dificuldades e soluções

Não foram documentadas dificuldades nem soluções específicas para este laboratório.

## Aplicações profissionais

Esse modelo pode apoiar a organização de dados de clientes e o acompanhamento do processo comercial. Na administração Salesforce, a qualidade dos campos e relações precisa ser definida conforme os requisitos da organização. Flow, SOQL, Engenharia de Dados e integrações podem ser explorados futuramente para automatizar ou analisar esses dados; não foram implementados neste exercício.

## Próximos passos

- Relacionar o exercício ao conteúdo do [módulo Salesforce CRM](../../trailhead/salesforce-crm/README.md).
- Continuar estudando relacionamentos, relatórios e qualidade de dados em um ambiente de treinamento.

## Metodologia de aprendizagem

O registro parte dos conceitos dos objetos, identifica os campos informados no exercício e explica as relações em linguagem própria. A sequência operacional é marcada como reconstrução didática; resultados e limites de evidência são registrados separadamente para não confundir explicação com histórico comprovado.

## Segurança e supervisão humana

Os dados são fictícios. Antes de salvar registros em um ambiente de treinamento, revise objeto, campos e relações. Não use dados reais de clientes, credenciais, tokens ou IDs internos de organização. Nenhuma alteração em produção foi documentada.
