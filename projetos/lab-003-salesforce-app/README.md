# LAB 003 — Início rápido: Criar um aplicativo do Salesforce

## Apresentação

Este laboratório documenta a criação declarativa do aplicativo Lightning **Trailblazer** em um Trailhead Playground de treinamento. O projeto oficial do Trailhead orienta a criação de um objeto personalizado, a organização de sua experiência de navegação e a inclusão de uma ação para criar registros.

- **Projeto oficial:** [Quick Start: Build a Salesforce App — localizar no Trailhead](https://trailhead.salesforce.com/search/learning?keywords=Quick%20Start%3A%20Build%20a%20Salesforce%20App)
- **Data da prática:** 08/12/2026.
- **Ambiente:** Trailhead Playground de treinamento.
- **Situação informada:** projeto concluído, emblema conquistado e três desafios de 100 pontos cada.
- **Evidências:** a conclusão e os pontos são resultados informados pelo autor; capturas de tela ou comprovantes não foram arquivados neste repositório.

## Objetivos de aprendizagem

- Criar um objeto personalizado e configurar recursos que o apoiam.
- Disponibilizar o objeto por meio de uma guia e de um aplicativo Lightning.
- Criar registros e reconhecer campos que descrevem sua autoria e manutenção.
- Configurar uma ação global para criar registros e personalizar sua disponibilidade no layout global.
- Distinguir a validação de cada desafio da conclusão geral do projeto.

## Tecnologias e ambiente

- Salesforce CRM e Salesforce Lightning Experience.
- Configuração declarativa no Salesforce, incluindo objeto, guia, aplicativo, ação global e layout global.
- Trailhead como plataforma de aprendizagem e Trailhead Playground como ambiente de treinamento.
- Markdown para este registro pedagógico.

## Conceitos estudados

Nos laboratórios anteriores, os objetos padrão Account, Contact e Opportunity foram usados para compreender tipos de informação, registros e relações no Salesforce. Neste projeto, esses conceitos foram ampliados com a configuração de um objeto próprio:

- **Objeto:** estrutura que agrupa registros de um mesmo tipo. `Waypoint` é o objeto personalizado criado neste exercício; `Waypoint__c` é seu nome de API.
- **Campo:** atributo definido no objeto. O campo de nome identifica cada registro, e campos de sistema apresentam informações de responsabilidade e histórico.
- **Registro:** ocorrência individual armazenada em um objeto. Cada ponto de referência criado é um registro de `Waypoint`.
- **Proprietário (Owner):** usuário responsável pelo registro. É diferente de quem o criou.
- **Criado por (Created By):** usuário associado à criação do registro.
- **Última modificação (Last Modified By):** usuário associado à alteração mais recente. Esses campos ajudam a interpretar a rastreabilidade do registro; não substituem regras de auditoria ou segurança.
- **Guia (Tab):** ponto de navegação para acessar registros de um objeto ou outra funcionalidade.
- **Aplicativo Lightning:** conjunto configurado de itens de navegação que oferece uma área de trabalho organizada para uma atividade.
- **Ação global:** comando disponibilizado globalmente na experiência do Salesforce. Neste projeto, a ação cria um registro de `Waypoint` sem depender da abertura prévia da guia do objeto.
- **Layout global (Global Layout):** configuração das ações exibidas na seção Salesforce Mobile e Lightning Experience. Não é o mesmo que o layout de campos da página do registro.
- **Relatórios e atividades:** recursos habilitados no objeto para permitir, respectivamente, seu uso em relatórios e o acompanhamento de atividades relacionadas, conforme a configuração da plataforma.

## Procedimentos realizados

### Etapa 1 — Criar o aplicativo Trailblazer

1. Criado o objeto personalizado **Waypoint**, com nome de API `Waypoint__c`.
2. Habilitados relatórios e atividades para o objeto.
3. Criada a guia **Waypoints**, usando um ícone de mapa.
4. Criado o aplicativo Lightning **Trailblazer**.
5. Configurada sua navegação com **Início**, **Chatter**, **Waypoints**, **Relatórios** e **Painéis**.
6. Aplicativo atribuído ao perfil **Administrador do sistema**.
7. A primeira validação do Trailhead foi aprovada e concedeu **100 pontos**, conforme informado.

### Etapa 2 — Experimentar o aplicativo

1. Aberto o aplicativo **Trailblazer** pelo Iniciador de aplicativos.
2. Criados três registros de `Waypoint`, com os nomes exatos **Half Dome**, **Glacier Point** e **El Capitan**.
3. Estudados os campos de nome, proprietário, autor da criação e última modificação.
4. Posteriormente, o Trailhead apresentou o projeto como concluído. Não foram informados outros campos preenchidos para esses registros.

### Etapa 3 — Adicionar uma ação rápida

1. Criada a ação global **Waypoint**, do tipo **Criar um registro**, direcionada ao objeto `Waypoint`.
2. Configurado o layout da ação com o campo obrigatório **Nome de Waypoint**.
3. Editado o **Global Layout** e personalizada a seção **Salesforce Mobile e Lightning Experience**.
4. Removidos dessa seção os atalhos **Arquivo**, **Novo caso** e **Novo lead**.
5. Adicionada a ação **Waypoint** na primeira posição e salvo o layout.
6. Após a conclusão, conquistado o emblema final do projeto, conforme informado.

## Resultados e validações

Os resultados abaixo reproduzem o que foi informado sobre a execução; não representam uma verificação independente da organização Salesforce:

| Marco | Resultado registrado |
|---|---|
| Etapa 1 | Aprovação individual de 100 pontos registrada em captura; a captura não foi arquivada neste repositório. |
| Etapas 2 e 3 | Concluídas como parte do projeto; não são apresentados registros individuais de aprovação. |
| Projeto | Concluído em 08/12/2026; emblema **Início rápido: Criar um aplicativo do Salesforce** conquistado, conforme confirmado pelo Trailhead. |
| Pontuação total | Três desafios concluídos de 100 pontos cada, totalizando 300 pontos; o total do projeto não representa evidências individuais para as etapas 2 e 3. |

O total de pontos é a soma dos três desafios informados; não há comprovante ou captura anexada. O emblema e a conclusão geral são marcos distintos da validação individual descrita para a etapa 1.

## Conhecimentos adquiridos e aplicação prática

- A criação de um objeto personalizado permite representar um domínio que não corresponde diretamente aos objetos padrão disponíveis.
- Uma guia e um aplicativo organizam o acesso ao objeto; isso melhora a descoberta e o fluxo de trabalho sem alterar os dados do registro.
- Registros precisam de campos identificadores e podem expor informações de propriedade e histórico úteis para acompanhamento.
- Ação global e layout global controlam como uma operação de criação fica acessível em diferentes áreas da experiência Salesforce.
- Habilitar relatórios e atividades prepara o objeto para esses recursos, mas, por si só, não cria relatórios, automações nem processos de atividade.

Esses conceitos podem apoiar a modelagem e a organização de informações em outros contextos de CRM. Aplicá-los em uma organização real exigiria requisitos definidos, revisão de permissões e validação por responsáveis; essa aplicação não faz parte deste laboratório.

## Relação conceitual com o SAB

A relação com o SAB é exclusivamente conceitual: a experiência de modelar um objeto, organizar registros e oferecer um fluxo de criação pode servir como referência para comparar decisões de produto e organização de informação. Este relatório não descreve nem altera o SAB. Não foi implementada integração, compartilhamento de dados, código ou dependência técnica entre os projetos, e nenhuma característica interna do SAB é pressuposta.

## Limites do registro e segurança

- A prática ocorreu em um Playground de treinamento; nenhuma alteração em produção foi informada.
- Não foram registrados valores de campos além dos nomes dos três Waypoints, nem configurações adicionais.
- Não foram arquivadas capturas, URLs de validação, identificadores da organização ou comprovantes.
- Não incluir credenciais, dados reais de clientes ou identificadores internos da organização em documentação ou evidências.
