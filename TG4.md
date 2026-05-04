Welcome to the TG4---Desenvolvimento-de-Sistemas-II wiki!

Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

Diagrama de Sequência – Caso de Uso: Registrar Entrada de Produto
Objetivo

Este diagrama tem como objetivo representar o fluxo de interação entre os objetos do sistema no caso de uso Registrar Entrada de Produto, aplicando os princípios do GRASP para uma adequada atribuição de responsabilidades.

Participantes
TelaEntradaProduto (Boundary)
ctlEstoque (Controller)
Produto (Entidade de negócio)
Diagrama de Sequência (PlantUML)

@startuml
actor Operador

boundary TelaEntradaProduto
control ctlEstoque
entity Produto

Operador -> TelaEntradaProduto : informarEntrada(idProduto, qtd)

TelaEntradaProduto -> ctlEstoque : registrarEntrada(idProduto, qtd)

ctlEstoque -> Produto : buscarProduto(idProduto)
Produto --> ctlEstoque : produto

ctlEstoque -> Produto : adicionarEstoque(qtd)
Produto -> Produto : atualizarQuantidade()

Produto --> ctlEstoque : confirmação

ctlEstoque --> TelaEntradaProduto : exibirSucesso()
@enduml

Aplicação dos Padrões GRASP
Controller (Controlador)

Classe: ctlEstoque

O controlador é responsável por receber a requisição do sistema e coordenar o fluxo de execução. No diagrama, o ctlEstoque recebe a solicitação da interface e delega as operações aos objetos de negócio.

Motivo da utilização:
Evitar que a interface ou outras classes assumam responsabilidades indevidas, mantendo a separação de responsabilidades no sistema.

Information Expert (Especialista da Informação)

Classe: Produto

A classe Produto é responsável por atualizar a quantidade em estoque, pois possui as informações necessárias para realizar essa operação.

Motivo da utilização:
Garantir que cada responsabilidade seja atribuída à classe que possui os dados necessários, evitando centralização de lógica em componentes inadequados.

Low Coupling (Baixo Acoplamento)

O sistema foi estruturado de forma que o ctlEstoque interaja com o Produto apenas por meio de métodos, sem acessar diretamente seus atributos internos.

Motivo da utilização:
Reduzir o nível de dependência entre as classes, facilitando a manutenção e evolução do sistema.

High Cohesion (Alta Coesão)

Cada classe possui uma responsabilidade bem definida:

A interface trata da interação com o usuário
O controlador coordena o fluxo
A entidade executa as regras de negócio

Motivo da utilização:
Melhorar a organização do sistema, tornando-o mais compreensível e fácil de manter.

Creator (Criador)

Embora não esteja explicitamente representado no diagrama, o padrão Creator pode ser aplicado em situações onde há necessidade de criação de novos objetos relacionados ao domínio.

Motivo da utilização:
Atribuir a responsabilidade de criação a classes que possuem relação direta com o objeto criado, evitando acoplamento desnecessário.

Considerações Finais

A aplicação dos padrões GRASP permite uma melhor distribuição de responsabilidades entre os objetos do sistema. O controlador atua apenas como coordenador, enquanto as regras de negócio permanecem nas entidades apropriadas.