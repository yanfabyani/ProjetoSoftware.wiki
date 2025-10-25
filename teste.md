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

    Note over V, SA: Fluxo principal de afiliação

    V->>UI: acessarPáginaAfiliação()
    UI->>SC: buscarPorEmailOuCPF(email, cpfOuCnpj)
    Note right of SC: Caso o e-mail/CPF já exista,<br>exibir mensagem de erro.
    SC-->>UI: candidato (encontrado ou não)
    UI-->>V: exibirFormulárioIdentificação()

    V->>UI: enviarFormulárioIdentificação()
    UI->>SV: validarFormulárioIdentificação()
    Note right of SV: Se inválido, exibir erros<br>Se válido, prosseguir
    SV-->>UI: resultado
    UI->>SC: criarCandidato()
    SC-->>UI: confirmado
    UI-->>V: exibirFormulárioPerfil()

    V->>UI: enviarFormulárioPerfil()
    UI->>SV: validarFormulárioPerfil()
    Note right of SV: Se válido, atualizar candidato
    SV-->>UI: confirmado
    UI->>SC: atualizarCandidato()
    SC-->>UI: confirmado

    UI->>ST: obterTermoCompromisso()
    ST-->>UI: termo
    UI-->>V: exibirTermoCompromisso()

    Note over V, ST: Se o voluntário aceitar o termo, o fluxo continua.<br>Se recusar, o processo é encerrado.
    V->>UI: aceitarTermoCompromisso()
    UI->>ST: registrarAceite(true)
    ST-->>UI: confirmado

    UI->>SA: atualizarStatus("Aguardando Validação")
    SA-->>UI: confirmado

    UI->>SE: enviarEmailValidacao()
    SE-->>UI: confirmado
    UI-->>V: "Confira seu e-mail para validar"

    Note over V, SA: Após a validação do e-mail, o status<br>é atualizado automaticamente para "Ativo"
