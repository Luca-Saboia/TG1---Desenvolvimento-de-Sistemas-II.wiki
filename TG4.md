Welcome to the TG4---Desenvolvimento-de-Sistemas-II wiki!

Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

# 1. Modelagem com GRASP
## 1.1 Caso de Uso Principal

Para a aplicação dos padrões GRASP, foi selecionado o caso de uso “Registrar Entrada de Produto”, pois ele representa uma operação central do sistema de controle de estoque e envolve interação entre diferentes camadas (usuário, interface, controle e domínio).

### Resumo do fluxo:

- O operador acessa o sistema
- Informa o identificador do produto
- Informa a quantidade recebida
- O sistema valida e atualiza o estoquem nas entidades apropriadas.

## 1.2 Diagrama de Sequência de Projeto

![DiagramaSequencia.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaSequencia.drawio.svg)

## 1.3 Aplicação dos Padrões GRASP

A seguir são apresentados os principais padrões GRASP aplicados ao diagrama de sequência do caso de uso Registrar Entrada de Produto.

### 1. Controlador

Aplicação:
O objeto ControladorEntradaProduto foi definido como responsável por receber a requisição da interface (:TelaEntradaProduto) por meio da operação registrarEntradaProduto(idProduto, quantidade), além de coordenar o fluxo de execução entre os objetos do modelo.

Justificativa:
O padrão Controlador estabelece que um objeto deve ser responsável por tratar eventos do sistema. No diagrama, o controlador recebe a solicitação da interface e delega as operações necessárias às classes Produto e Estoque, evitando que a camada de apresentação contenha regras de negócio.

### 2. Especialista em Informação

Aplicação:

- A classe Produto é responsável por fornecer os dados do produto por meio da operação buscarProduto(idProduto).
- A classe Estoque é responsável por atualizar a quantidade através da operação atualizarQuantidadeProduto(produto, quantidade), utilizando internamente a operação somarQuantidade().

Justificativa:
O padrão Especialista em Informação orienta que as responsabilidades devem ser atribuídas às classes que possuem as informações necessárias para executá-las. No diagrama, a classe Produto detém os dados do produto, enquanto a classe Estoque é responsável pelo controle de quantidades, sendo a entidade mais adequada para realizar a atualização.

### 3. Baixo Acoplamento

Aplicação:

- A interface (:TelaEntradaProduto) comunica-se exclusivamente com o ControladorEntradaProduto.
- O controlador é o único responsável por interagir com as classes do modelo (Produto e Estoque).

Justificativa:

O baixo acoplamento reduz a dependência entre os componentes do sistema. No diagrama, observa-se que a interface não acessa diretamente o modelo, o que facilita a manutenção e a evolução do sistema.

### 4. Alta Coesão

Aplicação:

- A classe Produto é responsável apenas pelos dados do produto.
- A classe Estoque concentra a lógica relacionada à atualização de quantidade.
- O ControladorEntradaProduto coordena o fluxo da operação.

Justificativa:

A alta coesão garante que cada classe possua responsabilidades bem definidas e relacionadas entre si. No diagrama, cada objeto executa apenas funções pertinentes ao seu papel, contribuindo para a clareza e organização do sistema.

### 5. Indireção

Aplicação:

O ControladorEntradaProduto atua como intermediário entre a interface (:TelaEntradaProduto) e as classes do modelo (Produto e Estoque).

Justificativa:

O padrão Indireção promove a redução do acoplamento entre camadas. No diagrama, a interface não interage diretamente com o modelo, sendo o controlador responsável por mediar essa comunicação, aumentando a flexibilidade do sistema.

### 6. Criador

Aplicação:

No diagrama apresentado, não há criação explícita de objetos. Entretanto, a classe Estoque pode ser considerada responsável por gerenciar e manter os dados relacionados às quantidades dos produtos.

Justificativa:

O padrão Criador não está diretamente evidenciado no fluxo modelado. Contudo, em uma evolução do sistema, a classe Estoque poderia assumir a responsabilidade de criar registros de movimentação, por possuir relação direta com esses dados.

### 7.  Polimorfismo

Aplicação:
Não está repres
entado diretamente no diagrama de sequência.

Justificativa:
O polimorfismo pode ser aplicado em uma extensão do sistema, considerando diferentes tipos de movimentação de estoque (entrada, saída manual e saída automática), permitindo que comportamentos distintos sejam tratados de forma uniforme.

### 1.4 Considerações Finais

A aplicação dos padrões GRASP no diagrama de sequência permitiu definir de forma clara e organizada as responsabilidades entre os componentes do sistema. O uso do padrão Controlador foi fundamental para centralizar o fluxo da operação de registro de entrada de produto, enquanto o padrão Especialista em Informação assegurou que as responsabilidades fossem atribuídas às classes que possuem as informações necessárias para sua execução.

Além disso, a adoção dos princípios de baixo acoplamento e alta coesão contribui significativamente para a qualidade do sistema, facilitando sua manutenção, evolução e compreensão. A separação entre as camadas de interface, controle e modelo, conforme representado no diagrama, evidencia uma arquitetura alinhada às boas práticas de desenvolvimento de software.