## Descrição do Processo de Modelagem

Durante o desenvolvimento do **aplicativo de comunicação para gamers**, a modelagem foi realizada com base em **padrões de análise**, **modificações necessárias** e nas **principais funcionalidades** identificadas a partir dos **casos de uso**. A seguir, explico como esses elementos foram aplicados para estruturar o sistema.

### Padrões de Análise Utilizados

Durante a modelagem, utilizamos alguns **padrões de análise** conhecidos para garantir a organização e funcionalidade do sistema.

#### Padrão MVC (Model-View-Controller)

O padrão **MVC** foi essencial para estruturar o sistema separando as responsabilidades em três camadas:

- **Model (Modelo):** A camada de dados e lógica de negócios, que inclui classes como **Jogador (Player)**, **Mensagem (Message)**, **Evento de Jogo (Game Event)** e **Perfil (Profile)**. Essas classes representam as entidades principais e contêm os métodos necessários para a lógica do sistema, como `enviarMensagem()`, `criarEvento()`, e `adicionarAmigo()`.
  
- **View (Visão):** A interface de usuário para interação. As telas de **login**, **dashboard**, **chat**, **eventos** e **perfil** representam a camada de visualização e foram projetadas em **Figma** como wireframes.

- **Controller (Controlador):** Os controladores conectam as interações da camada de visão com a lógica do modelo. Eles gerenciam ações como o envio de mensagens e a criação de eventos, controlando o fluxo de dados entre o modelo e a visualização.

#### Padrão Observer (Observador)

Usamos o padrão **Observer** para implementar a funcionalidade de **notificações**. Nesse padrão, as classes observadoras, como **Jogador**, são notificadas automaticamente quando uma ação relevante ocorre no sistema (por exemplo, quando uma nova mensagem ou um convite para evento é recebido). A classe **Notificação (Notification)** monitora mudanças nos estados de **Mensagens** ou **Eventos de Jogo**, informando os jogadores quando necessário.

#### Padrão Factory (Fábrica)

O padrão **Factory** foi utilizado para a criação de objetos como **Mensagem** e **Evento de Jogo**. Esse padrão facilita a criação de objetos sem expor a lógica de instanciamento diretamente ao usuário. Métodos como `criarMensagem()` e `criarEvento()` foram implementados para gerar novos objetos de suas respectivas classes.

---

### Modificações Realizadas

Durante a modelagem, várias modificações foram feitas para adequar o design às necessidades identificadas ao longo do processo.

#### Adição da Classe Notificação (Notification)

Inicialmente, não havíamos incluído um mecanismo eficaz para manter os jogadores informados sobre novas mensagens ou eventos. Com base na análise dos **casos de uso**, a classe **Notificação** foi adicionada para permitir que os jogadores recebessem alertas em tempo real. Essa classe foi integrada ao padrão **Observer**, permitindo que os jogadores fossem notificados automaticamente.

#### Ligação Entre Jogador e Mensagem (Remetente e Destinatário)

Originalmente, a classe **Mensagem** não estava conectada corretamente ao **Jogador**. Após a revisão, conectamos a classe **Mensagem** a dois jogadores (o **remetente** e o **destinatário**), garantindo que o sistema rastreie quem enviou e quem recebeu cada mensagem. Esse ajuste reflete melhor o fluxo real de mensagens no sistema.

#### Criação de Grupos de Chat (Chat Group)

Analisando os **casos de uso**, identificamos a necessidade de os jogadores poderem criar e participar de **grupos de chat**. Para isso, a classe **Grupo de Chat** foi criada e conectada às classes **Jogador** e **Mensagem**. Agora, um jogador pode participar de múltiplos grupos de chat, e o histórico de mensagens de cada grupo é registrado.

#### Classe Convite (Invite) para Gerenciar Participação em Eventos e Grupos

A função de convidar jogadores para **Eventos de Jogo** e **Grupos de Chat** foi implementada a partir das necessidades identificadas nos **casos de uso**. A classe **Convite** foi criada para rastrear esses convites e o status (aceito, recusado) de cada convite.

---

### Casos de Uso como Base para a Modelagem

Os **casos de uso** desempenharam um papel crucial na definição das funcionalidades do sistema. Aqui estão alguns dos principais casos de uso que influenciaram a modelagem:

#### Enviar e Receber Mensagens

- **Entidades envolvidas**: **Jogador**, **Mensagem**
- **Fluxo**: O jogador pode enviar uma mensagem a outro jogador. Isso levou à criação da relação entre **Jogador** e **Mensagem**, com métodos como `enviarMensagem()` e atributos como `conteúdo` e `data de envio`.

#### Criar e Participar de Eventos

- **Entidades envolvidas**: **Jogador**, **Evento de Jogo**, **Convite**
- **Fluxo**: O jogador pode criar eventos e convidar outros jogadores a participar. Com base nesse caso de uso, foi criada a classe **Convite** e conectada ao **Evento de Jogo**.

#### Gerenciar Lista de Amigos

- **Entidades envolvidas**: **Jogador**, **Amigos**
- **Fluxo**: O jogador pode adicionar e remover amigos, gerenciando sua lista de contatos. Isso resultou na criação da classe **Amigos** e do método `adicionarAmigo()` na classe **Jogador**.

#### Notificações em Tempo Real

- **Entidades envolvidas**: **Notificação**, **Jogador**
- **Fluxo**: O sistema deve notificar o jogador sobre novas mensagens, convites para eventos e outras interações importantes. Com base nesse caso de uso, foi implementado o padrão **Observer** e criada a classe **Notificação**.

---

### Resumo Final

- A modelagem foi guiada pelos padrões de análise como **MVC**, **Observer** e **Factory**, que ajudaram a estruturar o sistema de forma modular e reutilizável.
- Modificações foram realizadas para adicionar funcionalidades essenciais, como **notificações em tempo real** e **convites**.
- As principais funcionalidades foram identificadas com base nos **casos de uso**, que orientaram o design das classes e suas relações.

