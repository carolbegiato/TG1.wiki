Participantes: Caroline Cabral - 32366256 Guilherme Dores - 32368089 Renata Ardito - 32326416

TG4 - Modelos de interação com aplicação de padrões GRASP

- Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.

![image](https://github.com/carolbegiato/TG1/assets/163134994/e62c3181-90f4-47e3-a465-e2a15841e0fa)


- Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

**Aplicação de Padrões GRASP:**

**Controller (Controlador):**

Responsabilidade: O objeto que controla o fluxo geral do processo.

Aplicação: O objeto Sistema é responsável por coordenar todas as interações entre os diferentes componentes do sistema, como o estoque, a equipe de conferência, a embalagem e o transporte.

**Creator (Criador):**

Responsabilidade: O objeto que cria instâncias de outros objetos.

Aplicação: O objeto Sistema é responsável por criar instâncias de objetos conforme necessário, como instâncias de Pedido e instâncias de objetos de estoque.

**Expert (Especialista):**

Responsabilidade: O objeto que possui as informações necessárias para realizar uma determinada tarefa.

Aplicação: O objeto Estoque é responsável por verificar a disponibilidade do livro, pois possui as informações sobre o estado do estoque.

**Low Coupling (Baixo Acoplamento):**

Responsabilidade: Reduzir o acoplamento entre classes, promovendo maior flexibilidade e facilidade de manutenção.

Aplicação: O sistema é projetado de forma que os objetos interajam entre si de forma independente, reduzindo a dependência entre eles. Por exemplo, o Sistema solicita a conferência do livro à Equipe de Conferência, mas não precisa saber os detalhes de como a conferência é feita.

**High Cohesion (Alta Coesão):**

Responsabilidade: Agrupar funcionalidades relacionadas em um único objeto.

Aplicação: Cada objeto no sistema tem uma responsabilidade clara e específica, como verificar estoque, conferir livro, embalar livro, etc., promovendo a alta coesão e facilitando a manutenção e entendimento do sistema.


- Descreva como os padrões foram aplicados e o motivo de sua utilização.
