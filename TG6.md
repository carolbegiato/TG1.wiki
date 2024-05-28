Participantes: Caroline Cabral - 32366256 Guilherme Dores - 32368089 Renata Ardito - 32326416

TG6 – Descrição da arquitetura do sistema 

![image](https://github.com/carolbegiato/TG1/assets/163134994/b08e04e4-0f75-495c-ae19-a19472a91b2b)

Descrição da Arquitetura do Sistema e Diagrama de Pacotes

Para a construção do sistema de vendas de livros online, usaremos uma arquitetura em camadas. Esta abordagem permite separar as responsabilidades do sistema em diferentes camadas, facilitando a manutenção, a escalabilidade e a reutilização de componentes. As principais camadas são:

**Camada de Apresentação:** Interface com o usuário, incluindo páginas da web e aplicativo móvel.

**Camada de Aplicação:** Lógica de negócios e fluxo de trabalho do sistema.

**Camada de Domínio:** Regras de negócio e entidades do domínio (livros, pedidos, usuários).

**Camada de Infraestrutura:** Comunicação com sistemas externos, persistência de dados, e serviços utilitários.

**Diagrama de Pacotes**
O diagrama de pacotes representa a estrutura do sistema e como os diferentes componentes interagem entre si. Abaixo está a descrição dos principais pacotes e suas interações.

**Pacotes Principais**

PresentationLayer

WebUI: Interfaces de usuário para navegação web.

MobileApp: Interfaces de usuário para o aplicativo móvel.

ApplicationLayer

OrderProcessing: Gerencia o fluxo de processamento de pedidos.

InventoryManagement: Gerencia o estoque de livros.

UserManagement: Gerencia as contas e perfis de usuários.

PaymentProcessing: Gerencia transações de pagamento.

DomainLayer

Entities: Classes representando entidades principais (Livro, Pedido, Usuário).

Services: Serviços de domínio que implementam regras de negócio.

InfrastructureLayer

DatabaseAccess: Comunicação com o banco de dados.

ExternalServices: Integração com serviços externos (pagamento, entrega).

Messaging: Serviços de mensageria para comunicação assíncrona.

**Detalhamento dos Pacotes**

PresentationLayer

WebUI: Contém todos os componentes de interface do usuário para a versão web do sistema, como páginas HTML, CSS e scripts JavaScript.

MobileApp: Inclui todas as interfaces de usuário para o aplicativo móvel, como layouts, views, e controllers específicos para plataformas móveis (Android/iOS).

ApplicationLayer

OrderProcessing: Implementa a lógica de negócio para processar pedidos, desde a seleção do livro até a confirmação da compra.

InventoryManagement: Gerencia o estoque de livros, incluindo a verificação de disponibilidade e atualização de quantidades.

UserManagement: Gerencia as operações relacionadas aos usuários, como cadastro, login, e manutenção de perfis.

PaymentProcessing: Responsável pelo processamento das transações de pagamento, incluindo integração com gateways de pagamento.


DomainLayer

Entities: Define as principais entidades do domínio, como Livro, Pedido e Usuário, encapsulando os atributos e comportamentos relacionados.

Services: Contém a lógica de negócio específica que manipula as entidades, como regras para descontos, cálculos de frete e validações.

InfrastructureLayer

DatabaseAccess: Implementa a persistência de dados, incluindo repositórios e unidades de trabalho para acessar o banco de dados.

ExternalServices: Gerencia a integração com serviços externos, como provedores de pagamento e serviços de entrega.

Messaging: Suporta comunicação assíncrona entre diferentes partes do sistema através de filas de mensagens ou eventos.
