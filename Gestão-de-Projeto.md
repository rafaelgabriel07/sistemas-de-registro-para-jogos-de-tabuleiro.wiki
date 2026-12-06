## 1. Descrição do Escopo
 
O projeto entrega a primeira versão de um aplicativo que ajuda jogadores de jogos de tabuleiro a organizar a própria coleção, trocar opiniões sobre os jogos e registrar as partidas que jogam. O uso do aplicativo exige uma conta. A única exceção é a participação de convidados em partidas.
 
O usuário busca jogos numa base inicial importada de uma fonte pública e pode adicioná-los à coleção ou removê-los dela. Quando um jogo não está na base, o usuário pode cadastrá-lo como jogo customizado. O sistema conta quantos usuários cadastraram cada jogo customizado e mostra ao administrador uma lista de candidatos, ordenada por essa quantidade. O administrador decide se cada jogo entra na base.
 
O catálogo lista os jogos da base com nome, imagem, nota média e as categorias às quais o jogo pertence. As categorias dos jogos importados vêm da fonte pública, e as de um jogo customizado são indicadas por quem o cadastra. O catálogo permite buscar um jogo pelo nome e filtrar por categoria, por dificuldade e pelo peso de sorte, estratégia e raciocínio lógico. Os filtros de dificuldade e de sorte, estratégia e raciocínio lógico usam a média das classificações dos avaliadores, e dá para combinar mais de um filtro. A página de cada jogo mostra a nota média, a quantidade de avaliações, as categorias e a lista de avaliações com autor, nota, texto e data.
 
Para cada jogo da coleção, o usuário dá uma nota de 1 a 5, que pode ser alterada depois. Ele também classifica de 1 a 5 a dificuldade e o peso de sorte, estratégia e raciocínio lógico, e pode escrever um comentário de até 1000 caracteres, visível para a comunidade. O usuário pode ainda ordenar a coleção por esses critérios e manter uma lista de desejos.
 
O usuário pode registrar uma partida já jogada, informando o jogo, a data, a duração (digitada ou cronometrada pelo app) e os participantes. Também pode criar uma partida para salvar e retomar depois. Na partida salva, o criador registra as informações gerais da mesa, e cada jogador registra as próprias informações, como pontuação, cartas e recursos. Um jogador pode marcar uma informação como sigilosa para que só ele a veja. Os participantes podem ser usuários do app, adicionados pelo nome de usuário, ou convidados sem conta. O convidado participa por um link, onde informa nome e e-mail. Ao retomar a partida, o criador e os usuários veem as próprias informações no app, e os convidados as recebem por e-mail. As partidas salvas ficam numa lista de partidas em andamento até serem encerradas.
 
O histórico mostra os jogos jogados, as partidas com o resultado de cada uma e o tempo jogado em cada jogo. Cada partida entra no histórico de quem a criou e dos participantes que têm conta. A partir desses registros acumulados, o sistema compila e gera retrospectivas anuais personalizadas com estatísticas visuais de tempo jogado e preferências de jogos do usuário.
 
Além do produto, o projeto inclui a importação inicial da base de jogos, a verificação das funções, a publicação do aplicativo e um guia de uso. Inclui também o trabalho de gestão: registrar o acordo de escopo, acompanhar as mudanças e obter a aceitação.
 
## 2. EAP
 
**Sistema de Registro para Jogos de Tabuleiro**
 
- **1 Produto**
  - **1.1 Infraestrutura**
    - 1.1.1 Preparar servidor
    - 1.1.2 Preparar banco de dados
    - 1.1.3 Configurar serviço de e-mail
    - 1.1.4 Configurar projeto do aplicativo
  - **1.2 Usuário**
    - 1.2.1 Desenvolver cadastro e login
    - 1.2.2 Desenvolver coleção
    - 1.2.3 Desenvolver ordenação da coleção
    - 1.2.4 Desenvolver lista de desejos
  - **1.3 Jogos**
    - 1.3.1 Desenvolver catálogo e busca
    - 1.3.2 Desenvolver página do jogo
    - 1.3.3 Desenvolver filtros
    - 1.3.4 Desenvolver avaliações
    - 1.3.5 Desenvolver cadastro de jogo customizado
    - 1.3.6 Desenvolver curadoria da base
  - **1.4 Partidas e histórico**
    - 1.4.1 Desenvolver registro de partida jogada
    - 1.4.2 Desenvolver partida salva e retomada
    - 1.4.3 Desenvolver convite por link
    - 1.4.4 Desenvolver envio de informações por e-mail
    - 1.4.5 Desenvolver histórico
