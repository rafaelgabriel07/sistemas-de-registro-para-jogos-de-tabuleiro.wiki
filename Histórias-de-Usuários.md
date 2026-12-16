## História 1: Registrar partida

| Campo | Descrição |
|---|---|
| **Quem** | Jogador |
| **O que** | Registrar uma partida com o jogo, a data, a duração e os participantes |
| **Por que** | Para acompanhar o quanto joga |
| **Conversação** | Indicar o jogo entre os jogos da coleção, a data e a duração, informada manualmente ou cronometrada pelo app. Os participantes podem ser usuários do app, adicionados pelo nome de usuário, ou convidados sem conta, adicionados pelo nome. A partida entra no histórico de quem a registrou e dos participantes que têm conta. |
| **Confirmação** | • É possível registrar uma partida informando jogo, data, duração e participantes<br>• Não é possível salvar a partida sem informar o jogo e a data<br>• É possível incluir um usuário do app pelo nome de usuário<br>• É possível incluir um convidado sem conta pelo nome<br>• A partida registrada aparece no histórico de quem a registrou e dos participantes que têm conta |

## História 2: Salvar partida interrompida

| Campo | Descrição |
|---|---|
| **Quem** | Jogador |
| **O que** | Salvar o estado de uma partida interrompida |
| **Por que** | Para retomar a partida futuramente |
| **Conversação** | O criador da partida indica o jogo, adiciona os jogadores (usuários do app pelo nome de usuário ou convidados sem conta) e registra as informações gerais da mesa, como o tabuleiro, com um campo de observações livre. Cada jogador registra as próprias informações, como pontuação, cartas na mão e recursos acumulados. Os usuários fazem isso pelo app. Os convidados usam um link gerado pelo app, onde informam nome e e-mail. O jogador pode marcar uma informação como sigilosa para que só ele a veja. Ao retomar a partida, os convidados recebem as próprias informações por e-mail. |
| **Confirmação** | • É possível salvar as informações gerais e as de cada jogador<br>• É possível salvar a partida com campos em branco, pois nem todo jogo possui cartas ou recursos<br>• Só o criador da partida edita as informações gerais<br>• O convidado consegue registrar nome, e-mail e as próprias informações pelo link, sem ter conta<br>• Uma informação marcada como sigilosa só aparece para o jogador que a registrou<br>• Ao retomar a partida, o convidado recebe por e-mail as próprias informações<br>• A partida salva aparece na lista de partidas em andamento com o nome do jogo e a data<br>• O sistema não precisa validar se o estado salvo respeita as regras do jogo |

## História 3: Abrir partida salva

| Campo | Descrição |
|---|---|
| **Quem** | Jogador |
| **O que** | Abrir uma partida salva |
| **Por que** | Para retornar à partida com as exatas informações de quando ela foi interrompida |
| **Conversação** | Escolher uma partida na lista de partidas em andamento, visualizar o estado de cada jogador, permitir editar e salvar novamente, e permitir finalizar a partida para que ela entre no histórico. |
| **Confirmação** | • É possível abrir uma partida salva e ver os dados de cada jogador iguais aos do momento em que foi salva<br>• É possível editar e salvar a partida novamente<br>• É possível finalizar a partida, que sai da lista de partidas em andamento e passa para o histórico de partidas |

## História 4: Visualizar avaliações

| Campo | Descrição |
|---|---|
| **Quem** | Comprador |
| **O que** | Visualizar as avaliações sobre um jogo |
| **Por que** | Para decidir se irá comprar ou não |
| **Conversação** | Exibir na página do jogo a nota média, a quantidade de avaliações e a lista de avaliações com autor, nota, texto e data, ordenadas das mais recentes para as mais antigas. |
| **Confirmação** | • É possível ver a nota média e a quantidade de avaliações de um jogo<br>• É possível ler cada avaliação com autor, nota, texto e data<br>• É exibida uma mensagem informando que o jogo ainda não foi avaliado quando não houver avaliações |

## História 5: Acessar o catálogo

| Campo | Descrição |
|---|---|
| **Quem** | Comprador |
| **O que** | Acessar o catálogo de jogos |
| **Por que** | Para descobrir possíveis novos jogos para comprar |
| **Conversação** | Listar os jogos cadastrados no aplicativo com nome, imagem e nota média, permitir buscar um jogo pelo nome e abrir a página do jogo ao selecioná-lo. |
| **Confirmação** | • É possível ver a lista de jogos com nome, imagem e nota média<br>• É possível buscar um jogo pelo nome<br>• É possível abrir a página de um jogo a partir do catálogo<br>• É exibida uma mensagem quando a busca não encontrar nenhum jogo |

## História 6: Filtrar estilos de jogos

| Campo | Descrição |
|---|---|
| **Quem** | Comprador |
| **O que** | Filtrar diferentes estilos de jogos |
| **Por que** | Para encontrar o que deseja em determinada categoria |
| **Conversação** | Permitir filtrar o catálogo por nível de dificuldade e pelos fatores de dinâmica, como sorte, estratégia e raciocínio lógico, usando as características informadas pelos avaliadores, podendo combinar mais de um filtro. |
| **Confirmação** | • É possível filtrar os jogos por dificuldade<br>• É possível filtrar os jogos por sorte, estratégia ou raciocínio lógico<br>• É possível combinar mais de um filtro ao mesmo tempo<br>• É exibida uma mensagem quando nenhum jogo atender aos filtros escolhidos |

## História 7: Dar notas aos jogos

| Campo | Descrição |
|---|---|
| **Quem** | Avaliador |
| **O que** | Dar notas aos jogos jogados |
| **Por que** | Para registrar sua opinião |
| **Conversação** | Indicar um jogo da própria coleção e atribuir uma nota de 1 a 5 estrelas, permitindo alterar a nota depois, com apenas uma nota por usuário em cada jogo. |
| **Confirmação** | • É possível dar uma nota de 1 a 5 a um jogo da própria coleção<br>• Não é possível dar nota a um jogo que não está na coleção<br>• É possível alterar a nota, que substitui a anterior<br>• Não é possível dar mais de uma nota ao mesmo jogo |

## História 8: Descrever características dos jogos

| Campo | Descrição |
|---|---|
| **Quem** | Avaliador |
| **O que** | Escrever sobre características dos jogos |
| **Por que** | Para descrever a experiência que o jogo oferece |
| **Conversação** | Indicar um jogo da própria coleção, classificar a dificuldade e o peso de sorte, estratégia e raciocínio lógico em uma escala de 1 a 5, e escrever um comentário livre de até 1000 caracteres que ficará visível para a comunidade. |
| **Confirmação** | • É possível classificar a dificuldade e os fatores de sorte, estratégia e raciocínio lógico de 1 a 5<br>• É possível escrever um comentário de até 1000 caracteres<br>• Não é possível salvar um comentário com mais de 1000 caracteres<br>• A avaliação passa a ser exibida para os outros usuários na página do jogo |