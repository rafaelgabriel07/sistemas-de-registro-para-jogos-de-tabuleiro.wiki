## Modelagem dos Principais Casos de Uso (BPMN)

Para detalhar o comportamento dos dois maiores casos de uso do **Sistema de Registro para Jogos de Tabuleiro**, os fluxos abaixo foram modelados.

### 1. Salvar e Retomar Partida em Andamento

Este fluxo modela o ciclo completo de registro de uma partida interrompida, desde a seleção do jogo (para carregamento dos componentes específicos) e definição do estado geral da mesa até o convite de amigos com conta no aplicativo e convidados sem conta (via link). O diagrama evidencia o registro simultâneo de cartas e recursos com opção de sigilo individual, a espera pela retomada da sessão, o envio de informações sigilosas por e-mail aos convidados e o registro final no histórico dos usuários.(Caso não seja possível visualizar pelas imagens abaixo, o PNG está no repositório deste projeto)

<img width="3080" height="990" alt="diagram" src="https://github.com/user-attachments/assets/8556f2bc-64c1-4ae4-bd81-975569ee7dd7" />

<img width="1478" height="861" alt="image" src="https://github.com/user-attachments/assets/f48db92f-d73e-4546-8a63-fca0168f6e14" />
<img width="1196" height="870" alt="image" src="https://github.com/user-attachments/assets/3cb36ae3-ec43-4ee8-97d1-5013cb439aec" />


### 2. Explorar Catálogo, Avaliar Jogos e Realizar Curadoria

Este fluxo detalha a jornada de busca no catálogo com **filtros combináveis** (categoria, dificuldade e pesos de sorte, estratégia e raciocínio lógico), a visualização da página de avaliações do título, a inserção na lista de desejos ou na coleção pessoal e a publicação de **notas e resenhas** pela comunidade. Também contempla o caminho alternativo de **cadastro de jogos customizados** e o processo de **curadoria pelo Administrador** para aprovação de novos títulos na base pública.

![Fluxograma BPMN - Catálogo, Avaliação e Curadoria](LINK_DO_SEU_PNG_2)

```mermaid
flowchart LR
    ini(("Desejo de salvar partida"))
    selJogo("👤 Selecionar jogo")
    regMesa("👤 Registrar informações gerais da mesa")
    gwTipos{"◯<br>Tipos de participantes?"}
    addUsu("👤 Adicionar usuários pelo nome de usuário")
    gerLink("👤 Gerar link de convite")
    envLink(("✉️ Enviar link ao convidado"))
    regCri("👤 Registrar pontuação, cartas e recursos")
    sigCri("👤 Marcar informações como sigilosas")
    visApp("👤 Visualizar informações no app")
    atuAnd("👤 Atualizar andamento da partida")
    gwConc{"✕<br>Partida concluída?"}
    encPart("👤 Encerrar partida e informar resultado")
    convApp(("✉ Convite recebido no app"))
    regPar("👤 Registrar pontuação, cartas e recursos")
    sigPar("👤 Marcar informações como sigilosas")
    carEst("⚙️ Carregar estrutura do jogo")
    notApp(("✉️ Notificar usuário no app"))
    recDados(("✉ Dados do convidado recebidos"))
    gwInclJoin{"◯"}
    gwPar1{"＋"}
    gwJoin1{"＋"}
    salvar("⚙️ Salvar partida na lista de em andamento")
    gwEvt{"⬠<br>Aguardar evento"}
    timer(("⏱️ Tempo limite atingido"))
    fimArq((("Partida arquivada sem conclusão")))
    solRet(("✉ Solicitação de retomada recebida"))
    gwPar2{"＋"}
    libApp("⚙️ Liberar visualização no aplicativo")
    envSig(("✉️ Enviar dados sigilosos por e-mail"))
    gwJoin2{"＋"}
    remLista("⚙️ Remover da lista de em andamento")
    regHist("⚙️ Registrar partida no histórico")
    fimEnc((("Partida encerrada e registrada")))

    iniConv(("✉ Link de convite recebido"))
    aceLink("👤 Acessar link de partida")
    infDados("👤 Informar nome e e-mail")
    envCad(("✉️ Enviar cadastro de convidado"))
    regConv("👤 Registrar pontuação, cartas e recursos")
    sigConv("👤 Marcar informações como sigilosas")
    envEst(("✉️ Enviar estado do convidado"))
    recEmail(("✉ E-mail com dados recebido"))
    conEmail("👤 Consultar informações por e-mail")
    fimConv((("Fim da interação do convidado")))

    %% Fluxos de sequência - pool do sistema
    ini --> selJogo --> carEst --> regMesa --> gwTipos
    gwTipos -->|Há usuários com conta| addUsu --> notApp --> gwInclJoin
    gwTipos -->|Há convidados sem conta| gerLink --> envLink --> recDados --> gwInclJoin
    gwInclJoin --> gwPar1
    gwPar1 --> regCri --> sigCri --> gwJoin1
    gwPar1 --> convApp --> regPar --> sigPar --> gwJoin1
    gwJoin1 --> salvar --> gwEvt
    gwEvt --> timer --> fimArq
    gwEvt --> solRet --> gwPar2
    gwPar2 --> libApp --> visApp --> gwJoin2
    gwPar2 --> envSig --> gwJoin2
    gwJoin2 --> atuAnd --> gwConc
    gwConc -->|"Não (pausar novamente)"| salvar
    gwConc -->|"Sim (encerrar)"| encPart --> remLista --> regHist --> fimEnc

    %% Fluxos de sequência - pool do convidado
    iniConv --> aceLink --> infDados --> envCad --> regConv --> sigConv --> envEst --> recEmail --> conEmail --> fimConv

    %% Fluxos de mensagem
    envLink -. Link de convite .-> iniConv
    envCad -. Nome e e-mail .-> recDados
    envEst -. Estado do convidado .-> salvar
    envSig -. Dados sigilosos por e-mail .-> recEmail

    classDef criador fill:#dbeafe,stroke:#1e3a8a,stroke-width:2px,color:#000
    classDef participante fill:#dcfce7,stroke:#166534,stroke-width:2px,color:#000
    classDef sistema fill:#f3f4f6,stroke:#374151,stroke-width:2px,color:#000
    classDef convidado fill:#fef3c7,stroke:#92400e,stroke-width:2px,color:#000
    classDef fim stroke-width:5px
    class ini,selJogo,regMesa,gwTipos,addUsu,gerLink,envLink,regCri,sigCri,visApp,atuAnd,gwConc,encPart criador
    class convApp,regPar,sigPar participante
    class carEst,notApp,recDados,gwInclJoin,gwPar1,gwJoin1,salvar,gwEvt,timer,fimArq,solRet,gwPar2,libApp,envSig,gwJoin2,remLista,regHist,fimEnc sistema
    class iniConv,aceLink,infDados,envCad,regConv,sigConv,envEst,recEmail,conEmail,fimConv convidado
    class fimArq,fimEnc,fimConv fim
```