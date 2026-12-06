# Desejos
 
## Jogadores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Cadastrar um jogo de sua coleção a partir do nome e criar um jogo customizado quando não existir | **Must** | Uma das funções principais do app, grande parte das outras funções depende disso |
| Registrar uma partida jogada | **Must** | Sem o registro não existe histórico; é também uma das principais funções do aplicativo |
| Salvar partidas interrompidas, mesmo que nem todos os jogadores tenham cadastro, mantendo em sigilo as informações confidenciais | **Must** | Também é uma das principais funções do app, sendo um de seus diferenciais  |
| Abrir uma partida interrompida com as informações exatas do momento da interrupção, editá-la e finalizá-la para que entre no histórico | **Must** | Salvar uma partida não tem valor sem poder retomá-la; as duas funções formam um conjunto |
| Ver uma retrospectiva anual | **Should** | É uma função interessante e que pode gerar engajamento, mas só faz sentido depois de meses de uso |
 
## Avaliador
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Avaliar um jogo de sua própria coleção | **Must** | É a base das avaliações que os compradores consultam |
| Classificar um jogo de acordo com sua dificuldade, peso de sorte, estratégia e raciocínio lógico, podendo também escrever um comentário para a comunidade | **Must** | É a proposta central do app e a origem dos filtros do catálogo |
| Ver a própria biblioteca ranqueada pelos filtros escolhidos | **Should** | Está na descrição do sistema, mas o app funciona sem essa busca por filtros |
| Editar ou excluir uma avaliação já publicada | **Should** | Dá liberdade ao avaliador sobre o que é público, mas não impede o uso principal |
| Saber quantas pessoas acharam sua resenha útil | **Could** | Incentiva os usuários a avaliarem, mas é uma função social extra |
 
## Compradores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Ver na página do jogo a nota média, a quantidade de avaliações e as resenhas da comunidade antes de comprá-lo | **Must** | É o objetivo principal do comprador no app; sem isso ele não tem motivo de usar o app |
| Acessar o catálogo de jogos do app, com busca por nome | **Must** | Sem catálogo o comprador não encontra o jogo que quer avaliar |
| Realizar uma busca no catálogo através de filtros de dificuldade, fatores de sorte, estratégia e raciocínio lógico, podendo combinar filtros | **Should** | Ajuda a descobrir novos jogos, mas a função de busca por nome já soluciona o caso base |
| Montar uma lista de desejos com os jogos que pretende comprar | **Should** | Faz parte da descrição do sistema, mas não impede o uso principal se ficar para a segunda entrega |
| Ver o preço do jogo em lojas e comprá-lo dentro do app | **Won't** | A compra acontece fora do app; o aplicativo serve para resenhas e vender jogos está fora do escopo |
 
## Desenvolvedores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Receber requisitos claros e priorizados | **Must** | Sem isso, o time não sabe o que construir nem por onde começar |
| Importar a base de jogos, seja por API ou por um banco de dados já montado, em vez de cadastrar tudo à mão | **Must** | Montar a base manualmente é inviável por conta da quantidade de jogos; viabiliza o cadastro da coleção e o catálogo |
| Usar um framework capaz de buildar o app para iOS e Android | **Should** | Reduz pela metade o esforço de desenvolvimento e manutenção, mas o app poderia ser feito com dois códigos |
| Ter testes automatizados e integração contínua | **Should** | Diminui erros e retrabalho, mas não é percebido diretamente pelo usuário |
| Ter uma ferramenta de monitoramento de erros e travamentos em produção | **Could** | Útil depois do lançamento, mas não necessária para a primeira versão |
 
## Investidores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Que o app suporte o crescimento do número de usuários sem precisar refazer a infraestrutura | **Must** | Protege o app de mais investimentos caso ocorra um rápido crescimento |
| Ter um diferencial claro frente aos concorrentes | **Must** | Já existem vários apps de coleção e registro de partidas, sem diferencial o app não se sustenta e não haveria por que investir nele |
| Acompanhar métricas de crescimento e engajamento | **Should** | Necessário para decidir novos aportes, mas não para o app funcionar |
| Ter uma forma de monetizar o app, como benefícios exclusivos para assinantes | **Should** | Importante para o retorno, mas depende de uma licença comercial da fonte dos dados |
| Expandir o app para outros tipos de jogos | **Won't** | Fora do escopo; o foco é jogos de tabuleiro |
 
