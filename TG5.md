Participantes: Caroline Cabral - 32366256 Guilherme Dores - 32368089 Renata Ardito - 32326416

TG5 – Modularização – Diagrama de componentes

![image](https://github.com/carolbegiato/TG1/assets/163134994/49567e0e-3f0b-4479-a453-9d3bdc749113)



O diagrama de componentes ilustra um sistema de venda de livros online. O sistema é composto por diversos componentes, cada um com uma função específica:

**Interface Web:** Fornece aos usuários uma interface para navegar pelo site, pesquisar livros, adicionar itens ao carrinho de compras e realizar o checkout.

**Serviço de gerenciamento de livros:** Gerencia o catálogo de livros, incluindo informações como título, autor, preço e disponibilidade.

**Serviço de avaliação de estado:** Avalia o estado do pedido, incluindo o status do pagamento, o status do envio e a localização do pedido.

**Serviço de pagamentos:** Processa pagamentos por meio de cartões de crédito, débito ou outras formas de pagamento.

**Serviço de processamento de pedidos e envio:** Processa pedidos, incluindo a geração de etiquetas de envio e o envio dos pedidos para os clientes.

**Serviço de notificações:** Envia notificações aos usuários sobre o status de seus pedidos, incluindo confirmação de compra, atualização de status e entrega.

**Conexões entre os componentes**

Os componentes do sistema estão conectados entre si por meio de interfaces. Uma interface define os métodos que um componente pode chamar para interagir com outro componente.

**Interface Web:** A interface Web se conecta ao serviço de gerenciamento de livros para obter informações sobre os livros disponíveis. Também se conecta ao serviço de avaliação de estado para obter informações sobre o status dos pedidos e ao serviço de notificações para enviar notificações aos usuários.

**Serviço de gerenciamento de livros:** O serviço de gerenciamento de livros se conecta ao serviço de pagamentos para processar pagamentos e ao serviço de processamento de pedidos e envio para enviar pedidos.

**Serviço de avaliação de estado:** O serviço de avaliação de estado se conecta ao serviço de pagamentos para obter informações sobre o status dos pagamentos e ao serviço de processamento de pedidos e envio para obter informações sobre o status dos envios.

**Serviço de pagamentos:** O serviço de pagamentos se conecta ao serviço de gerenciamento de livros para obter informações sobre o pedido e ao serviço de notificações para enviar notificações aos usuários sobre o status do pagamento.

**Serviço de processamento de pedidos e envio:** O serviço de processamento de pedidos e envio se conecta ao serviço de gerenciamento de livros para obter informações sobre o pedido e ao serviço de notificações para enviar notificações aos usuários sobre o status do envio.

**Serviço de notificações:** O serviço de notificações se conecta ao serviço de avaliação de estado para obter informações sobre o status dos pedidos e ao serviço de pagamentos para obter informações sobre o status dos pagamentos.
