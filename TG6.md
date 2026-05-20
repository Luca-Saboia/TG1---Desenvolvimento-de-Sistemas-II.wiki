Welcome to the TG6---Desenvolvimento-de-Sistemas-II wiki!

Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

# Arquitetura do Sistema
## Modelo Arquitetural
![DiagramaDePacotes.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaDePacotes.drawio.svg)


O sistema GDE foi estruturado utilizando uma arquitetura em camadas (Layered Architecture), com o objetivo de organizar os componentes do sistema de forma modular, separando responsabilidades entre interface, controle, regras de negócio e persistência de dados.

### A arquitetura foi dividida em quatro camadas principais:

- Apresentação
- Aplicação
- Negócio
- Persistência

Cada camada possui responsabilidades específicas e se comunica com as demais através de dependências controladas, reduzindo o acoplamento e facilitando a manutenção do sistema.

## Camadas da Arquitetura
### Apresentação

A camada de apresentação é responsável pela interação entre o usuário e o sistema. Nela estão localizadas as interfaces gráficas utilizadas para acesso às funcionalidades do sistema.

#### Subcamadas
- UILogin

Responsável pela tela de autenticação dos usuários, permitindo o acesso ao sistema através de login e senha.

- UIGerenciamento

Responsável pelas telas operacionais do sistema, incluindo gerenciamento de produtos, entradas, saídas e consultas de estoque.

- UIRelatorios

Responsável pela interface de geração e visualização de relatórios do sistema.

### Relação da camada Apresentação com Aplicação

As interfaces da camada de apresentação enviam as ações realizadas pelos usuários para os controladores da camada de aplicação.

#### Relações
- UILogin → controladorAcesso

- UIGerenciamento → controladorEstoque

- UIRelatorios → controladorEstoque

O componente controladorEstoque é compartilhado entre diferentes interfaces, centralizando o fluxo das operações do sistema.

### Aplicação

A camada de aplicação é responsável por coordenar o fluxo operacional do sistema. Os controladores recebem as ações da interface e executam as operações necessárias utilizando as regras de negócio.

#### Subcamadas
- controladorAcesso

Responsável pelo gerenciamento de autenticação e validação de permissões dos usuários.

- controladorEstoque

Responsável pelo gerenciamento das operações relacionadas ao estoque, produtos, movimentações e geração de relatórios.

Relação da camada Aplicação com Negócio

Os controladores acessam as entidades da camada de negócio para executar regras operacionais do sistema.

#### Relações
- controladorAcesso → Usuario

- controladorEstoque → Produto

- controladorEstoque → MovimentacaoEstoque

Além disso, existe comunicação entre os próprios controladores:

- controladorEstoque → controladorAcesso

Essa relação ocorre para validação de permissões durante operações do estoque.

### Negócio

A camada de negócio contém as entidades centrais do sistema e suas respectivas regras de funcionamento.

#### Subcamadas
- Usuario

Representa os usuários do sistema e suas permissões de acesso.

- Produto

Responsável pelas informações dos produtos armazenados no estoque.

- MovimentacaoEstoque

Responsável pelo controle das movimentações de entrada e saída de produtos.

Relação da camada Negócio com Persistência

As entidades da camada de negócio utilizam os componentes da camada de persistência para armazenar e recuperar dados do sistema.

#### Relações
- Usuario → DAOUsuario

- Produto → DAOEstoque

- MovimentacaoEstoque → DAOEstoque

O componente DAOEstoque centraliza as operações de persistência relacionadas ao estoque e produtos.

### Persistência

A camada de persistência é responsável pelo armazenamento e recuperação dos dados do sistema.

#### Subcamadas
- DAOUsuario

Responsável pelas operações de persistência relacionadas aos usuários.

- DAOEstoque

Responsável pelas operações de persistência relacionadas aos produtos e movimentações de estoque.

## Racional da Arquitetura

A arquitetura em camadas foi escolhida por permitir uma melhor organização estrutural do sistema, separando responsabilidades entre interface, controle, regras de negócio e persistência.

A camada de apresentação concentra as interações com os usuários, enquanto a camada de aplicação centraliza o fluxo operacional através dos controladores. A camada de negócio encapsula as entidades e regras principais do domínio do sistema de estoque. Já a camada de persistência realiza o gerenciamento e armazenamento das informações no banco de dados.

Além disso, a arquitetura proposta favorece princípios de:

- baixo acoplamento
- alta coesão
- modularização
- reutilização de componentes
- facilidade de manutenção

A utilização de controladores compartilhados e componentes reutilizáveis torna a estrutura mais próxima de uma arquitetura real de sistemas corporativos, mantendo a organização e clareza esperadas em uma arquitetura em camadas.