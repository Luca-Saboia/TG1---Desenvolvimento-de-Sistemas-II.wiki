Welcome to the TG4---Desenvolvimento-de-Sistemas-II wiki!

Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

# 1. Modelagem com GRASP
## 1.1 Caso de Uso Principal

Para a aplicação dos padrões GRASP, foi selecionado o caso de uso “Registrar Entrada de Produto”, pois ele representa uma operação central do sistema de controle de estoque e envolve interação entre diferentes camadas (usuário, interface, controle e domínio).

### Resumo do fluxo:

- O operador inicia o processo de registro de entrada de produto na interface do sistema.
- A interface solicita ao controlador o processamento da operação.
- O controlador requisita os dados da entrada do produto.
- A interface retorna o identificador do produto e a quantidade informada.
- O controlador solicita ao :BDEstoque a busca do produto informado.
- O :BDEstoque localiza e retorna os dados do produto.
- O controlador solicita ao :BDEstoque a atualização da quantidade do produto.
- O :BDEstoque encaminha a solicitação para a classe :Estoque.
- A classe :Estoque solicita ao :Produto a atualização da quantidade.
- O produto realiza a alteração da quantidade em estoque.
- O sistema retorna uma confirmação da atualização realizada.
- O controlador recebe a confirmação e finaliza o fluxo da operação.


## 1.2 Diagrama de Sequência de Projeto

![DiagramaSequenciaFinalCorrigido.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaSequenciaFinalCorrigido.drawio.svg)

## 1.3 Aplicação dos Padrões GRASP

A seguir são apresentados os principais padrões GRASP aplicados ao diagrama de sequência do caso de uso Registrar Entrada de Produto.

### 1. Controlador
#### Aplicação:

O objeto :ControladorEntradaProduto foi definido como responsável por coordenar o fluxo da operação de registro de entrada de produto. Ele recebe os dados fornecidos pela interface e realiza a comunicação com os demais objetos do sistema.

#### Justificativa:

O padrão Controlador estabelece que um objeto deve ser responsável por tratar os eventos do sistema. No diagrama, o controlador centraliza o fluxo da operação, evitando que a interface contenha regras de negócio ou acesso direto às classes do domínio.

### 2. Especialista em Informação
#### Aplicação:

A classe :Produto é responsável por armazenar e manipular os dados relacionados ao produto.

A classe :Estoque é responsável pela lógica de atualização da quantidade disponível dos produtos.

O objeto :BDEstoque é responsável pela persistência e recuperação das informações armazenadas.

#### Justificativa:

O padrão Especialista em Informação determina que as responsabilidades devem ser atribuídas às classes que possuem as informações necessárias para executá-las. No diagrama, cada objeto executa operações relacionadas às informações que administra, garantindo melhor distribuição das responsabilidades.

### 3. Baixo Acoplamento
#### Aplicação:

A interface :TelaEntradaProduto comunica-se apenas com o :ControladorEntradaProduto.

O controlador não acessa diretamente as entidades do domínio, utilizando o :BDEstoque como intermediário.

#### Justificativa:

O baixo acoplamento reduz dependências entre os componentes do sistema. No diagrama, a separação entre interface, controle, persistência e domínio facilita futuras alterações e melhora a manutenção do sistema.

### 4. Alta Coesão
#### Aplicação:

A classe :TelaEntradaProduto é responsável apenas pela interação com o usuário.

O :ControladorEntradaProduto coordena o fluxo da operação.

A classe :Estoque concentra as regras relacionadas ao controle de quantidade.

A classe :Produto manipula apenas informações referentes ao produto.

#### Justificativa:

A alta coesão garante que cada classe possua responsabilidades específicas e bem definidas. No diagrama, cada objeto executa funções relacionadas exclusivamente ao seu papel dentro do sistema, tornando a estrutura mais organizada e compreensível.

### 5. Indireção
#### Aplicação:

O objeto :BDEstoque atua como intermediário entre o :ControladorEntradaProduto e as classes do domínio (:Estoque e :Produto).

#### Justificativa:

O padrão Indireção reduz o acoplamento direto entre os componentes do sistema. No diagrama, o controlador não acessa diretamente o estoque, utilizando o :BDEstoque para intermediar as operações de consulta e atualização dos dados.

### 6. Criador
#### Aplicação:

A classe :Estoque é responsável por gerenciar as operações relacionadas às movimentações de quantidade dos produtos.

O objeto :BDEstoque é responsável pela recuperação e persistência dos dados necessários para a operação.

#### Justificativa:

O padrão Criador sugere que uma classe deve ser responsável por criar ou gerenciar objetos com os quais possui forte relacionamento. Embora o diagrama não apresente criação explícita de objetos, o :Estoque e o :BDEstoque possuem responsabilidades diretamente relacionadas ao gerenciamento das informações de estoque.

### 7. Polimorfismo
#### Aplicação:

Esse diagrama não possui polimorfismo.

## 1.4 Considerações Finais

A aplicação dos padrões GRASP no diagrama de sequência permitiu estruturar o sistema de forma organizada, distribuindo corretamente as responsabilidades entre os componentes da aplicação. O uso do padrão Controlador foi essencial para centralizar o fluxo da operação, enquanto os padrões Especialista em Informação e Alta Coesão contribuíram para uma divisão clara das funções de cada classe.

Além disso, a utilização do padrão Indireção e do princípio de Baixo Acoplamento favorece a manutenção e evolução do sistema, reduzindo dependências entre as camadas da aplicação. A separação entre interface, controle, persistência e domínio observada no diagrama demonstra uma arquitetura alinhada às boas práticas de desenvolvimento de software orientado a objetos.