Welcome to the TG3---Desenvolvimento-de-Sistemas-II wiki!


Aluno: Luca Silva Saboia - RA: 10736834 Aluno: Anthony Veloso - RA: 10737481 Aluno: Matheus Mancini - RA: 10742794 Aluno: Eduardo Olivato - RA: 10738072

# 1. Levantamento de Requisitos
 O levantamento de requisitos foi realizado com base nos artefatos desenvolvidos nas etapas anteriores do projeto,
incluindo o Diagrama de Caso de Uso, os protótipos de interface e o modelo de domínio do sistema. Inicialmente, cada
integrante do grupo realizou individualmente a identificação dos requisitos do sistema. Posteriormente, foi realizada uma
reunião colaborativa para consolidar os requisitos, remover duplicidades e definir as funcionalidades essenciais. O sistema
GDE tem como objetivo realizar o gerenciamento de estoque, permitindo o cadastro de produtos, controle de
movimentações e integração com um sistema externo de vendas.
# 2. Especificação de Requisitos
 A especificação de requisitos formaliza as funcionalidades e restrições do sistema, seguindo o template de requisitos
suplementares.
# 3. Requisitos Funcionais (RF)
| Código | Descrição | Ator | 
|-----|-----|-----|
| RF01 | Realizar login no sistema | Administrador / Operador |  
| RF02 | Cadastrar produto | Administrador |  
| RF03 | Editar produto |  Administrador |
| RF04 | Excluir produto | Administrador |
| RF05 | Registrar entrada de produtos | Operador de Estoque |
| RF06 | Registrar saída de produtos | Operador de Estoque |
| RF07 | Consultar estoque | Operador de Estoque |
| RF08 | Gerar relatório de estoque | Administrador |
| RF09 | Receber dados do sistema de vendas | Sistema de Vendas |
| RF10 | Atualizar estoque automaticamente após venda | Sistema de Vendas |

# 4. Requisitos Não Funcionais (RNF)

- Usabilidade: Interface simples e intuitiva baseada nos protótipos definidos.
- Segurança: O acesso ao sistema deve exigir autenticação e permissões por perfil.
- Desempenho: O sistema deve responder às operações principais em até 2 segundos.
- Disponibilidade: O sistema deve estar disponível durante o horário comercial.
- Integridade dos Dados: O sistema não deve permitir valores negativos no estoque.
- Compatibilidade: O sistema deve funcionar em navegadores modernos.

# 5. Requisitos Suplementares
- Persistência de dados em banco relacional;
- Registro histórico das movimentações;
- Interface baseada em dashboard;
- Controle de acesso por níveis de usuário;
- Integração com sistema externo de vendas.

# 6. Regras de Negócio (RN)
| Código | Regra de Negócio
|-----|-----|
| RN01 | A quantidade em estoque não pode ser negativa |
| RN02 | Apenas administradores podem cadastrar, editar ou excluir produtos |
| RN03 | Operadores realizam apenas movimentações |
| RN04 | Toda movimentação deve ser registrada no histórico |
| RN05 | Cada produto deve possuir identificador único |
| RN06 | Toda venda gera automaticamente uma saída de estoque |

# 7. Artefatos Utilizados

- Diagrama de Caso de Uso;
- Protótipos de Interface;
- Modelo de Domínio;
- Discussões colaborativas do grupo