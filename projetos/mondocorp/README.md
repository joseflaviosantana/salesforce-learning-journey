# Laboratório Mondocorp

**Status:** exercício realizado; pontuação do laboratório não documentada.

Este relatório organiza didaticamente os dados fictícios informados para o exercício. A sequência abaixo explica um modelo possível de execução, não um histórico exato de cliques: esse histórico não foi integralmente registrado.

## Objetivos de aprendizagem

- Reconhecer Account, Contact e Opportunity como objetos padrão com finalidades diferentes.
- Relacionar a empresa e a pessoa de contato.
- Usar uma oportunidade para representar uma possibilidade de negócio sem confundi-la com uma venda concluída.

## Registros informados

| Tipo de registro | Valores usados no exercício |
|---|---|
| **Account** | Name: `Mondocorp`; Industry: `Energy`; Employees: `10000` |
| **Contact** | Name: `Shawn Corbin` |
| **Opportunity** | Name: `Replacement gas generator`; Type: `New Customer`; Stage: `Value Proposition`; Close Date: `26/11/2026` |

Não foi informado valor monetário. A data de fechamento é a data usada no campo do exercício; não comprova que o negócio foi fechado nessa data.

## Como interpretar a relação entre os registros

- **Mondocorp (Account):** representa a organização e fornece contexto para a atividade comercial.
- **Shawn Corbin (Contact):** representa a pessoa associada à conta.
- **Replacement gas generator (Opportunity):** representa uma possibilidade comercial acompanhada na etapa `Value Proposition`.

No modelo padrão, a oportunidade está relacionada a uma conta; o contato está relacionado à conta. Não há evidência registrada de que Shawn tenha sido adicionado diretamente à oportunidade por um papel de contato da oportunidade (*Opportunity Contact Role*), portanto essa associação não é afirmada aqui.

## Procedimento didático reconstruído

1. Criar uma conta com os dados informados.
2. Criar o contato e associá-lo à conta Mondocorp.
3. Criar a oportunidade, associá-la à conta e registrar o tipo, a etapa e a data de fechamento informados.
4. Conferir se os registros representam, respectivamente, uma organização, uma pessoa e uma possibilidade de negócio.

Os passos explicam a relação entre os dados, mas não garantem que cada interação de interface tenha ocorrido exatamente nessa ordem.

## O que o exercício ajuda a aprender

A separação dos objetos evita usar um registro de empresa como se fosse uma pessoa ou tratar uma oportunidade aberta como receita realizada. Em contextos comerciais, essas relações podem apoiar consultas e acompanhamento do processo; nenhuma configuração de relatório ou resultado comercial foi informada como parte deste laboratório.

## Evidências e limites

- A execução e os valores acima foram informados pelo autor.
- Captura de tela, URL de conclusão, pontuação e registro integral dos cliques: **não documentados**.
- Os nomes e valores são dados fictícios do exercício.

## Próximos passos

- Relacionar o exercício aos conceitos do [módulo Salesforce CRM](../../trailhead/salesforce-crm/README.md).
- Revisar a explicação de objetos e qualidade de dados em [Fundamentos de CRM](../../docs/fundamentos-crm/README.md).