## Dono(s) do projeto
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Cumprir a LGPD (consentimento, exclusão de conta e cuidado com o nome e o e-mail dos convidados) | **Must** | Obrigação legal; o não cumprimento traz multas e risco ao projeto |
| Proteção para dados sensíveis dos usuários, como senhas e informações pessoais | **Must** | Um vazamento de dados de um usuário tem como consequência a perda de confiança no app por parte da comunidade e pode trazer sérios riscos legais |
| Que as avaliações, partidas e coleções fiquem no servidor do próprio app, separadas dos dados importados da fonte pública | **Should** | Se a fonte pública cortar o acesso, o app continua com os dados que são dele; mas no início o app depende da base importada de qualquer forma |
| Enviar notificações para trazer usuários de volta ao app (ex.: "você não registra uma partida há 30 dias") | **Could** | Ajuda na retenção, mas não é essencial |
| Ter uma versão web do app, além de iOS e Android | **Won't** | As plataformas já foram definidas como iOS e Android; uma versão web aumentaria o custo sem ser necessária agora |
 
 
## Time de análise
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Aprovar ou recusar jogos customizados para a base, sendo avisado automaticamente quando um jogo customizado for adicionado por muitos usuários | **Must** | Decisão já tomada no projeto; protege a qualidade da base de jogos |
| Moderar resenhas denunciadas como ofensivas ou spam | **Should** | Mantém a comunidade confiável, mas no início o volume de resenhas é pequeno |
| Coletar dados de uso anônimos (cadastros, partidas, resenhas, telas mais acessadas) | **Should** | Base para qualquer análise, mas o app é útil sem ela |
| Ter um painel com métricas (usuários ativos, jogos mais cadastrados, funções mais usadas) | **Should** | Orienta as próximas versões; depende da coleta de dados de uso |
| Fazer testes A/B com versões diferentes das telas | **Won't** | Exige muitos usuários e infraestrutura que o projeto ainda não tem |
 
## Editoras e publicadoras
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Que as informações dos seus jogos estejam corretas | **Must** | Afeta a confiança no catálogo |
| Que as edições nacionais apareçam separadas das estrangeiras | **Could** | Melhora a busca para o público brasileiro, mas não impede o funcionamento do app |
| Ver um resumo de como a comunidade percebe seus jogos | **Could** | O dado já existe nas avaliações; mostrar para editoras é um extra |
| Ter um perfil oficial para responder às resenhas | **Won't** | O app não terá funções para editoras nesta versão |
| Divulgar lançamentos dentro do app (destaque pago) | **Won't** | Fora do escopo e afeta a imparcialidade das resenhas |
 
## Produtores de jogos
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Ter o crédito correto como autor na página do jogo | **Must** | Questão de reconhecimento; normalmente já vem da fonte pública |
| Saber como os jogadores percebem o equilíbrio entre sorte, estratégia e lógica do seu jogo | **Could** | Informação valiosa para o designer, mas o app não é feito para ele |
| Comparar a duração real das partidas com a duração anunciada na caixa | **Could** | Possível a partir do registro de partidas, mas é um uso secundário dos dados |
| Cadastrar jogos independentes ou que não estão na base pública | **Could** | Já é atendido em parte pelo jogo customizado |
| Recrutar jogadores do app para testar protótipos (playtest) | **Won't** | Fora do escopo do catálogo |
 
## Lojas de jogos
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Que as resenhas sejam confiáveis (sem spam e sem avaliações falsas) | **Should** | Clientes bem informados compram com mais segurança; depende da moderação de resenhas |
| Registrar partidas jogadas na loja ou luderia com clientes que não têm conta (convite por link) | **Should** | Já está previsto no convite de jogadores sem conta |
| Ver quais jogos aparecem mais em listas de desejos (dado agregado e anônimo) | **Could** | Ajuda a loja a montar estoque, mas não beneficia o usuário do app |
| Ter um link do jogo direto para a página de compra da loja | **Won't** | A compra está fora do escopo do app |
| Divulgar eventos e campeonatos da loja no app | **Won't** | O app não terá funções de eventos nesta versão |
 
## Concorrentes
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Receber crédito por nome nas telas que usam os seus dados | **Must** | Requisito legal para o uso |
| Que os dados obtidos pela API não sejam modificados | **Must** | Exigência dos termos de uso; as avaliações do app ficam separadas dos dados importados |
| Que o app respeite o limite de requisições | **Must** | A fonte bloqueia quem faz requisições demais; sem cache a busca do app para de funcionar |
| Que o uso comercial (possíveis assinatura, anúncios) só aconteça com licença comercial | **Must** | Os termos proíbem uso comercial sem licença; afeta o modelo de receita desejado pelos investidores |
| Que coleções e partidas possam ser publicadas de volta na plataforma deles | **Could** | Concorrentes como o BG Stats já fazem isso; agrada usuários que usam as duas plataformas, mas não é necessário |
