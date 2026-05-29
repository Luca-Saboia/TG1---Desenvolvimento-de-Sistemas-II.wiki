# 1. Modelagem com GRASP
## 1.1 Caso de Uso Principal
Para a aplicação dos padrões GRASP, foi selecionado o caso de uso “Registrar Entrada de Produto”, pois ele representa uma operação central do sistema de controle de estoque e envolve a interação harmônica e desacoplada entre diferentes camadas da aplicação (usuário, interface, controle, negócio e persistência).

### Resumo do fluxo corrigido:
- O operador inicia o processo de registro de entrada de produto na interface do sistema através da chamada iniciarRegistroEntrada().

- A interface :TelaEntradaProduto envia a mensagem notificarInicioRegistro() para o :ControladorEntradaProduto.

- O controlador assume a coordenação inicial e responde para a interface com solicitarDadosEntrada(), instruindo a tela a se preparar para a recepção dos dados.

- A interface retorna visualmente para o operador a mensagem solicitarConfirmacaoDados e entra em estado de espera. O fluxo síncrono é pausado.

- O operador insere as informações necessárias e dispara o evento físico de confirmação na tela: confirmarDados(idProduto, quantidade).

- A interface captura o evento e despacha a requisição formal para o controlador através do método registrarEntradaProduto(idProduto, quantidade).

- O controlador delega a responsabilidade de orquestração do negócio para a classe intermediária, disparando registrarEntradaProduto(idProduto, quantidade) para o :GerenciadorEstoque.

- O :GerenciadorEstoque aciona a persistência enviando buscarProduto(idProduto) para o :BDEstoque.

- O :BDEstoque atua de forma puramente passiva, localiza o registro e devolve o objeto produto para o gerenciador.

- O :GerenciadorEstoque aciona a entidade de domínio enviando a mensagem somarQuantidade(quantidade) diretamente para o objeto :Produto.

- O :Produto processa a alteração de seu estado interno e responde com a confirmação produtoAtualizado.

- O :GerenciadorEstoque envia o objeto modificado de volta à persistência por meio da mensagem atualizarProduto(produto) direcionada ao :BDEstoque.

- O :BDEstoque realiza a gravação e devolve uma confirmacao de sucesso.

- O :GerenciadorEstoque repassa a confirmacao para o controlador, que finaliza a linha de tempo da operação atualizando o status final na interface.

## 1.2 Diagrama de Sequência de Projeto
![DiagramaSequenciaFinalCorrigido.drawio.svg](https://github.com/Luca-Saboia/Desenvolvimento-de-Sistemas-II/blob/main/DiagramaSequenciaFinalCorrigido.drawio.svg)

## 1.3 Aplicação dos Padrões GRASP
A seguir são apresentados os padrões GRASP aplicados ao novo diagrama de sequência do caso de uso "Registrar Entrada de Produto", corrigidos conforme as diretrizes arquiteturais de boas práticas.

### 1. Controlador
**Aplicação:** O objeto :ControladorEntradaProduto centraliza o recebimento dos eventos de sistema originados na camada de apresentação (:TelaEntradaProduto). Ele coordena as fases de inicialização e recepção de dados, delegando as regras operacionais para a camada lógica de negócios.

**Justificativa:** O padrão estabelece que o controlador deve gerenciar os cenários de uso sem reter regras de negócio e sem poluir a interface visual com lógica procedural. A separação temporal implementada garante que o controlador não bloqueie a aplicação de forma artificial enquanto o operador digita as informações na tela, respeitando o ciclo de vida orientado a eventos (Actor-Driven).

### 2. Especialista em Informação
**Aplicação:** * A classe :Produto é a especialista nos dados do item, sendo a única responsável por executar o método somarQuantidade(quantidade) e modificar seu próprio saldo.

- O objeto :BDEstoque é o especialista na infraestrutura de dados, limitando-se a ler e extrair informações (buscarProduto) ou salvar o estado final (atualizarProduto).

**Justificativa:** Este padrão determina que as responsabilidades devem ser delegadas às classes que detêm as informações necessárias para executá-las. No diagrama revisado, eliminou-se a inversão de papéis do modelo antigo: o banco de dados agora funciona de maneira estritamente passiva e as lógicas de cálculo residem no domínio de negócio.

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

A centralização da regra de processo no :GerenciadorEstoque gerou um design multicamadas limpo, onde cada objeto atua estritamente dentro de sua competência GRASP. O fluxo resultante reflete uma estrutura resiliente, coesa e perfeitamente alinhada com as melhores práticas de desenvolvimento orientado a objetos.