Welcome to the TG1---Desenvolvimento-de-Sistemas-II wiki!

**Alunos**

Aluno: Luca Silva Saboia - RA: 10736834 
Aluno: Anthony Veloso - RA: 10737481 
Aluno: Matheus Mancini - RA: 10742794 
Aluno: Eduardo Olivato - RA: 10738072

# 1. Cenário de Negócio / Concepção

## Problema ou oportunidade percebida
Muitas pequenas empresas realizam o controle de estoque de forma manual ou utilizando planilhas simples. Isso pode gerar erros no controle de produtos, dificuldades para acompanhar quantidades disponíveis e problemas no momento de registrar entradas e saídas de mercadorias.

## Razão ou justificativa para esta demanda
A criação de um sistema de estoque permite melhorar a organização das informações, reduzir erros humanos e facilitar o controle de produtos armazenados. Além disso, o sistema permite acesso rápido às informações do estoque e geração de relatórios.

## Descrição sucinta do produto de software
O produto será um **Sistema de Controle de Estoque** que permitirá registrar produtos, controlar entradas e saídas de mercadorias e consultar a quantidade disponível no estoque. O sistema também possibilitará a geração de relatórios para auxiliar na gestão dos produtos.

## Clientes, usuários e demais envolvidos

| Tipo | Descrição |
|-----|-----|
| Cliente | Empresa que precisa controlar seu estoque |
| Usuário | Operador de Estoque |
| Usuário | Administrador do Sistema |
| Envolvido | Gerente responsável pelo controle de produtos |

## Principais critérios de qualidade

- Facilidade de uso (usabilidade)
- Confiabilidade no registro das informações
- Segurança no acesso ao sistema
- Rapidez na consulta de dados
- Organização das informações de estoque

# 2. Modelo de Caso de Uso

## 2.1 Casos de Uso por Ator

### Administrador
- Fazer login
- Cadastrar produto
- Editar produto
- Excluir produto
- Gerar relatório de estoque

### Operador de Estoque
- Fazer login
- Registrar entrada de produto
- Registrar saída de produto
- Consultar estoque

### Sistema de Vendas (Agente Sistêmico)
- Enviar venda para o estoque
- Registrar saída automática de produto

---

# 2.2 Descrição Resumida dos Casos de Uso

## Fazer Login (Administrador)
1. Usuário acessa a tela de login.
2. Insere usuário e senha.
3. Sistema valida as credenciais.
4. Sistema verifica permissões do usuário.
5. Sistema libera acesso ao sistema.

## Cadastrar Produto (Administrador)
1. Administrador acessa a área de cadastro.
2. Insere informações do produto.
3. Sistema valida os dados.
4. Sistema registra o produto no banco de dados.
5. Sistema confirma o cadastro.

## Editar Produto (Administrador)
1. Administrador acessa a lista de produtos.
2. Seleciona o produto que deseja editar.
3. Altera as informações necessárias.
4. Sistema valida os dados alterados.
5. Sistema salva as alterações.

## Excluir Produto (Administrador)
1. Administrador acessa a lista de produtos.
2. Seleciona o produto que deseja excluir.
3. Sistema solicita confirmação da exclusão.
4. Administrador confirma a operação.
5. Sistema remove o produto do cadastro.

## Gerar Relatório de Estoque (Administrador)
1. Administrador acessa a área de relatórios.
2. Seleciona o tipo de relatório de estoque.
3. Sistema coleta as informações do banco de dados.
4. Sistema gera o relatório.
5. Sistema apresenta o relatório ao usuário.

## Fazer Login (Usuario)
1. Usuário acessa a tela de login.
2. Insere usuário e senha.
3. Sistema valida as credenciais.
4. Sistema verifica permissões do usuário.
5. Sistema libera acesso ao sistema.

## Registrar Entrada de Produto (Usuario)
1. Operador acessa o sistema.
2. Seleciona registrar entrada de produto.
3. Informa o identificador do produto.
4. Informa a quantidade recebida.
5. Sistema atualiza a quantidade no estoque.

## Registrar Saída de Produto (Usuario)
1. Operador acessa o sistema.
2. Seleciona registrar saída de produto.
3. Informa o identificador do produto.
4. Informa a quantidade retirada.
5. Sistema atualiza a quantidade no estoque.

## Consultar Estoque (Usuario)
1. Operador acessa a área de consulta de estoque.
2. Sistema exibe a lista de produtos.
3. Operador pode pesquisar um produto específico.
4. Sistema apresenta quantidade disponível.
5. Operador visualiza as informações do produto.

## Enviar Venda para o Estoque (Sistema de Vendas)
1. Sistema de vendas registra uma venda.
2. Sistema envia os dados da venda para o sistema de estoque.
3. Sistema de estoque recebe as informações.
4. Sistema identifica os produtos vendidos.
5. Sistema prepara a atualização do estoque.

## Registrar Saída Automática de Produto (Sistema de Vendas)
1. Sistema recebe os dados da venda.
2. Sistema identifica o produto vendido.
3. Sistema calcula a quantidade a ser removida.
4. Sistema atualiza automaticamente o estoque.
5. Sistema registra a operação no histórico.


# 2.3 Especificação de Caso de Uso

| Campo | Descrição |
|---|---|
| Identificador | UC01 |
| Nome | Processar Venda |
| Atores | Principal: Operador de Estoque; Outros: Administrador |
| Sumário | Quando novos produtos chegam ao estoque, o operador registra a entrada no sistema para atualizar a quantidade disponível. |
| Pré-condição | Operador está identificado e autenticado no sistema. |
| Pós-condição | Produto foi registrado no estoque e a quantidade disponível foi atualizada. |
| Pontos de Inclusão | Consultar Produto |
| Pontos de Extensão | Atualizar Produto |

---

# Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
|1. Operador acessa o sistema de estoque.| |
|2. Operador seleciona a opção registrar entrada de produto.| |
|3. Operador insere o identificador do produto.| |
| |4. Sistema busca o produto no banco de dados e apresenta suas informações.|
| |Caixa repete os passos 3 e 4 até que indique ter terminado.|
|5. Operador informa a quantidade recebida.| |
| |6. Sistema atualiza a quantidade do produto no estoque.|
| |7. Sistema confirma o registro da entrada do produto. Caso de uso encerrado.|

---

# Fluxo Alternativo

**5a. Produto não cadastrado**

| Ações do Ator | Ações do Sistema |
|---|---|
|1. Operador informa que o produto não está cadastrado.| |
| |2. Sistema solicita o cadastro do novo produto.|

---

# Fluxo de Exceção

**4a. Quantidade inválida**

| Ações do Ator | Ações do Sistema |
|---|---|
|1. Operador insere uma quantidade inválida.| |
| |2. Sistema exibe mensagem de erro solicitando um valor válido.|

# 2.4 Diagrama de Caso de Uso – Sistema GDE

![Diagrama de Caso de Uso](https://github.com/Luca-Saboia/TG1---Desenvolvimento-de-Sistemas-II/blob/main/Diagrama_de%20_Caso_de_Uso.drawio.png?raw=true)