- **2 Preparação**
  - 2.1 Importar base inicial de jogos
  - 2.2 Publicar o aplicativo
  - 2.3 Escrever guia de uso
- **3 Verificação**
  - 3.1 Testar conta
  - 3.2 Testar coleção e lista de desejos
  - 3.3 Testar jogo customizado e curadoria
  - 3.4 Testar catálogo, página e filtros
  - 3.5 Testar avaliações
  - 3.6 Testar partidas
  - 3.7 Testar histórico
  - 3.8 Executar teste integrado
- **4 Gestão**
  - 4.1 Definir escopo e plano
  - 4.2 Acompanhar e controlar mudanças
  - 4.3 Obter aceitação e encerrar
 
## 3. Diagrama de Redes
 
### 3.1 Tabela
 
| Cód. | Pacote de Trabalho da EAP | Duração | Predecessoras | PDI (ES) | PDT (EF) | UDI (LS) | UDT (LF) | Folga Total (FT) | Caminho Crítico? |
|:---:|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **A** | Escopo e Arquitetura Inicial | 3d | — | 1 | 3 | 1 | 3 | 0 | SIM |
| **B** | Infraestrutura, Servidor e BD | 3d | A | 4 | 6 | 4 | 6 | 0 | SIM |
| **C** | Carga do Catálogo Inicial | 2d | B | 7 | 8 | 16 | 17 | 9 | Não |
| **D** | Módulo de Usuário e Coleção | 5d | B | 7 | 11 | 7 | 11 | 0 | SIM |
| **E** | Catálogo, Filtros e Avaliações | 6d | C, D | 12 | 17 | 18 | 23 | 6 | Não |
| **F** | Partidas em Andamento e Sigilo | 8d | D | 12 | 19 | 12 | 19 | 0 | SIM |
| **G** | Histórico e Retrospectiva Anual | 4d | F | 20 | 23 | 20 | 23 | 0 | SIM |
| **H** | Testes Integrados e Homologação | 4d | E, G | 24 | 27 | 24 | 27 | 0 | SIM |
| **I** | Guia de Uso e Documentação | 3d | E | 18 | 20 | 25 | 27 | 7 | Não |
| **J** | Deploy e Publicação nas Lojas | 2d | H, I | 28 | 29 | 28 | 29 | 0 | SIM |
| **K** | Encerramento do Projeto e Aceite | 1d | J | 30 | 30 | 30 | 30 | 0 | SIM |
 
### 3.2 Diagrama
 
Em vermelho, as atividades do caminho crítico; em azul, as atividades com folga. As setas grossas marcam o caminho crítico.
 
```mermaid
flowchart LR
    A["<b>A: Escopo e Arq.</b><br>Dur: 3d | FT: 0<br>PDI: 1 | PDT: 3<br>UDI: 1 | UDT: 3"]
    B["<b>B: Infra e BD</b><br>Dur: 3d | FT: 0<br>PDI: 4 | PDT: 6<br>UDI: 4 | UDT: 6"]
    C["<b>C: Carga Catálogo</b><br>Dur: 2d | FT: 9<br>PDI: 7 | PDT: 8<br>UDI: 16 | UDT: 17"]
    D["<b>D: Mód. Usuário</b><br>Dur: 5d | FT: 0<br>PDI: 7 | PDT: 11<br>UDI: 7 | UDT: 11"]
    E["<b>E: Catálogo/Avaliações</b><br>Dur: 6d | FT: 6<br>PDI: 12 | PDT: 17<br>UDI: 18 | UDT: 23"]
    F["<b>F: Partidas e Sigilo</b><br>Dur: 8d | FT: 0<br>PDI: 12 | PDT: 19<br>UDI: 12 | UDT: 19"]
    G["<b>G: Histórico e Wrapped</b><br>Dur: 4d | FT: 0<br>PDI: 20 | PDT: 23<br>UDI: 20 | UDT: 23"]
    H["<b>H: Teste Integrado</b><br>Dur: 4d | FT: 0<br>PDI: 24 | PDT: 27<br>UDI: 24 | UDT: 27"]
    I["<b>I: Guia de Uso</b><br>Dur: 3d | FT: 7<br>PDI: 18 | PDT: 20<br>UDI: 25 | UDT: 27"]
    J["<b>J: Deploy e Publicação</b><br>Dur: 2d | FT: 0<br>PDI: 28 | PDT: 29<br>UDI: 28 | UDT: 29"]
    K["<b>K: Encerramento</b><br>Dur: 1d | FT: 0<br>PDI: 30 | PDT: 30<br>UDI: 30 | UDT: 30"]
 
    A ==> B
    B --> C
    B ==> D
    C --> E
    D --> E
    D ==> F
    F ==> G
    E --> H
    G ==> H
    E --> I
    H ==> J
    I --> J
    J ==> K
 
    classDef critico fill:#fde2e2,stroke:#c0392b,color:#000
    classDef folga fill:#e3effb,stroke:#4a7fc1,color:#000
    class A,B,D,F,G,H,J,K critico
    class C,E,I folga
```
 
