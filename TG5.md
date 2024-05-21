Participantes: Caroline Cabral - 32366256 Guilherme Dores - 32368089 Renata Ardito - 32326416

TG5 – Modularização – Diagrama de componentes

![image](https://github.com/carolbegiato/TG1/assets/163134994/6848ddc1-7d2e-412f-af55-76360b823b35)


O diagrama de componentes da imagem representa um sistema de gerenciamento de pedidos para uma livraria online. O sistema é composto pelos seguintes componentes:

**Interface Web:** Este componente fornece aos usuários uma interface para interagir com o sistema. Os usuários podem usar a interface web para navegar pelos livros disponíveis, adicionar livros ao carrinho de compras, fazer pedidos e gerenciar suas contas.

**Serviço de Gerenciamento de Livros:** Este componente gerencia a informação sobre os livros disponíveis na livraria. O serviço de gerenciamento de livros inclui informações como título, autor, preço e disponibilidade.

**Serviço de Avaliação de Estado:** Este componente avalia o estado do pedido e notifica o cliente sobre o andamento do pedido. O serviço de avaliação de estado também pode ser usado para rastrear o pedido e fornecer informações sobre o status do envio.

**Serviço de Pagamentos:** Este componente processa os pagamentos dos pedidos. O serviço de pagamentos se integra com gateways de pagamento para garantir transações seguras.

**Serviço de Processamento de Pedidos e Envio:** Este componente processa os pedidos e os envia para o cliente. O serviço de processamento de pedidos e envio inclui tarefas como embalar o pedido, gerar a etiqueta de envio e enviar o pedido para a transportadora.

**Serviço de Notificações:** Este componente envia notificações aos clientes sobre o status de seus pedidos. As notificações podem ser enviadas por e-mail, SMS ou notificações push.

**Conexões entre Componentes**

Os componentes do sistema estão conectados entre si por linhas. As linhas representam as dependências entre os componentes. Por exemplo, a interface web depende do serviço de gerenciamento de livros para exibir informações sobre os livros disponíveis. O serviço de avaliação de estado depende do serviço de processamento de pedidos e envio para obter informações sobre o status do pedido.

As conexões entre os componentes são necessárias para que o sistema funcione corretamente. Cada componente precisa ser capaz de se comunicar com os outros componentes para realizar sua função.

