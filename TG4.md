# 1. Modelagem com GRASP
## 1.1 Caso de Uso Principal
Para a aplicação dos padrões GRASP, foi selecionado o caso de uso “Registrar Entrada de Produto”, pois ele representa uma operação central do sistema de controle de estoque e envolve a interação harmônica e desacoplada entre diferentes camadas da aplicação (usuário, interface, controle, negócio e persistência).

### Resumo do fluxo corrigido:
- O operador inicia o processo de registro de entrada de produto na interface do sistema.

- A interface solicita ao controlador o processamento da operação.

- O controlador requisita os dados da entrada do produto.

- A interface retorna o identificador do produto e a quantidade informada.

- O controlador repassa a responsabilidade de negócio para o :GerenciadorEstoque, solicitando o registro da entrada.

- O :GerenciadorEstoque solicita ao :BDEstoque a busca do produto pelo seu identificador.

- O :BDEstoque localiza, atua de forma passiva e retorna os dados do produto para o gerenciador.

- O :GerenciadorEstoque envia uma mensagem para a própria entidade :Produto atualizar sua quantidade interna.

- O :Produto realiza a alteração de sua quantidade e retorna uma confirmação de sucesso.

- O :GerenciadorEstoque envia o objeto atualizado para o :BDEstoque persistir a alteração.

- O :BDEstoque confirma a gravação dos dados.

- O :GerenciadorEstoque devolve a confirmação para o controlador, que finaliza o fluxo da operação exibindo o sucesso na interface.

## 1.2 Diagrama de Sequência de Projeto
![DiagramaSequenciaFinalCorrigido.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaSequenciaFinalCorrigido.drawio.svg)

## 1.3 Aplicação dos Padrões GRASP
A seguir são apresentados os padrões GRASP aplicados ao novo diagrama de sequência do caso de uso "Registrar Entrada de Produto", corrigidos conforme as diretrizes arquiteturais de boas práticas.

### 1. Controlador
**Aplicação:** O objeto :ControladorEntradaProduto é o ponto de entrada dos eventos de sistema vindos da camada de apresentação. Ele recebe os dados fornecidos pela interface (:TelaEntradaProduto) e delega imediatamente a execução da regra de negócio para a camada lógica correspondente.

**Justificativa:** O padrão Controlador estabelece que um objeto de fora da camada de interface deve ser responsável por receber e coordenar os eventos do sistema. Ele atua como uma ponte leve, garantindo que a interface não contenha lógica de processamento ou regras de negócio.

### 2. Especialista em Informação
**Aplicação:** * A classe :Produto altera seu próprio saldo através do método somarQuantidade(quantidade), pois ela detém os atributos do produto.

O objeto :BDEstoque é o especialista em persistência, responsável estritamente por ler (buscarProduto) e gravar (atualizarProduto) os dados.

**Justificativa:** Este padrão determina que as responsabilidades devem ser atribuídas à classe que possui a informação necessária para executá-la. No modelo corrigido, o banco de dados limita-se a gerenciar os dados (comportamento passivo), enquanto a entidade de domínio (:Produto) manipula seu próprio estado.

### 3. Baixo Acoplamento e Indireção
**Aplicação:** Introdução do componente :GerenciadorEstoque (camada de serviço/negócio) como intermediário entre o :ControladorEntradaProduto, as entidades de domínio (:Produto) e o mecanismo de persistência (:BDEstoque).

**Justificativa:** O controlador não acessa diretamente o banco de dados e nem o banco de dados interage com as regras de negócio. A inclusão do :GerenciadorEstoque serve como uma Indireção que reduz drasticamente o acoplamento do sistema. Isso garante que mudanças na forma de persistência ou na interface não gerem impactos em cascata no restante do código.

### 4. Alta Coesão
**Aplicação:** * :TelaEntradaProduto foca exclusivamente na interação com o usuário.

:ControladorEntradaProduto apenas gerencia os eventos da tela e direciona para o fluxo de negócio.

:GerenciadorEstoque orquestra puramente a lógica do processo de entrada.

:BDEstoque isola os comandos SQL/Acesso a dados.

**Justificativa:** A alta coesão garante que cada classe possua uma atribuição altamente focada, específica e bem definida. A remoção de responsabilidades de controle que antes estavam erroneamente atribuídas ao banco de dados restabeleceu a coesão correta da camada de persistência.

### 5. Polimorfismo / Criador
**Nota de Projeto:** Este cenário específico não faz uso de estruturas polimórficas ou de herança. O princípio Criador também não foi aplicado neste fluxo, dado que o produto já existe no banco de dados e passa apenas por um processo de recuperação e atualização de estado, não demandando a instanciação de novas entidades no contexto atual.

## 1.4 Considerações Finais
A reestruturação do diagrama de sequência sanou os problemas de acoplamento e inversão de responsabilidades da versão anterior. Ao retirar do banco de dados (:BDEstoque) o papel inadequado de intermediar lógica e iniciar chamadas para o domínio, o sistema passou a respeitar a natureza passiva e coesa que se espera de uma camada de persistência.

A centralização do fluxo de negócios no :GerenciadorEstoque estabeleceu uma arquitetura em camadas limpa, escalável e de fácil manutenção. O resultado final demonstra uma clara separação de conceitos (Interface, Controle, Domínio e Persistência), aderindo estritamente aos princípios de design orientado a objetos preconizados pelo GRASP.