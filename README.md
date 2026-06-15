O App Jogo da Velha é uma aplicação desenvolvida em .NET MAUI que permite a realização de partidas do tradicional jogo da velha entre dois jogadores em um único dispositivo. A interface é composta por um tabuleiro interativo, onde cada posição é representada por um botão que pode receber os símbolos X ou O durante a partida.

# Funcionamento

O jogo ocorre em uma única tela, contendo os nove espaços do tabuleiro organizados em uma estrutura de grade (Grid). Os jogadores realizam suas jogadas alternadamente, clicando nos botões correspondentes às posições desejadas.

Sempre que uma jogada é realizada, o evento de clique do botão é acionado e tratado pelo método responsável pela lógica principal do jogo. Esse método executa diversas ações, como:

Registrar a jogada realizada;
Exibir o símbolo do jogador da vez na posição escolhida;
Impedir que a mesma posição seja utilizada novamente;
Atualizar a estrutura de dados que representa o estado atual do tabuleiro;
Verificar se existe uma condição de vitória;
Alternar a vez entre os jogadores quando necessário.

Após cada jogada, o sistema analisa as combinações possíveis de vitória, verificando as linhas. Caso uma dessas condições seja satisfeita, a partida é encerrada e uma mensagem informa qual jogador venceu.



# Conceitos Aplicados

Durante o desenvolvimento deste projeto foram explorados os seguintes conteúdos:

Criação e manipulação de matrizes em C# para representar o estado do tabuleiro;
Implementação de algoritmos de verificação de vitória;
Utilização do padrão de separação entre interface gráfica (XAML) e lógica da aplicação (Code Behind);
Tratamento de eventos de interação do usuário através do evento Clicked;
Uso do componente Grid para organização dos elementos visuais da interface;
Manipulação dinâmica de propriedades dos componentes visuais, como IsVisible, IsEnabled e Text;
Controle de fluxo da aplicação para alternância de turnos e gerenciamento do estado do jogo.
