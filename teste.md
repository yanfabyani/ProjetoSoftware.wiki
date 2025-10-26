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
