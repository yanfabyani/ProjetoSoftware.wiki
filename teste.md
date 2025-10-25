```mermaid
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
        UI-->>V: exibirFormIdentificação()
        V->>UI: enviarFormIdentificação()
        UI->>SV: validarFormIdentificação()
        alt inválido
            SV-->>UI: erros
            UI-->>V: mostrarErros()
        else válido
            UI->>SC: criarCandidato()
            SC-->>UI: ok
            UI-->>V: exibirFormPerfil()
        end
    end

    V->>UI: enviarFormPerfil()
    UI->>SV: validarFormPerfil()
    SV-->>UI: ok
    UI->>SC: atualizarCandidato()
    SC-->>UI: ok

    UI->>ST: obterTermoCompromisso()
    ST-->>UI: termo
    UI-->>V: exibirTermo()

    alt aceita termo
        V->>UI: aceitarTermo()
        UI->>ST: registrarAceite(true)
        ST-->>UI: ok
        UI->>SA: atualizarStatus("Aguardando Validação")
        SA-->>UI: ok
        UI->>SE: enviarEmailValidacao()
        SE-->>UI: enviado
        UI-->>V: "Confira seu e-mail para validar"
    else recusa
        V->>UI: rejeitarTermo()
        UI->>ST: registrarAceite(false)
        UI->>SA: atualizarStatus("Bloqueado")
        UI-->>V: "Processo encerrado"
    end

    Note over V, SA: Após validação do e-mail, o status é atualizado para "Ativo"

```