



***

UC002 - Solicita Afiliação

***

<img width="1280" height="793" alt="image" src="https://github.com/user-attachments/assets/505bfc08-8a91-4f8c-8550-1764c7ea691b" />

***

UC003 - Aprova Afiliação

***

<img width="1280" height="1079" alt="image" src="https://github.com/user-attachments/assets/ace77521-cf08-4701-a529-f1aef304dbfb" />


















```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Inter, Segoe UI, Roboto, Helvetica, Arial",
    "primaryColor": "#F8FAFC",
    "primaryTextColor": "#111111",
    "lineColor": "#000000",
    "actorBorder": "#000000",
    "noteBkgColor": "#F9FAFB",
    "noteTextColor": "#111111"
  }
}}%%
sequenceDiagram
    actor R as Representante
    participant UI as InterfaceSistema
    participant SC as ServicoCandidato
    participant SA as ServicoAfiliacao
    participant SP as ServicoPerfil
    participant SR as ServicoRecomendacao
    participant SL as ServicoLogin
    participant SN as ServicoNotificacao

    %% ====== SEÇÃO 1 ======
    Note over R, SN: FLUXO PRINCIPAL — APROVAR AFILIAÇAO

    R->>UI: acessarSistema()
    UI->>SC: findCandidatosByStatus("PENDENTE")
    SC-->>UI: lista de candidatos pendentes
    UI-->>R: exibirListaPendentes()

    R->>UI: selecionarCandidato(id)
    UI->>SC: getCandidato(id)
    SC-->>UI: dados do candidato
    UI->>SA: getAfiliacao(id)
    SA-->>UI: dados de afiliação
    UI->>SP: getPerfil(id)
    SP-->>UI: dados de perfil
    UI-->>R: exibirDetalhesCandidato()

    %% ====== SEÇÃO 2 ======
    Note over R, SN: ANALISE PARA APROVAÇAO OU RECUSA

    R->>UI: aprovarAfiliacao(id) / reprovarAfiliacao(id, motivo)
    Note right of SA: A ação do representante define o caminho do fluxo.

    %% --- Fluxo de aprovação ---
    Note over R, SN: Caso de aprovação
    UI->>SA: atualizarStatus(id, "APROVADO")
    SA-->>UI: confirmado
    UI->>SA: setDataAprovacao(id, now)
    SA-->>UI: confirmado

    UI->>SL: gerarContaAcesso(id)
    SL-->>UI: conta criada
    UI->>SN: enviarEmailCredenciais(id)
    SN-->>UI: confirmado

    Note over R, SN: Geração e envio de recomendações
    UI->>SR: gerarRecomendacoes(id, perfil)
    SR-->>UI: lista de recomendações
    UI->>SR: salvarRecomendacoes(id, recomendações)
    SR-->>UI: confirmado
    UI->>SN: enviarEmailAprovacao(id)
    SN-->>UI: confirmado

    UI-->>R: exibirMensagem("Afiliação aprovada com sucesso")

    %% --- Fluxo de reprovação ---
    Note over R, SN: Caso de reprovação
    UI->>SA: reprovarAfiliacao(id, motivo)
    SA-->>UI: confirmado
    UI->>SN: enviarEmailRejeicao(id, motivo)
    SN-->>UI: confirmado
    UI-->>R: exibirMensagem("Afiliação reprovada")

