# Desejo das Partes Interessadas

## Jogadores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Cadastrar os jogos da coleção buscando pelo nome na base, sem precisar digitar todas as informações, e criar um jogo customizado quando ele não existir | **Must** | O catálogo da coleção é o núcleo do app; todas as outras funções dependem dele |
| Registrar uma partida com o jogo, a data, a duração (manual ou cronometrada) e os participantes, sejam eles usuários do app ou convidados sem conta | **Must** | Sem o registro não existem histórico, horas jogadas nem retrospectiva |
| Salvar o estado de uma partida interrompida (informações gerais da mesa e de cada jogador), podendo marcar informações como sigilosas | **Must** | É o principal diferencial do app frente aos concorrentes |
| Abrir uma partida salva com as informações exatas do momento da interrupção, editá-la e finalizá-la para que entre no histórico | **Must** | Salvar uma partida não tem valor sem poder retomá-la; as duas funções formam um conjunto |
| Ver uma retrospectiva anual (jogos mais jogados, horas e partidas no ano) | **Should** | Gera engajamento, mas depende do registro de partidas e só faz sentido depois de meses de uso |
 
## Avaliador
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Dar uma nota de 1 a 5 a um jogo da própria coleção, podendo alterá-la depois | **Must** | É a base das avaliações que os compradores consultam |
| Classificar de 1 a 5 a dificuldade e o peso de sorte, estratégia e raciocínio lógico de um jogo, e escrever um comentário de até 1000 caracteres visível para a comunidade | **Must** | É a proposta central do app e a origem dos filtros do catálogo |
| Ver a própria estante ranqueada pelas notas, pela dificuldade ou por um fator da dinâmica | **Should** | Está na descrição do sistema, mas o app funciona sem ela se as notas já estiverem registradas |
| Editar ou excluir uma resenha já publicada | **Should** | Dá controle ao avaliador sobre o que é público; não impede o uso principal |
| Saber quantas pessoas acharam sua resenha útil | **Could** | Incentiva boas resenhas, mas é uma função social extra |
 
## Compradores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Ver na página do jogo a nota média, a quantidade de avaliações e as resenhas da comunidade antes de comprá-lo | **Must** | É o motivo de o comprador usar o app; sem isso ele não tem objetivo no sistema |
| Acessar o catálogo de jogos do app, com busca por nome | **Must** | Sem catálogo o comprador não encontra o jogo que quer avaliar |
| Filtrar o catálogo por dificuldade e pelos fatores de sorte, estratégia e raciocínio lógico, combinando filtros | **Should** | Ajuda a descobrir jogos novos; a busca por nome já resolve o caso básico |
| Montar uma lista de desejos com os jogos que pretende comprar | **Should** | Faz parte da descrição do sistema, mas não impede o uso principal se ficar para a segunda entrega |
| Ver o preço do jogo em lojas e comprá-lo dentro do app | **Won't** | A compra acontece fora do app; vender jogos está fora do escopo |
 
## Desenvolvedores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Receber requisitos claros e priorizados (histórias com critérios de aceitação) | **Must** | Sem isso o time não sabe o que construir nem quando uma história está pronta |
| Importar a base de jogos de uma fonte pública com API documentada, em vez de cadastrar tudo à mão | **Must** | Viabiliza o cadastro da coleção e o catálogo; montar a base manualmente seria inviável |
| Usar um único código para iOS e Android (framework multiplataforma) | **Should** | Reduz pela metade o esforço de desenvolvimento e manutenção, mas o app poderia ser feito com dois códigos |
| Ter testes automatizados e integração contínua | **Should** | Diminui erros e retrabalho, mas não é percebido diretamente pelo usuário |
| Ter uma ferramenta de monitoramento de erros e travamentos em produção | **Could** | Útil depois do lançamento, mas não necessária para a primeira versão |
 
