# Contas e contatos — LAB 002: Organização dos relacionamentos comerciais

## Apresentação

Este laboratório de treinamento usa a conta fictícia Get Cloudy e o contato Maria Clifton para estudar como informações de uma organização e de uma pessoa podem ser relacionadas no Salesforce. O exercício foi informado como realizado; a associação entre conta e contato foi observada.

## Objetivos de aprendizagem

- Registrar informações básicas de uma conta.
- Cadastrar um contato e associá-lo à conta correspondente.
- Entender por que a relação entre empresa e pessoa dá contexto aos dados comerciais.
- Separar a execução do exercício da validação de pontos no Trailhead.

## Tecnologias utilizadas

- Salesforce Playground, ambiente de treinamento referido para o exercício; nome e edição da organização não documentados.
- Trailhead, plataforma do desafio e das unidades estudadas.

## Fundamentação teórica

Uma **Account (Conta)** representa a organização; um **Contact (Contato)** representa uma pessoa relacionada a ela. No exercício documentado, a relação observada é a associação direta do contato à conta. A conta também possui campos de tipo e localização, que podem ser úteis para descrever ou segmentar organizações.

Contatos associados a contas adicionais, hierarquias com **Conta pai** e equipes de conta são conceitos estudados, mas não foram configurados neste laboratório. Mais detalhes estão em [Contas e contatos](../../trailhead/contas-e-contatos/README.md).

## Atividades práticas e dados informados

| Registro | Campo | Valor |
|---|---|---|
| **Account** | Name | `Get Cloudy` |
| **Account** | Type | `Customer - Direct` |
| **Account** | City | `Reno` |
| **Account** | State | `Nevada` |
| **Account** | Location | `Local único` |
| **Contact** | Name | `Maria Clifton` |
| **Contact** | Title | `Regional Sales Manager` |

O contato Maria Clifton foi associado à conta Get Cloudy. Não são registrados e-mail, telefone ou outros dados de contato.

## Procedimentos

A associação foi observada no laboratório. A sequência abaixo organiza didaticamente os passos conhecidos, mas não é um histórico exato de cliques:

1. Criar ou localizar a conta Get Cloudy.
2. Registrar o tipo, a cidade, o estado e a localização informados.
3. Cadastrar Maria Clifton como contato e preencher o cargo informado.
4. Associar o contato à conta Get Cloudy e conferir a relação.

## Conhecimentos adquiridos

A atividade ilustra como uma conta reúne informações da organização e como um contato representa uma pessoa ligada a ela. Uma associação correta preserva o contexto comercial e pode apoiar consultas e acompanhamento. Não foi documentada a configuração de relatórios ou regras de segmentação.

## Resultados verificados e marcos registrados

- A realização do exercício e a associação conta-contato foram informadas pelo autor.
- Os valores da tabela são dados fictícios do laboratório.
- A validação dos **500 pontos** do desafio permanece pendente.
- Data de conclusão, captura de tela e URL de validação: **não documentadas**.

## Dificuldades e soluções

Não foram documentadas dificuldades nem soluções específicas para este laboratório.

## Aplicações profissionais

A organização de contas e contatos pode apoiar CRM e administração de dados comerciais. Flow, SOQL, Engenharia de Dados e integrações podem vir a apoiar automação, consulta e análise, mas não foram utilizados nem implementados neste laboratório.

## Próximos passos

- Consultar o Trailhead para verificar se os 500 pontos foram atribuídos.
- Registrar a data e a evidência quando disponíveis.
- Se houver autorização, praticar relacionamentos indiretos, hierarquias e equipes com dados fictícios em um Playground; esses conceitos não são resultados deste laboratório.

## Metodologia de aprendizagem

O relatório relaciona os conceitos de conta e contato aos dados fictícios observados, separa a associação realizada dos relacionamentos estudados conceitualmente e deixa a validação de pontos como etapa posterior. O procedimento é uma reconstrução didática, não uma transcrição de cliques.

## Segurança e supervisão humana

Os dados são fictícios e limitados aos campos necessários para explicar o exercício. Revise as relações antes de salvar dados de treinamento e mantenha supervisão humana em qualquer alteração da organização. Não inclua dados reais de clientes, credenciais, tokens ou IDs internos.