## 4. Cronograma (Linha de Base)
 
### 4.1 Tabela do cronograma
 
| Cód. | Atividade | Duração | Predecessoras | Início | Término | Folga | Crítica? |
|:---:|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **A** | Escopo e Arquitetura Inicial | 3d | — | X | X + 2 | 0 | SIM |
| **B** | Infraestrutura, Servidor e BD | 3d | A | X + 3 | X + 5 | 0 | SIM |
| **C** | Carga do Catálogo Inicial | 2d | B | X + 6 | X + 7 | 9 | Não |
| **D** | Módulo de Usuário e Coleção | 5d | B | X + 6 | X + 10 | 0 | SIM |
| **E** | Catálogo, Filtros e Avaliações | 6d | C, D | X + 11 | X + 16 | 6 | Não |
| **F** | Partidas em Andamento e Sigilo | 8d | D | X + 11 | X + 18 | 0 | SIM |
| **G** | Histórico e Retrospectiva Anual | 4d | F | X + 19 | X + 22 | 0 | SIM |
| **H** | Testes Integrados e Homologação | 4d | E, G | X + 23 | X + 26 | 0 | SIM |
| **I** | Guia de Uso e Documentação | 3d | E | X + 17 | X + 19 | 7 | Não |
| **J** | Deploy e Publicação nas Lojas | 2d | H, I | X + 27 | X + 28 | 0 | SIM |
| **K** | Encerramento do Projeto e Aceite | 1d | J | X + 29 | X + 29 | 0 | SIM |
| **Apoio** | Acompanhamento de Gestão (LOE) | 30d | — | X | X + 29 | — | — |
 
### 4.2 Gráfico de Gantt
 
Dias úteis a partir do início do projeto (o dia 1 corresponde ao dia X). Em vermelho, as atividades do caminho crítico.
 
```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %e
    todayMarker off
 
    section Atividades
    A Escopo e Arquitetura Inicial       :crit, a, 2026-01-01, 3d
    B Infraestrutura, Servidor e BD      :crit, b, after a, 3d
    C Carga do Catálogo Inicial          :c, after b, 2d
    D Módulo de Usuário e Coleção        :crit, d, after b, 5d
    E Catálogo, Filtros e Avaliações     :e, after c d, 6d
    F Partidas em Andamento e Sigilo     :crit, f, after d, 8d
    G Histórico e Retrospectiva Anual    :crit, g, after f, 4d
    H Testes Integrados e Homologação    :crit, h, after e g, 4d
    I Guia de Uso e Documentação         :i, after e, 3d
    J Deploy e Publicação nas Lojas      :crit, j, after h i, 2d
    K Encerramento do Projeto e Aceite   :crit, k, after j, 1d
 
    section Gestão
    Apoio Acompanhamento de Gestão (LOE) :done, loe, 2026-01-01, 30d
    Término (X + 29)                     :milestone, fim, after k, 0d
```
 
### 4.3 Marcos
 
| Marco | Atividade | Dia |
|---|---|:---:|
| **Escopo e arquitetura aprovados** | Término de A | X + 2 |
| **Infraestrutura pronta** | Término de B | X + 5 |
| **Funcionalidades concluídas** | Término de G | X + 22 |
| **Testes e homologação concluídos** | Término de H | X + 26 |
| **Aplicativo publicado** | Término de J | X + 28 |
| **Projeto encerrado e aceito** | Término de K | X + 29 |
 
## 5. Recursos necessários
 
