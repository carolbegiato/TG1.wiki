Participantes: Caroline Cabral - 32366256 Guilherme Dores - 32368089 Renata Ardito - 32326416

TG4 - Modelos de interação com aplicação de padrões GRASP

- Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.

![image](https://github.com/carolbegiato/TG1/assets/163134994/e62c3181-90f4-47e3-a465-e2a15841e0fa)


- Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

**Controller (Controlador):**

Responsabilidade: O objeto que controla o fluxo geral do processo.

Aplicação: O objeto Sistema é responsável por coordenar todas as interações entre os diferentes componentes do sistema, como o estoque, a equipe de conferência, a embalagem e o transporte.

**Creator (Criador):**

Responsabilidade: O objeto que cria instâncias de outros objetos.

Aplicação: O objeto Sistema é responsável por criar instâncias de objetos conforme necessário, como instâncias de Pedido e instâncias de objetos de estoque.

**Expert (Especialista):**

Responsabilidade: O objeto que possui as informações necessárias para realizar uma determinada tarefa.

Aplicação: O objeto Estoque é responsável por verificar a disponibilidade do livro, pois possui as informações sobre o estado do estoque.


- Descreva como os padrões foram aplicados e o motivo de sua utilização.

O Cliente inicia o processo, fazendo login ou entrando no sistema. A View recebe a solicitação do Cliente e exibe a tela de boas-vindas. O Cliente seleciona o livro desejado. A View envia a solicitação para o Controller, que registra o pedido. O Controller solicita ao Cliente informações sobre o pagamento. O Cliente informa a quantidade e confirma o pagamento. O Controller verifica o estoque e retorna o preço total. O Cliente confirma o pagamento. O Controller conclui o pedido, finalizando a transação. A View exibe a tela de pedido concluído ao Cliente.
