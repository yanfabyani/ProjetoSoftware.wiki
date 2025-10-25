```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Inter, Segoe UI, Roboto, Helvetica, Arial",
    "primaryTextColor": "#111827",
    "secondaryTextColor": "#374151",
    "primaryColor": "#F3F4F6",
    "lineColor": "#6B7280",
    "actorBorder": "#374151",
    "noteBkgColor": "#FFFBEA",
    "noteTextColor": "#111827"
  }
}}%%
sequenceDiagram
    autonumber
    actor V as Voluntário (PF/PJ)
    participant UI as InterfaceSistema
    participant SC as ServicoCandidato
    participant SV as ServicoValidacao
    participant ST as ServicoToken
    participant SE as ServicoEmail
    participant SA as ServicoAfiliacao

    Note over V,SA: Fluxo Principal — Solicitação de Afiliação (baseado no diagrama de classes)

    %% ====== Acesso inicial e checagem de existência ======
    V->>UI: acessarPaginaAfiliação()
    UI-->>V: exibirFormularioInicial()

    V->>UI: informarEmailCPF(email, cpfOuCnpj)
    UI->>SC: buscarPorEmailOuCPF(email, cpfOuCnpj)
    alt Email/CPF já existe
        SC-->>UI: Candidato existente
        UI-->>V: exibirMensagemValidacao("Já existe cadastro")
    else Novo cadastro
        SC-->>UI: null
        UI-->>V: exibirFormularioIdentificacao()
    end

    %% ====== Identificação ======
    V->>UI: preencherFormularioIdentificacao(dadosIdent)
    UI->>SV: validarFormularioIdentificacao(dadosIdent)
    alt Identificação inválida
        SV-->>UI: erros
        UI-->>V: exibirErrosFormulario(erros)
    else OK
        SV-->>UI: ok
        UI->>SC: criarCandidato(c: Candidato)
        SC-->>UI: idCandidato
        %% ----- Variante PJ (CNPJ/ONG/Representante) -----
        opt Candidato é PJ (CNPJ)
            UI-->>V: solicitarCertidoesERepresentante()
            V->>UI: anexarCertidoesPJ(certidoes)
            V->>UI: informarRepresentante(dadosRep)
            UI->>SV: validarCertidoes(certidoes)
            UI->>SV: validarFormularioIdentificacao(dadosRep)
            alt PJ inválido
                SV-->>UI: erros
                UI-->>V: exibirErrosFormulario(erros)
            else PJ OK
                SV-->>UI: ok
                UI->>SC: atualizarCandidato(c/ certidões + representante)
                SC-->>UI: confirmação
            end
        end
        UI-->>V: exibirFormularioPerfil()
    end

    %% ====== Perfil ======
    V->>UI: preencherFormularioPerfil(habilidades, interesses)
    UI->>SV: validarFormularioPerfil(perfil)
    alt Perfil inválido
        SV-->>UI: erros
        UI-->>V: exibirErrosFormulario(erros)
    else OK
        SV-->>UI: ok
        UI->>SC: atualizarCandidato(perfil)
        SC-->>UI: confirmação
        %% Termo de compromisso
        UI->>ST: obterTermoCompromisso()
        ST-->>UI: TermoCompromisso
        UI-->>V: exibirTermoCompromisso(termo)
    end

    %% ====== Termo (aceite/recusa) ======
    alt Aceita Termo
        V->>UI: aceitarTermoCompromisso()
        UI->>ST: registrarAceite(idCandidato, true)
        ST-->>UI: confirmado

        %% Status inicial pós-termo
        UI->>SA: atualizarStatus(idCandidato, "Aguardando Validação")
        SA-->>UI: ok

        %% Envio de e-mail para validação (token)
        UI->>SE: enviarEmailValidacao(email)
        SE->>SE: gerarTokenValidacao()
        SE-->>UI: enviado
        UI-->>V: exibirMensagemValidacaoEmail()

        %% ====== Validação de e-mail por token ======
        Note over V,SE: Validação de e-mail (token)
        V->>UI: acessarLinkValidacao(token)
        UI->>SE: validarToken(token)
        alt Token válido
            SE-->>UI: valido
            UI->>SA: atualizarStatus(idCandidato, "Aguardando Aprovação")
            SA-->>UI: ok
            UI-->>V: exibirMensagemValidacao("E-mail validado")
        else Inválido/expirado
            SE-->>UI: invalido
            UI-->>V: exibirMensagemValidacao("Link inválido/expirado")
            opt Reenviar link
                V->>UI: solicitarReenvioToken()
                UI->>SE: enviarEmailValidacao(email)
                SE-->>UI: novo link enviado
                UI-->>V: exibirMensagemValidacao("Novo link enviado")
            end
        else Já utilizado
            SE-->>UI: utilizado
            UI-->>V: exibirMensagemValidacao("Link já utilizado")
        end

        %% ====== Certidões finais para aprovação ======
        Note over V,SV: Envio/validação de certidões para afiliação
        V->>UI: anexarCertidoesFinais(certidoes)
        UI->>SV: validarCertidoes(certidoes)
        alt Certidões OK
            SV-->>UI: ok
            UI->>SA: atualizarStatus(idCandidato, "ATIVO")
            SA-->>UI: ok
            UI-->>V: exibirMensagemValidacao("Status: ATIVO")
        else Pendências
            SV-->>UI: erros
            UI->>SA: atualizarStatus(idCandidato, "RECUSADO")
            SA-->>UI: ok
            UI-->>V: exibirErrosFormulario(erros)
            UI-->>V: exibirMensagemValidacao("Status: RECUSADO")
        end

    else Não aceita Termo
        V->>UI: rejeitarTermoCompromisso()
        UI->>ST: registrarAceite(idCandidato, false)
        ST-->>UI: confirmado
        UI->>SA: atualizarStatus(idCandidato, "BLOQUEADO")
        SA-->>UI: ok
        UI-->>V: exibirMensagemValidacao("Processo encerrado")
        UI-->>V: exibirTelaInicial()
    end

```