Para viabilizar o desenvolvimento do aplicativo móvel, os recursos são divididos em **Humanos (Equipe)** e **Materiais/Tecnológicos (Infraestrutura e Ferramentas)**:
 
### 5.1 Recursos humanos
 
- **Gerente de Projetos / Analista (GP):** Responsável pela condução do escopo, alinhamento com stakeholders, homologação final, validações de qualidade e formalização de aceite.
- **Desenvolvedor(a) Backend / Cloud (DEV-BACK):** Responsável por infraestrutura em nuvem, modelagem e queries de banco de dados, APIs REST/GraphQL, regras de autenticação e microsserviço de e-mails/links de convidados.
- **Desenvolvedor(a) Mobile / Frontend (DEV-MOB):** Responsável pela implementação das telas e navegação do app, regras de interface de partidas, componentes de sigilo/mãos de cartas e geração visual das retrospectivas.
- **Designer de Produto / UX & Documentador(a) (UX/DOC):** Responsável por fluxos de experiência do usuário, identidade visual dos cartões de retrospectiva, higienização dos dados do catálogo inicial e elaboração do guia de uso/telas de ajuda.
 
### 5.2 Recursos tecnológicos e materiais
 
- **Ambiente de Nuvem / Servidor (Cloud):** Instâncias de banco de dados relacional/NoSQL, backend serverless/API e storage.
- **Serviço de Mensageria / E-mail Transacional:** API para disparo de e-mails contendo links para convidados e cartas secretas (ex: SendGrid, Resend ou Amazon SES).
- **Contas de Desenvolvedor das Lojas:** Acesso ao Google Play Console e Apple Developer Program para deploy e publicação.
- **Dispositivos Móveis de Teste:** Aparelhos físicos (Android e iOS) para validação de sessões multiusuário simultâneas e testes de sincronização em tempo real.
 
### 5.3 Recursos por atividade
 
| Cód. | Atividade (Pacote EAP) | Dur. | Recursos Humanos Alocados | Recursos Tecnológicos / Materiais | Justificativa do Recurso |
|:---:|---|:---:|---|---|---|
| **A** | Escopo e Arquitetura Inicial | 3d | GP (100%)<br>DEV-BACK (50%)<br>DEV-MOB (50%) | Ferramenta de modelagem e documentação (Docs / Figma / Miro) | O GP detalha o escopo e EAP enquanto os líderes técnicos desenham a arquitetura do software e definem os padrões de dados. |
| **B** | Infraestrutura, Servidor e BD | 3d | DEV-BACK (100%) | Ambiente Cloud (AWS/GCP/Supabase)<br>Banco de dados gerenciado<br>API de e-mail transacional | Necessário para provisionar o banco de dados, pipelines de CI/CD e preparar as rotas de mensageria de convidados. |
| **C** | Carga do Catálogo Inicial | 2d | DEV-BACK (50%)<br>UX/DOC (50%) | Scripts de migração/raspagem<br>Base de dados pública de board games | O designer seleciona e padroniza os metadados dos jogos mais populares e o backend executa os scripts de população da base. |
| **D** | Módulo de Usuário e Coleção | 5d | DEV-MOB (100%)<br>DEV-BACK (100%) | SDKs de autenticação mobile<br>Repositório Git | Implementação conjunta do cadastro, login, tela da coleção pessoal, filtros de dinâmica e lista de desejos (wishlist). |
| **E** | Catálogo, Filtros e Avaliações | 6d | DEV-MOB (100%)<br>DEV-BACK (50%)<br>UX/DOC (50%) | Componentes de interface de notas e resenhas | O frontend cria as páginas de busca e resenhas comunitárias com apoio do backend e com curadoria visual do designer. |
| **F** | Partidas em Andamento e Sigilo | 8d | DEV-MOB (100%)<br>DEV-BACK (100%) | 2+ Dispositivos móveis para teste de sincronia<br>WebSockets / Sockets em tempo real | É o módulo central do projeto: exige sincronização de mesa entre jogadores e telas seguras para mãos/cartas ocultas. |
| **G** | Histórico e Retrospectiva Anual | 4d | DEV-MOB (100%)<br>DEV-BACK (50%)<br>UX/DOC (50%) | Biblioteca de gráficos e renderização de imagens exportáveis | O backend consolida métricas de horas jogadas; o frontend e UX constroem os cartões compartilháveis no estilo Wrapped. |
| **H** | Testes Integrados e Homologação | 4d | GP (50%)<br>DEV-MOB (50%)<br>DEV-BACK (50%) | Dispositivos físicos Android/iOS<br>Planilha/Ferramenta de rastreio de bugs | Verificação ponta a ponta dos fluxos de jogo, persistência de dados em partidas interrompidas e correção imediata de falhas. |
| **I** | Guia de Uso e Documentação | 3d | UX/DOC (100%)<br>GP (30%) | Ferramenta de diagramação e gravação de telas | Elaboração do manual do usuário, tutoriais ilustrados de como salvar/retomar partidas e documentação técnica de entrega. |
| **J** | Deploy e Publicação nas Lojas | 2d | DEV-BACK (50%)<br>DEV-MOB (50%)<br>GP (50%) | Contas de Desenvolvedor (Google Play e Apple)<br>Certificados digitais de assinatura | Geração dos pacotes de release (.apk/.aab e .ipa), preenchimento dos metadados nas lojas e submissão para revisão. |
| **K** | Encerramento do Projeto e Aceite | 1d | GP (100%) | Ata de encerramento e termo de aceite formal | Condução do fechamento administrativo, avaliação dos resultados perante o escopo e arquivamento dos artefatos. |
 
