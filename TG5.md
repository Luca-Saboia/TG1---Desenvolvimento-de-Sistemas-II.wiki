Welcome to the TG5---Desenvolvimento-de-Sistemas-II wiki!

Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

# Diagrama de Componentes

## Objetivo

O diagrama de componentes apresenta uma visão de alto nível da arquitetura do sistema GDE (Gerenciamento de Estoque), representando os principais módulos responsáveis pela interface com o usuário, gerenciamento de estoque, autenticação, integração com vendas e geração de relatórios. Os componentes foram organizados de forma modular, visando baixo acoplamento e melhor separação de responsabilidades (baseado nos padrões GRASP). A modelagem segue os princípios de modularização da UML, evitando detalhamento excessivo e focando na comunicação entre os módulos através de interfaces providas e requeridas.

## Diagrama
![DiagramaComponentes.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaComponentes.drawio.svg)

### Explicação dos Componentes

InterfaceSistema: Representa as telas, o dashboard e a camada visual com a qual os atores (Administrador e Operador de Estoque) interagem. Ela atua centralizando as ações do usuário e direcionando-as para os componentes de controle adequados.

Autenticador: Responsável pela validação de usuários, login e controle de permissões de acesso ao sistema.

GerenciadorProdutos: Realiza as regras de negócio e o gerenciamento (cadastro, edição, exclusão) dos produtos no sistema.

GerenciadorEstoque: Controla a lógica de negócio principal, como o registro de entradas, saídas manuais, saídas automáticas e consultas de níveis de estoque.

GeradorRelatorios: Componente dedicado exclusivamente ao processamento e geração de relatórios gerenciais sobre a situação do estoque.

IntegracaoVendas: Atua como um módulo de fronteira, recebendo informações do sistema de vendas (ator externo) para permitir a baixa automática no estoque.

SGBD: Sistema de Gerenciamento de Banco de Dados. É a camada de persistência, responsável pelo armazenamento seguro e definitivo das informações do sistema.

### Explicação das Conexões

InterfaceSistema → Autenticador: A interface solicita a validação das credenciais fornecidas pelo usuário ao tentar acessar o GDE.

InterfaceSistema → GerenciadorProdutos: A interface consome os serviços de produto para permitir que o usuário cadastre, edite ou exclua itens.

InterfaceSistema → GerenciadorEstoque: A interface repassa as ações do usuário relacionadas à movimentação (registrar entrada/saída) e consulta de estoque.

InterfaceSistema → GeradorRelatorios: A interface aciona este componente quando o administrador solicita a visualização ou exportação de um relatório.

IntegracaoVendas → GerenciadorEstoque: A integração envia os dados das vendas realizadas externamente para que o gerenciador de estoque atualize (dê baixa) automaticamente nas quantidades.

GerenciadorEstoque → GerenciadorProdutos: O controle de estoque consulta o gerenciador de produtos para garantir que um produto existe antes de registrar uma movimentação.

GerenciadorEstoque → SGBD: Responsável por gravar, atualizar e ler os registros de movimentação e saldo diretamente no banco de dados.

GerenciadorProdutos → SGBD: Envia e recupera os dados persistentes sobre os produtos (nome, descrição, categoria, etc.).

GeradorRelatorios → SGBD: Consulta os dados históricos e armazenados de forma direta para compilar e formatar as informações dos relatórios gerenciais.

Autenticador → SGBD: Consulta os registros de usuários salvos no banco para validar se o login e a senha estão corretos.