## Investidores
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Lançar rapidamente uma primeira versão (MVP) para validar o mercado | **Must** | Fator crítico de sucesso para o investidor: o risco cai quando o produto chega aos usuários cedo |
| Ter um diferencial claro frente aos concorrentes (salvar partidas interrompidas e o perfil sorte/estratégia/lógica) | **Must** | Já existem vários apps de coleção e registro de partidas; sem diferencial o app não se sustenta |
| Acompanhar métricas de crescimento e engajamento (usuários ativos, retenção) | **Should** | Necessário para decidir novos aportes, mas não para o app funcionar |
| Ter um modelo de receita (assinatura premium ou anúncios) | **Should** | Importante para o retorno, mas depende de uma licença comercial da fonte dos dados |
| Expandir o app para outros tipos de jogos (RPG, videogames, cartas colecionáveis) | **Won't** | Fora do escopo; o foco é jogos de tabuleiro |
 
## Dono(s) do projeto
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Exigir conta (cadastro e login) para usar o app, com exceção dos jogadores convidados para uma partida | **Must** | Coleção, avaliações e histórico são dados de cada usuário; sem conta não há como guardá-los |
| Aprovar ou recusar jogos customizados para a base, sendo avisado automaticamente quando um jogo customizado for adicionado por muitos usuários | **Must** | Decisão já tomada no projeto; protege a qualidade da base de jogos |
| Cumprir a LGPD (consentimento, exclusão de conta e cuidado com o nome e o e-mail dos convidados) | **Must** | Obrigação legal; o não cumprimento traz multas e risco ao projeto |
| Moderar resenhas denunciadas como ofensivas ou spam | **Should** | Mantém a comunidade confiável, mas no início o volume de resenhas é pequeno |
| Enviar notificações para trazer usuários de volta ao app (ex.: "você não registra uma partida há 30 dias") | **Could** | Ajuda na retenção, mas não é essencial |
 
## Time de análise
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Coletar dados de uso anônimos (cadastros, partidas, resenhas, telas mais acessadas) | **Should** | Base para qualquer análise, mas o app é útil sem ela |
| Ter um painel com métricas (usuários ativos, jogos mais cadastrados, funções mais usadas) | **Should** | Orienta as próximas versões; depende da coleta de dados de uso |
| Receber feedback dos usuários por um formulário dentro do app | **Could** | Útil, mas pode ser substituído pelas avaliações da loja de aplicativos |
| Exportar dados anonimizados para análises externas | **Could** | Interessante para estudos mais profundos, sem urgência |
| Fazer testes A/B com versões diferentes das telas | **Won't** | Exige muitos usuários e infraestrutura que o projeto ainda não tem |
 
## Editoras e publicadoras
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Que as informações dos seus jogos estejam corretas (nome, editora, número de jogadores, tempo de partida) | **Should** | Afeta a confiança no catálogo, mas os dados vêm da fonte pública e já costumam estar corretos |
| Que as edições nacionais apareçam separadas das estrangeiras (ex.: edição brasileira) | **Could** | Melhora a busca para o público brasileiro, sem ser essencial |
| Ver um resumo de como a comunidade percebe seus jogos | **Could** | O dado já existe nas avaliações; mostrar para editoras é um extra |
| Ter um perfil oficial para responder às resenhas | **Won't** | O app não terá funções para editoras nesta versão |
| Divulgar lançamentos dentro do app (destaque pago) | **Won't** | Fora do escopo e afeta a imparcialidade das resenhas |
 
## Produtores de jogos
 
| Desejo | MoSCoW | Justificativa |
|---|:---:|---|
| Ter o crédito correto como autor na página do jogo | **Should** | Questão de reconhecimento; normalmente já vem da fonte pública |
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
| Receber crédito por nome nas telas que usam os seus dados | **Must** | Exigência dos termos de uso da API do BoardGameGeek; sem isso o acesso aos dados pode ser cortado |
| Que os dados obtidos pela API não sejam modificados | **Must** | Exigência dos termos de uso; as avaliações do app ficam separadas dos dados importados |
| Que o app respeite o limite de requisições (guardar os dados em cache em vez de consultar a cada tela) | **Must** | A fonte bloqueia quem faz requisições demais; sem cache a busca do app para de funcionar |
| Que o uso comercial (assinatura, anúncios) só aconteça com licença comercial | **Must** | Os termos proíbem uso comercial sem licença; afeta o modelo de receita desejado pelos investidores |
| Que coleções e partidas possam ser publicadas de volta na plataforma deles | **Could** | Concorrentes como o BG Stats já fazem isso; agrada usuários que usam as duas plataformas, mas não é necessário |
