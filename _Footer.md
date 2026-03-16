# # Modelagem de Negócio e Prototipação
## # Introdução

## # Este documento apresenta a modelagem de domínio e a prototipação das telas do sistema GDE (Gerenciamento de Estoque), desenvolvido com base no diagrama de casos de uso fornecido no projeto.

## # O sistema possui três atores principais:

## # Administrador

## # Operador de Estoque

## # Sistema de Vendas

## # Cada ator possui diferentes responsabilidades dentro do sistema, relacionadas à gestão de produtos, movimentação de estoque e geração de relatórios.

## # Modelo de Domínio
## # Identificação das Entidades

## # A modelagem de domínio foi realizada a partir da análise dos casos de uso, identificando as principais entidades e seus relacionamentos dentro do sistema.

## # As principais entidades do domínio são:

## # Produto

## # Movimentação de Estoque

## # Usuário

## # Relatório de Estoque

## # Integração com Sistema de Vendas

## # Entidade Produto

## # A entidade Produto representa os itens armazenados no estoque do sistema.

## # Atributos principais:

## # idProduto

## # nome

## # descricao

## # preco

## # quantidadeEstoque

## # categoria

## # Responsabilidades:

## # armazenar informações sobre os produtos

## # permitir cadastro, edição e exclusão

## # controlar a quantidade disponível no estoque

## # Entidade Movimentação de Estoque

## # Representa qualquer alteração realizada na quantidade de um produto.

## # Essa movimentação pode ser:

## # Entrada de produto

## # Saída de produto

## # Atributos principais:

## # idMovimentacao

## # tipoMovimentacao

## # quantidade

## # data

## # produto

## # Responsabilidades:

## # registrar alterações no estoque

## # manter histórico de movimentações

## # atualizar a quantidade disponível de produtos

## # Entidade Usuário

## # Representa os usuários que possuem acesso ao sistema.

## # Atributos principais:

## # idUsuario

## # nome

## # login

## # senha

## # tipoUsuario

## # Os usuários podem ser classificados em dois tipos:

## # Administrador

## # Operador de Estoque

## # Entidade Relatório de Estoque

## # A entidade Relatório de Estoque representa os relatórios gerados para análise e controle dos produtos armazenados.

## # Atributos principais:

## # idRelatorio

## # dataGeracao

## # listaProdutos

## # quantidadeTotalProdutos

## # Responsabilidades:

## # consolidar dados do estoque

## # gerar relatórios gerenciais

## # auxiliar na tomada de decisão

## # Integração com Sistema de Vendas

## # O sistema de estoque possui integração com o Sistema de Vendas, permitindo que vendas realizadas gerem automaticamente uma saída de produto no estoque.

## # Atributos principais:

## # idVenda

## # produto

## # quantidadeVendida

## # dataVenda

## # Responsabilidades:

## # comunicar vendas ao sistema de estoque

## # atualizar automaticamente a quantidade de produtos disponíveis

## # Relacionamentos do Modelo de Domínio

## # Os principais relacionamentos identificados no sistema são:

## # Um Produto pode possuir várias Movimentações de Estoque

## # Cada Movimentação de Estoque está associada a um Produto

## # Um Usuário pode registrar diversas movimentações

## # O Sistema de Vendas pode gerar automaticamente saídas de produtos

## # O Administrador pode gerar Relatórios de Estoque

## # Forma de Construção da Modelagem

## # A modelagem foi construída utilizando duas abordagens principais.

## # Modelagem baseada nos Casos de Uso

## # Os casos de uso do diagrama foram utilizados para identificar as entidades do sistema.

## # Exemplos:

## # Cadastrar produto / Editar produto / Excluir produto

## # → originaram a entidade Produto

## # Registrar entrada de produto

## # → originou a entidade Movimentação de Estoque (Entrada)

## # Registrar saída de produto

## # → originou a entidade Movimentação de Estoque (Saída)

## # Gerar relatório de estoque

## # → originou a entidade Relatório de Estoque

## # Registrar saída automática de produto

## # → originou a integração com o Sistema de Vendas

## # Uso de Padrões de Análise

## # Foi aplicado o padrão de análise Entidade–Controlador.

## # As Entidades representam os dados do sistema:

## # Produto

## # Movimentação

## # Usuário

## # Relatório

## # Os Controladores são responsáveis por executar as regras de negócio:

## # registrar entrada de produto

## # registrar saída de produto

## # gerar relatórios

## # atualizar estoque

## # Também foi aplicado o conceito de generalização de usuários, onde:

## # Administrador

## # Operador de Estoque

## # são especializações da entidade Usuário.

## # Prototipação
## # Objetivo da Prototipação

## # A prototipação foi realizada utilizando wireframes de baixa fidelidade, com o objetivo de representar:

## # as principais telas do sistema

## # a navegação entre elas

## # as interações dos usuários

## # As telas foram criadas considerando as ações realizadas pelos diferentes tipos de usuários.

## # Telas do Sistema
## # Tela de Login

## # A tela de login permite que o usuário acesse o sistema.

## # Principais elementos:

## # campo Usuário

## # campo Senha

## # botão Entrar

## # mensagem de erro em caso de login inválido

## # Objetivo:

## # controlar o acesso ao sistema e identificar o tipo de usuário.

## # Tela Principal (Dashboard)

## # Após realizar login, o usuário é direcionado ao painel principal do sistema.

## # A tela contém um menu lateral com as principais funcionalidades.

## # Opções disponíveis:

## # Cadastrar produto

## # Editar produto

## # Excluir produto

## # Registrar entrada de produto

## # Registrar saída de produto

## # Consultar estoque

## # Gerar relatório de estoque

## # O conteúdo exibido depende do tipo de usuário logado.

## # Tela de Cadastro de Produto

## # Esta tela é utilizada pelo Administrador para cadastrar novos produtos.

## # Elementos principais:

## # campo Nome do produto

## # campo Descrição

## # campo Categoria

## # campo Preço

## # botão Salvar

## # botão Cancelar

## # Objetivo:

## # permitir o cadastro de novos produtos no sistema.

## # Tela de Registro de Entrada de Produto

## # Tela utilizada pelo Operador de Estoque.

## # Elementos principais:

## # seleção de Produto

## # campo Quantidade

## # campo Data

## # botão Registrar Entrada

## # Objetivo:

## # registrar a chegada de novos produtos ao estoque.

## # Tela de Registro de Saída de Produto

## # Tela responsável por registrar a retirada de produtos do estoque.

## # Elementos principais:

## # seleção de Produto

## # campo Quantidade

## # campo Motivo

## # botão Registrar Saída

## # Objetivo:
## # # 
## # controlar as saídas de produtos do estoque.

## # Tela de Consulta de Estoque

## # Permite visualizar todos os produtos disponíveis no estoque.

## # Elementos principais:

## # campo de Pesquisa

## # tabela com produtos

## # quantidade disponível

## # filtros por categoria

## # Objetivo:

## # facilitar a visualização e consulta do estoque atual.

## # Tela de Relatório de Estoque

## # Tela utilizada pelo Administrador para geração de relatórios.

## # Elementos principais:

## # filtro por data

## # lista de produtos

## # quantidade disponível

## # botão Gerar Relatório

## # botão Exportar PDF

## # Objetivo:

## # gerar relatórios para análise e controle do estoque.