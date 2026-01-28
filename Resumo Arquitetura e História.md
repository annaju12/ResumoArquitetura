
`                                     `**Resumo Arquitetura e História**

**- Evolução das Arquiteturas Físicas**

A história da computação é marcada pela transição da centralização para a distribuição de recursos:

**Mainframe:** Arquitetura centralizada e monolítica onde tudo rodava em uma única máquina poderosa. Usuários acessavam via "terminais burros".

**Cliente-Servidor (2-Tier):** A lógica de negócio ficava no computador do usuário (.exe), que se conectava diretamente ao banco de dados. O grande problema era a dificuldade de manutenção, exigindo atualizações manuais em cada máquina.

**3-Camadas (3-Tier):** Introduziu o **Servidor de Aplicação**. A lógica foi centralizada, permitindo que alterações fossem refletidas em todos os usuários sem reinstalações locais.

**4-Camadas (4-Tier):** Com a chegada do **Servidor Web**, a interface passou a ser acessada via navegador (HTML/CSS/JS), eliminando a necessidade de instalar qualquer software no cliente.

**- Padrões e Camadas Lógicas**

Para organizar o código internamente, Alex aprendeu que a arquitetura deve separar responsabilidades de forma modular.

**Camadas de Isolamento:** Cada camada (Apresentação, Negócio, Dados) deve se comunicar apenas com a adjacente. O **"Architecture Sinkhole"** ocorre quando a apresentação acessa o banco diretamente, gerando alto acoplamento.

**MVC (Model-View-Controller):** Padrão que separa a interface (View), os dados (Model) e a lógica de controle (Controller).

**Princípios SOLID:** Alex utilizou o **S** (Responsabilidade Única) para garantir alta coesão e o **D** (Inversão de Dependência) para que o núcleo do sistema (Domínio) não dependesse de detalhes técnicos como o banco de dados.

**- Arquiteturas Modernas e Escalabilidade**

À medida que os sistemas crescem, surgem novos estilos para garantir resiliência e desempenho:

**Arquitetura Hexagonal (Ports & Adapters):** Foca em proteger o núcleo da aplicação (regras de negócio) através de interfaces (portas) e implementações externas (adaptadores).

**Clean Architecture:** Evolução que define círculos concêntricos onde a dependência sempre aponta para o centro (Entidades e Casos de Uso).

**Microsserviços:** Divide o sistema em serviços autônomos por domínio (ex: pagamentos, catálogo), permitindo escalabilidade horizontal independente.

**Pub/Sub e Event-Driven:** O sistema reage a eventos de forma assíncrona. Um serviço publica uma mensagem e outros "assinam" para reagir, garantindo desacoplamento total.

**CQRS:** Separa as operações de escrita (Commands) das de leitura (Queries) para otimizar o desempenho em sistemas com alto volume de dados.

**- Infraestrutura e Qualidade**

O resumo destaca que "arquitetura não é só código":

**Deploy Profissional:** O uso de **Docker** para padronizar ambientes e **Nginx** como proxy reverso para gerenciar o tráfego.

**Qualidade Interna:** Adoção de **TDD** (desenvolvimento orientado a testes) para criar códigos mais simples e seguros.

**Componentes de Produção:** Inclusão de **Load Balancers** (distribuição de carga), **Caches** (Redis para velocidade) e **Filas de Mensageria** (processamento em segundo plano).

