TG3 – Levantamento e especificação de requisitos

1.Levantamento de requisitos:
 
1.**Cadastro de Produtos:** O sistema deve permitir o cadastro de livros disponíveis em estoque, incluindo informações como título, autor, quantidade disponível, preço, etc.

2.**Seleção de Produtos:** O sistema deve permitir a seleção de produtos a serem enviados para os clientes a partir do estoque disponível.

3.**Verificação Automatizada de Produtos:** O sistema deve incluir um módulo de verificação automatizada dos produtos que passam pela esteira, garantindo que estejam corretos e em bom estado.

4.**Embalagem Automatizada:** O sistema deve incluir um processo automatizado de embalagem dos produtos verificados.

5.**Gestão de Transporte:** O sistema deve incluir um módulo de gestão de transporte que organize a logística de envio dos produtos embalados para as casas dos clientes.

6.**Registro de Pedidos:** O sistema deve permitir o registro dos pedidos feitos pelos clientes, incluindo informações sobre os produtos selecionados, endereço de entrega, data de entrega, etc.

7.**Notificação de Status:** O sistema deve ser capaz de notificar os clientes sobre o status do pedido, desde a seleção do produto até a entrega final.

8.**Eficiência:** O sistema deve ser eficiente o suficiente para lidar com um grande volume de pedidos, minimizando o tempo de processamento e envio.

9.**Confiabilidade:** O sistema deve ser confiável para garantir que os produtos corretos sejam enviados aos clientes e que os processos automatizados funcionem conforme esperado.

10.**Escalabilidade:** O sistema deve ser escalável para lidar com o aumento futuro na demanda de vendas de livros online.

11.**Facilidade de Uso:** O sistema deve ser de fácil utilização para os funcionários que irão operá-lo, incluindo interface intuitiva e instruções claras.

12.**Segurança:** O sistema deve garantir a segurança dos dados dos clientes e da empresa, protegendo informações confidenciais e prevenindo acessos não autorizados.

13.**Integração com Sistemas Externos:** O sistema deve ser capaz de integrar-se com outros sistemas externos, como sistemas de pagamento online, para facilitar o processamento de pedidos e pagamentos.

14.**Manutenibilidade:** O sistema deve ser facilmente mantido e atualizado para garantir sua operação contínua e eficaz.

2.Especificação de requisitos: 

1. **Introdução**
A Biblioteca Online é um sistema projetado para permitir que os usuários se registrem, naveguem e solicitem livros disponíveis para empréstimo. A equipe da biblioteca é responsável por verificar a disponibilidade dos livros escolhidos pelos usuários e garantir que estejam em bom estado antes de serem emprestados.

2. **Requisitos Funcionais**
Os requisitos funcionais descrevem as interações diretas do usuário com o sistema e as operações que o sistema deve executar.

2.1 **Cadastro de Usuário**
O sistema deve permitir que os usuários se cadastrem fornecendo informações como nome, endereço de e-mail e senha.
O sistema deve validar os dados do usuário durante o processo de cadastro.
O sistema deve permitir que os usuários atualizem suas informações pessoais, como endereço e número de telefone.

2.2 **Navegação e Busca de Livros**
O sistema deve fornecer uma interface de usuário para navegar pelos livros disponíveis, incluindo categorias, autores e títulos.
O sistema deve permitir que os usuários busquem livros por título, autor ou categoria.
Os usuários devem ser capazes de visualizar informações detalhadas sobre cada livro, incluindo sinopse, disponibilidade e condição.

2.3 **Solicitação de Livros**
Os usuários devem ser capazes de solicitar empréstimos de livros disponíveis.
O sistema deve registrar as solicitações dos usuários e atualizar o status do livro para "solicitado".
Os usuários devem receber uma confirmação de que sua solicitação foi recebida.

2.4 **Verificação de Disponibilidade e Condição do Livro**
A equipe da biblioteca deve ter acesso a uma interface para visualizar as solicitações pendentes e verificar a disponibilidade dos livros solicitados.
A equipe da biblioteca deve inspecionar cada livro solicitado para garantir que esteja em bom estado antes de confirmar o empréstimo.
O sistema deve atualizar o status do livro para "emprestado" após a verificação bem-sucedida.

3. **Requisitos Não Funcionais**
Os requisitos não funcionais descrevem atributos de qualidade do sistema, como desempenho, segurança e usabilidade.

3.1** Desempenho**
O sistema deve ser capaz de lidar com múltiplos usuários simultaneamente sem degradação significativa do desempenho.
As operações de busca e atualização do sistema devem ser rápidas e eficientes.

3.2 **Segurança**
O sistema deve proteger os dados dos usuários, incluindo informações pessoais e histórico de empréstimos, por meio de medidas de segurança como criptografia e controle de acesso.
A autenticação de usuários deve ser implementada de forma segura, utilizando práticas recomendadas de gerenciamento de identidade.

3.3 **Usabilidade**
A interface do usuário deve ser intuitiva e fácil de usar, mesmo para usuários inexperientes.
O sistema deve fornecer feedback claro e relevante durante todas as interações do usuário, como confirmações de ação e mensagens de erro.

4.** Regras de Negócio**
As regras de negócio definem as políticas e restrições que regem o comportamento do sistema e dos usuários.

4.1 **Condições de Empréstimo**
Cada usuário pode solicitar um número máximo de livros para empréstimo por vez, conforme determinado pela política da biblioteca.
Os livros emprestados devem ser devolvidos dentro do prazo especificado pela biblioteca, caso contrário, serão aplicadas penalidades conforme as políticas de empréstimo.

4.2 **Inspeção de Livros**
A equipe da biblioteca deve seguir um procedimento padrão para inspecionar a condição de cada livro antes de confirmar o empréstimo.
Os livros danificados devem ser marcados como indisponíveis para empréstimo até que sejam reparados ou substituídos.

Esta especificação de requisitos define os requisitos funcionais, não funcionais e as regras de negócio para o sistema da Biblioteca Online. Esses requisitos servem como base para o desenvolvimento e implementação do sistema, garantindo que atenda às necessidades dos usuários e às políticas da biblioteca.

