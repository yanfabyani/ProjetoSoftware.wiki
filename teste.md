```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Inter, Segoe UI, Roboto, Helvetica, Arial",
    "primaryColor": "#F8FAFC",          "primaryBorderColor": "#000000",
    "primaryTextColor": "#111111",
    "secondaryTextColor": "#333333",
    "lineColor": "#000000",
    "actorBkg": "#F8FAFC",              "actorBorder": "#000000", "actorTextColor": "#111111",
    "noteBkgColor": "#F3F4F6",          "noteTextColor": "#111111",
    "activationBorderColor": "#000000", "activationBkgColor": "#FFFFFF",
    "sequenceNumberColor": "#111111",   "signalColor": "#111111"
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
    alt Já existe
        SC-->>UI: candidato encontrado
        UI-->>V: mostrarMensagem("Cadastro já existente")
    else Novo cadastro
        SC-->>UI: null
        UI-->>V: exibirFormulárioIdentificação()
        V->>UI: enviarFormulárioIdentificação()
        UI->>SV: validarFormulárioIdentificação()
        alt inválido
            SV-->>UI: erros
            UI-->>V: mostrarErros()
        else válido
            UI->>SC: criarCandidato()
            SC-->>UI: confirmado
            UI-->>V: exibirFormulárioPerfil()
        end
    end

    V->>UI: enviarFormulárioPerfil()
    UI->>SV: validarFormulárioPerfil()
    SV-->>UI: confirmado
    UI->>SC: atualizarCandidato()
    SC-->>UI: confirmado

    UI->>ST: obterTermoCompromisso()
    ST-->>UI: termo
    UI-->>V: exibirTermoCompromisso()

    alt aceita termo
        V->>UI: aceitarTermoCompromisso()
        UI->>ST: registrarAceite(true)
        ST-->>UI: confirmado
        UI->>SA: atualizarStatus("Aguardando Validação")
        SA-->>UI: confirmado
        UI->>SE: enviarEmailValidacao()
        SE-->>UI: confirmado
        UI-->>V: "Confira seu e-mail para validar"
    else recusa termo
        V->>UI: rejeitarTermoCompromisso()
        UI->>ST: registrarAceite(false)
        ST-->>UI: confirmado
        UI->>SA: atualizarStatus("Bloqueado")
        SA-->>UI: confirmado
        UI-->>V: "Processo encerrado"
    end

    Note over V, SA: Após a validação do e-mail, o status é atualizado para "Ativo"

```