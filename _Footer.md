# Modelo de Domínio

Modelagem de Negócio e Prototipação
1. Modelo de Domínio

A modelagem de domínio foi realizada a partir da análise do diagrama de casos de uso do sistema GDE (Gerenciamento de Estoque). Foram identificadas as principais entidades envolvidas no sistema e seus relacionamentos, considerando as interações entre os atores Administrador, Operador de Estoque e Sistema de Vendas.

1.1 Identificação das Entidades do Domínio

A partir dos casos de uso, foram identificadas as seguintes entidades principais:

Produto

Representa os itens armazenados no estoque.

Atributos

idProduto

nome

descrição

preço

quantidadeEstoque

categoria

Movimentação de Estoque

Representa qualquer alteração na quantidade de um produto.

Atributos

idMovimentacao

tipoMovimentacao (entrada ou saída)

quantidade

data

produto

Usuário

Representa os usuários que acessam o sistema.

Atributos

idUsuario

nome

login

senha

tipoUsuario

O tipo de usuário pode ser:

Administrador

Operador de estoque

Relatório de Estoque

Representa os relatórios gerados pelo sistema para análise do estoque.

Atributos

idRelatorio

dataGeracao

listaProdutos

quantidadeTotalProdutos

Integração com Sistema de Vendas

Representa a comunicação entre o sistema de vendas e o sistema de estoque.

Atributos

idVenda

produto

quantidadeVendida

dataVenda

1.2 Relacionamentos do Modelo de Domínio

Os principais relacionamentos identificados foram:

Um Produto pode possuir várias Movimentações de Estoque.

Uma Movimentação de Estoque está associada a apenas um Produto.

Um Usuário pode registrar várias movimentações.

O Sistema de Vendas pode gerar automaticamente uma saída de produto no estoque.

O Administrador pode gerar Relatórios de Estoque.

1.3 Forma utilizada para realizar a modelagem

A modelagem de domínio foi construída utilizando duas abordagens principais:

1. Baseada nos Casos de Uso

Os casos de uso serviram como base para identificar as entidades e suas responsabilidades.

Exemplos:

Cadastrar produto / Editar produto / Excluir produto
→ originaram a entidade Produto

Registrar entrada de produto
→ originou a entidade Movimentação de Estoque (Entrada)

Registrar saída de produto
→ originou a entidade Movimentação de Estoque (Saída)

Gerar relatório de estoque
→ originou a entidade Relatório de Estoque

Registrar saída automática de produto
→ originou a entidade Integração com Sistema de Vendas

2. Uso de Padrões de Análise

Foi aplicado o padrão de análise Entidade-Controlador.

Entidades: Produto, Movimentação, Usuário, Relatório

Controladores: responsáveis por executar regras de negócio como registrar entrada, registrar saída e gerar relatórios.

Também foi aplicado o conceito de generalização de usuários, onde:

Administrador

Operador de Estoque

são especializações da entidade Usuário.

2. Prototipação

A prototipação foi realizada utilizando wireframes de baixa fidelidade, com o objetivo de representar as telas principais do sistema e a navegação entre elas.

As telas foram projetadas considerando as ações realizadas pelos diferentes tipos de usuários do sistema.

2.1 Tela de Login

Objetivo: permitir que o usuário acesse o sistema.

Elementos principais:

Campo de usuário

Campo de senha

Botão Entrar

Mensagem de erro em caso de login inválido

Fluxo:

Usuário → Login → Sistema identifica se é administrador ou operador.

2.2 Tela Principal (Dashboard)

Após o login o usuário é direcionado para o painel principal.

Elementos:

Menu lateral contendo:

Cadastrar produto

Editar produto

Excluir produto

Registrar entrada

Registrar saída

Consultar estoque

Gerar relatório

O conteúdo exibido depende do tipo de usuário.

2.3 Tela de Cadastro de Produto

Utilizada pelo Administrador.

Elementos:

Campo nome do produto

Campo descrição

Campo categoria

Campo preço

Botão Salvar

Botão Cancelar

Objetivo: cadastrar novos produtos no sistema.

2.4 Tela de Registro de Entrada de Produto

Utilizada pelo Operador de Estoque.

Elementos:

Seleção de produto

Campo quantidade

Campo data

Botão Registrar Entrada

Objetivo: registrar a chegada de novos produtos ao estoque.

2.5 Tela de Registro de Saída de Produto

Elementos:

Seleção de produto

Campo quantidade

Campo motivo da saída

Botão Registrar Saída

Objetivo: registrar retirada de produtos do estoque.

2.6 Tela de Consulta de Estoque

Elementos:

Lista de produtos

Quantidade disponível

Campo de busca

Filtros por categoria

Objetivo: permitir que o operador visualize o estoque atual.

2.7 Tela de Relatório de Estoque

Utilizada pelo Administrador.

Elementos:

Filtro por data

Lista de produtos

Quantidade disponível

Botão Gerar relatório

Botão Exportar PDF

Objetivo: gerar relatórios para análise do estoque.

