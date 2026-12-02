# Contas e contatos — unidades Trailhead

## Apresentação e situação

Este registro reúne o estudo de duas unidades sobre dados de clientes e relações entre contas e contatos.

- **Plataforma:** Trailhead.
- **Status:** conteúdo das duas unidades estudado; conclusão integral e pontuação final **pendentes de comprovação**.
- **Data de conclusão:** não documentada.

## Objetivos de aprendizagem

- Distinguir Account (organização) de Contact (pessoa).
- Entender relações diretas e indiretas entre contatos e contas.
- Conhecer hierarquias de contas e equipes de conta.
- Reconhecer dependências de configuração administrativa e acesso.

## Tecnologias utilizadas

- Trailhead para as unidades e o questionário estudado.
- Salesforce Playground para o laboratório Get Cloudy, conforme informado; nome e edição da organização não documentados.

## Fundamentação teórica

### Unidade 1 — Armazenar informações sobre seus clientes

A conta reúne informações de uma organização e o contato representa uma pessoa relacionada a ela. A associação correta mantém contexto ao registrar clientes. O exercício informado para esta unidade está no [LAB 002 Get Cloudy](../../projetos/get-cloudy/README.md).

### Unidade 2 — Entender os relacionamentos entre contas e contatos

- **Direto e indireto:** um contato possui uma conta direta principal. O recurso de contatos associados a várias contas pode registrar outras relações indiretas com contas adicionais sem substituir a conta direta.
- **Hierarquia:** o campo **Conta pai** pode representar relações entre uma organização global e contas de unidades locais. Este é um exemplo conceitual, não uma configuração realizada no laboratório.
- **Equipes de conta:** podem organizar colaboradores em torno de uma conta. Equipes padrão podem reutilizar uma composição; papéis descrevem funções e configurações de acesso controlam permissões. Habilitar e configurar recursos pode requerer ação administrativa.

Relacionamentos indiretos, hierarquias e equipes foram estudados conceitualmente, não configurados no Playground.

## Atividades e procedimentos

- Na Unidade 1, foi realizado o exercício Get Cloudy: conta fictícia, cadastro do contato e associação observada entre ambos.
- Na Unidade 2, o conteúdo foi estudado e o questionário respondido com orientação pedagógica. As questões e respostas não são reproduzidas.

O relatório Get Cloudy organiza os campos conhecidos. A sequência apresentada é uma reconstrução didática; o histórico exato de cliques não foi documentado.

## Conhecimentos adquiridos

O estudo ajuda a diferenciar a organização da pessoa, compreender a relação direta entre conta e contato e reconhecer outros modelos de relacionamento. A prática documentada limita-se à associação direta observada no Get Cloudy; as configurações avançadas continuam conceituais.

## Resultados

- Exercício Get Cloudy e associação conta-contato informados pelo autor.
- Conclusão integral do módulo, confirmação de conclusão da Unidade 2 e pontuação final: **pendentes de evidência do Trailhead**.
- Data, captura ou URL de conclusão: **não documentadas**.

## Dificuldades e soluções

Não foram documentadas dificuldades ou soluções específicas nas unidades.

## Aplicações profissionais

Esses conceitos podem apoiar modelagem de clientes, administração de acesso e organização de equipes comerciais. Flow, SOQL, Engenharia de Dados e integrações podem ser estudados futuramente para automatizar ou analisar essas relações; não foram usados no laboratório descrito.

## Próximos passos

- Confirmar no Trailhead a conclusão e a pontuação final das unidades.
- Se autorizado, praticar relacionamentos indiretos, hierarquias e equipes com dados fictícios.
- Registrar evidências no [PROGRESSO.md](../../PROGRESSO.md) somente quando disponíveis.

## Segurança e supervisão humana

Utilizar somente dados fictícios em ambiente de treinamento. Antes de alterar relações ou permissões, confirmar a organização e revisar o impacto com supervisão humana. Não incluir dados reais, credenciais, tokens ou IDs internos.
