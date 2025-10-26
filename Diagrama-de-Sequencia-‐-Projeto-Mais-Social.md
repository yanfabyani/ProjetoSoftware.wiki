***

## Diagrama de sequencia - UC002 Solicitar Afiliação

***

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
    actor V as Voluntário
    participant UI as InterfaceSistema
    participant SC as ServicoCandidato
    participant SV as ServicoValidacao
    participant ST as ServicoToken
    participant SE as ServicoEmail
    participant SA as ServicoAfiliacao

    %% ====== SEÇÃO 1 ======
    Note over V, SA: FLUXO PRINCIPAL - SOLICITAÇAO DE AFILIAÇÃO

    V->>UI: acessarPáginaAfiliação()
    UI->>SC: buscarPorEmailOuCPF(email, cpfOuCnpj)
    Note right of SA: Se já existir candidato com este CPF ou e-mail,<br>mostrar mensagem “Cadastro já existente”.<br>Se não existir, prosseguir com o cadastro.
    SC-->>UI: retorno da busca
    UI-->>V: exibirFormulárioIdentificação()

    V->>UI: enviarFormulárioIdentificação()
    UI->>SV: validarFormulárioIdentificação()
    Note right of SA: Se houver erros, retornar lista de campos inválidos.<br>Se válido, seguir para criação do candidato.
    SV-->>UI: resultado da validação
    UI->>SC: criarCandidato()
    SC-->>UI: confirmado
    UI-->>V: exibirFormulárioPerfil()

    %% ====== SEÇÃO 2 ======
    Note over V, SA:  PREENCHIMENTO DO PERFIL

    V->>UI: enviarFormulárioPerfil()
    UI->>SV: validarFormulárioPerfil()
    Note right of SA: Caso o formulário seja inválido, mostrar erros.<br>Se confirmado, atualizar candidato com o perfil.
    SV-->>UI: confirmado
    UI->>SC: atualizarCandidato()
    SC-->>UI: confirmado

    %% ====== SEÇÃO 3 ======
    Note over V, SA:  TERMO DE COMPROMISSO

    UI->>ST: obterTermoCompromisso()
    ST-->>UI: termo
    UI-->>V: exibirTermoCompromisso()
    Note over V, SA: O voluntário deve aceitar ou recusar o termo de compromisso.

    V->>UI: aceitarTermoCompromisso()
    Note right of SA: Se o termo for aceito, o fluxo segue.<br>Se recusado, o processo é encerrado.
    UI->>ST: registrarAceite(true)
    ST-->>UI: confirmado

    %% ====== SEÇÃO 4 ======
    Note over V, SA:  VALIDAÇÃO E ATUALIZAÇÃO DE STATUS

    UI->>SA: atualizarStatus("Aguardando Validação")
    SA-->>UI: confirmado

    UI->>SE: enviarEmailValidacao()
    SE-->>UI: confirmado
    UI-->>V: "Confira seu e-mail para validar"
    Note right of SE: Um token é gerado e enviado ao e-mail do voluntário.<br>Após a validação, o status passa para “Ativo”.

    Note over V, SA:  STATUS FINAL: "ATIVO"

```
***

## Diagrama de sequencia - UC003 Aprovar Afiliação

***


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

