# 1. Modelagem com GRASP
## 1.1 Caso de Uso Principal
Para a aplicação dos padrões GRASP, foi selecionado o caso de uso “Registrar Entrada de Produto”, pois ele representa uma operação central do sistema de controle de estoque e envolve a interação harmônica e desacoplada entre diferentes camadas da aplicação (usuário, interface, controle, negócio e persistência).

### Resumo do fluxo corrigido:
- O operador inicia o processo de registro de entrada de produto na interface do sistema através da chamada iniciarRegistroEntrada.

- A interface :TelaEntradaProduto envia a mensagem de comando síncrona notificarInicioRegistro() para o :ControladorEntradaProduto.

- O controlador responde disparando a mensagem síncrona solicitarDadosEntrada() para a :TelaEntradaProduto, criando uma sub-ativação (bloco sobreposto) na camada de apresentação.

- O operador interage diretamente com essa sub-ativação inserindo as informações através da mensagem confirmarDados.

- A interface, de dentro do seu bloco sobreposto, realiza uma nova chamada de comando síncrona dadosCliente direcionada ao :ControladorEntradaProduto.

- O controlador assume a execução e delega a responsabilidade de orquestração do negócio para a classe intermediária, disparando registrarEntradaProduto(idProduto, quantidade) para o :GerenciadorEstoque.

- O :GerenciadorEstoque aciona a persistência enviando buscarProduto(idProduto) para o :BDEstoque.

- O :BDEstoque atua de forma puramente passiva, localiza o registro e devolve o objeto produto para o gerenciador.

- O :GerenciadorEstoque aciona a entidade de domínio enviando a mensagem somarQuantidade(quantidade) diretamente para o objeto :Produto.

- O :Produto processa a alteração de seu estado interno e responde com a confirmação produtoAtualizado.

- O :GerenciadorEstoque envia o objeto modificado de volta à persistência por meio da mensagem atualizarProduto(produto) direcionada ao :BDEstoque.

- O :BDEstoque realiza a gravação e devolve uma confirmacao de sucesso.

- O :GerenciadorEstoque repassa a confirmacao para o controlador, que finaliza a linha de tempo da operação.cao para o controlador, que finaliza a linha de tempo da operação atualizando o status final na interface.

## 1.2 Diagrama de Sequência de Projeto
![DiagramaSequenciaFinalCorrigido.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaSequenciaFinalCorrigido.drawio.svg)

## 1.3 Aplicação dos Padrões GRASP
A seguir são apresentados os padrões GRASP aplicados ao novo diagrama de sequência do caso de uso "Registrar Entrada de Produto", corrigidos conforme as diretrizes arquiteturais de boas práticas.

### 1. Controlador
**Aplicação:** O objeto :ControladorEntradaProduto recebe e coordena as mensagens de sistema vindas da camada de apresentação. Ele gerencia o fluxo disparando comandos para a tela se preparar e, posteriormente, recebe as informações estruturadas para dar andamento ao processo.

**Justificativa:** O padrão estabelece que o controlador deve coordenar os cenários de uso sem reter lógica de interface ou regras de domínio. A dinâmica de mensagens síncronas implementada segue estritamente o modelo de projeto (Design) orientado a eventos, onde a comunicação entre View e Controller ocorre de forma ativa através de comandos sequenciais, gerando sub-ativações na tela de forma adequada.

### 2. Especialista em Informação
**Aplicação:** A classe :Produto é a especialista nos dados do item, sendo a única responsável por executar o método somarQuantidade(quantidade) e modificar seu próprio saldo.

- O objeto :BDEstoque é o especialista na infraestrutura de dados, limitando-se a ler e extrair informações (buscarProduto) ou salvar o estado final (atualizarProduto).

**Justificativa:** Este padrão determina que as responsabilidades devem ser delegadas às classes que detêm as informações necessárias para executá-las. No diagrama revisado, o banco de dados funciona de maneira estritamente passiva e as lógicas de cálculo residem no domínio de negócio.

### 3. Baixo Acoplamento e Indireção
**Aplicação:** Introdução da classe de controle de negócio :GerenciadorEstoque como um componente de Indireção posicionado entre o controlador de apresentação, os objetos de domínio e os mecanismos de acesso ao banco de dados.

**Justificativa:** O controlador não possui mais conhecimento ou acoplamento com as tabelas ou métodos do banco de dados, e o banco de dados não possui mais vínculos ou chamadas de inicialização sobre os objetos de negócio. O isolamento provido pelo gerenciador intermediário reduz drasticamente as dependências em cascata do projeto, permitindo que alterações na persistência ou nas interfaces de tela não gerem impactos no núcleo de negócio.

### 4. Alta Coesão
**Aplicação:** Cada componente de software desempenha um papel único, especializado e bem delimitado:

- :TelaEntradaProduto: Trata exclusivamente a exibição e captura de interações do usuário.

- :ControladorEntradaProduto: Mapeia e distribui os eventos do sistema.

- :GerenciadorEstoque: Orquestra unicamente a ordem de execução do processo de negócio.

- :BDEstoque: Isola as transações físicas de armazenamento e recuperação.

- :Produto: Modifica exclusivamente suas propriedades de domínio.

**Justificativa:** A alta coesão assegura classes focadas e fáceis de manter. A remoção do papel de "intermediador de regras" que estava erroneamente atribuído ao banco de dados restabeleceu a coesão correta de todas as camadas.

### 5. Polimorfismo / Criador
**Nota de Projeto:** Este cenário específico não apresenta ramificações comportamentais que exijam estruturas polimórficas ou o uso de herança. O princípio Criador também não foi aplicado neste fluxo, visto que o produto manipulado já preexiste na base de dados, passando apenas por recuperação e incremento de saldo, o que dispensa a instanciação de novas entidades no escopo deste diagrama.

## 1.4 Considerações Finais
A reestruturação arquitetural do diagrama de sequência sanou em definitivo as falhas conceituais de acoplamento temporal e inversão de responsabilidade. Ao retirar do banco de dados o papel incorreto de acionar lógica de negócio e intermediar fluxos, a camada de persistência recuperou sua natureza puramente passiva.

A dinâmica de comunicação entre o :ControladorEntradaProduto e a :TelaEntradaProduto foi alinhada exatamente ao padrão de design síncrono exigido, eliminando retornos implícitos e utilizando sub-ativações baseadas em comandos. A centralização da regra de processo no :GerenciadorEstoque gerou um design multicamadas limpo, onde cada objeto atua estritamente dentro de sua competência GRASP.