## 6. BAC do Projeto
 
| Cód. | Atividade (Pacote EAP) | Duração | Recursos Humanos (Dias × Taxa Diária) | Custos Diretos / Materiais (R$) | BAC da Atividade (R$) |
|:---:|---|:---:|---|---:|---:|
| **A** | Escopo e Arquitetura Inicial | 3d | 3d GP (R$ 2.400)<br>1,5d DEV-BACK (R$ 1.050)<br>1,5d DEV-MOB (R$ 1.050) | R$ 0,00 | R$ 4.500,00 |
| **B** | Infraestrutura, Servidor e BD | 3d | 3d DEV-BACK (R$ 2.100) | R$ 600,00 (Cloud/BD) | R$ 2.700,00 |
| **C** | Carga do Catálogo Inicial | 2d | 1d DEV-BACK (R$ 700)<br>1d UX/DOC (R$ 500) | R$ 0,00 | R$ 1.200,00 |
| **D** | Módulo de Usuário e Coleção | 5d | 5d DEV-MOB (R$ 3.500)<br>5d DEV-BACK (R$ 3.500) | R$ 0,00 | R$ 7.000,00 |
| **E** | Catálogo, Filtros e Avaliações | 6d | 6d DEV-MOB (R$ 4.200)<br>3d DEV-BACK (R$ 2.100)<br>3d UX/DOC (R$ 1.500) | R$ 0,00 | R$ 7.800,00 |
| **F** | Partidas em Andamento e Sigilo | 8d | 8d DEV-MOB (R$ 5.600)<br>8d DEV-BACK (R$ 5.600) | R$ 0,00 | R$ 11.200,00 |
| **G** | Histórico e Retrospectiva Anual | 4d | 4d DEV-MOB (R$ 2.800)<br>2d DEV-BACK (R$ 1.400)<br>2d UX/DOC (R$ 1.000) | R$ 0,00 | R$ 5.200,00 |
| **H** | Testes Integrados e Homologação | 4d | 2d GP (R$ 1.600)<br>2d DEV-MOB (R$ 1.400)<br>2d DEV-BACK (R$ 1.400) | R$ 0,00 | R$ 4.400,00 |
| **I** | Guia de Uso e Documentação | 3d | 3d UX/DOC (R$ 1.500)<br>0,9d GP (R$ 720) | R$ 0,00 | R$ 2.220,00 |
| **J** | Deploy e Publicação nas Lojas | 2d | 1d DEV-BACK (R$ 700)<br>1d DEV-MOB (R$ 700)<br>1d GP (R$ 800) | R$ 400,00 (Lojas) | R$ 2.600,00 |
| **K** | Encerramento do Projeto e Aceite | 1d | 1d GP (R$ 800) | R$ 0,00 | R$ 800,00 |
| **Apoio** | Acompanhamento de Gestão (LOE) | 30d | Alocação contínua de GP (24h totais) | R$ 0,00 | R$ 2.400,00 |
| | **TOTAL BAC (Budget at Completion)** | **30d** | — | **R$ 1.000,00** | **R$ 52.020,00** |
