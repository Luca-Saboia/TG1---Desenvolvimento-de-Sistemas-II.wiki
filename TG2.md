Welcome to the TG2---Desenvolvimento-de-Sistemas-II wiki!

Alunos

Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

# 1. Introdução
## O sistema GDE foi projetado com base em diagramas de casos de uso para atender a três perfis distintos de interação:

**Administrador: Gestão total e análise de dados.**

**Operador de Estoque: Execução de rotinas operacionais (entradas/saídas).**

**Sistema de Vendas (Ator Externo): Integração para baixas automáticas.**

# 2. Modelo de Domínio
## Abaixo estão as entidades core identificadas no ecossistema do GDE:

** Entidade: Produto**
**Responsável por manter o catálogo de itens.**

**Atributos: idProduto, nome, descricao, preco, quantidadeEstoque, categoria.**

** Entidade: Movimentação de Estoque**
**Registra o fluxo de entrada e saída, mantendo a integridade do inventário.**

**Atributos: idMovimentacao, tipoMovimentacao, quantidade, data, produto.**

** Entidade: Usuário**
**Define as permissões de acesso.**

**Atributos: idUsuario, nome, login, senha, tipoUsuario (Admin ou Operador).**

** Entidade: Relatório de Estoque**
**Consolida dados para apoio à decisão.**

**Atributos: idRelatorio, dataGeracao, listaProdutos, quantidadeTotalProdutos.**

# 3. Padrões de Construção
## **Estratégia de Identificação**
## **As entidades foram extraídas diretamente dos Casos de Uso:**

**Cadastrar produto ➡️ Produto**

**Registrar entrada/saída ➡️ Movimentação**

**Gerar relatório ➡️ Relatório**

**Arquitetura de Análise**
**Foi aplicado o padrão Entidade-Controlador:**

**Entidades: Objetos de dados (ex: Produto).**

**Controladores: Lógica de negócio (ex: registrarSaida(), validarEstoque()).**

**Generalização: Aplicação de herança onde Administrador e Operador herdam de Usuário.**

# 4. Prototipação
## **A interface foi pensada para ser intuitiva, utilizando wireframes de baixa fidelidade.**

### **Fluxo de Telas**
**Tela de Login: Acesso restrito com validação de perfil.**

**Dashboard (Principal): Menu lateral dinâmico baseado no tipo de usuário.**

**Gestão de Produtos: Formulários CRUD (Criação, Leitura, Atualização e Exclusão).**

**Operacional: Telas específicas para registro de entradas e saídas rápidas.**

**Consulta & Relatórios: Tabelas com filtros avançados e exportação para PDF.**

# # Prototipação

<img width="786" height="723" alt="image" src="https://github.com/user-attachments/assets/d56ab857-9121-40e5-8f27-75be52943e1c" />

Link do figma: https://www.figma.com/design/vKCUjeIFsGNR9texY1LZi9/Prot%C3%B3tipo---Sistema-GDE?node-id=3-55&t=050Hta9GfrOQJoZg-1

# # Modelo de domínio

<img width="633" height="561" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/bbb2261d-a165-44ad-abe0-0074908f5764" />



