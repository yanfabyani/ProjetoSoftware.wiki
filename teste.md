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
    actor Usuario as Usuário (PF)
    actor ONG as ONG (Candidato PJ)
    participant UI as InterfaceSistema
    participant SV as ServicoValidacao
    participant SC as ServicoCandidato
    participant SE as ServicoEmail
    participant ST as ServicoToken
    participant SA as ServicoAfiliacao

    %% ===== CADASTRO PF =====
    rect rgba(255,251,234,0.6)
    Note over Usuario,UI: CADASTRO (PF)
    Usuario->>UI: exibirFormularioIdentificacao()
    UI-->>Usuario: formulário identificação
    Usuario->>UI: enviar(FormularioIdentificacao)
    UI->>SV: validarFormularioIdentificacao(f)
    SV-->>UI: ok | erros

    alt Identificação OK
        UI-->>Usuario: exibirFormularioPerfil()
        Usuario->>UI: enviar(FormularioPerfil)
        UI->>SV: validarFormularioPerfil(f)
        SV-->>UI: ok | erros

        alt Perfil OK
            UI->>SC: buscarPorEmailOuCPF(email, cpfOuCnpj)
            SC-->>UI: existente? (candidato | null)

            alt Já existe
                UI-->>Usuario: "E-mail/CPF já cadastrado"
            else Novo
                UI->>SC: criarCandidato(c: Candidato PF)
                SC-->>UI: idCandidato
                UI->>SE: enviarEmailValidacao(email, token)
                SE-->>UI: enviado | erro
                alt E-mail enviado
                    UI-->>Usuario: "Confira seu e-mail para validar"
                else Falha ao enviar
                    UI-->>Usuario: "Falha ao enviar e-mail" (tentar novamente)
                end
            end
        else Perfil inválido
            UI-->>Usuario: "Erros no perfil"
        end
    else Identificação inválida
        UI-->>Usuario: "Erros na identificação"
    end
    end

    %% ===== CADASTRO ONG =====
    rect rgba(255,251,234,0.45)
    Note over ONG,UI: CADASTRO (ONG/PJ)
    ONG->>UI: iniciar cadastro ONG
    UI->>SC: criarCandidato(c: ONG como Candidato PJ)
    SC-->>UI: idCandidato
    UI->>SE: enviarEmailValidacao(email, token)
    SE-->>UI: enviado
    UI-->>ONG: "Valide o e-mail para prosseguir"
    end

    %% ===== VALIDAÇÃO DE E-MAIL =====
    rect rgba(255,251,234,0.6)
    Note over Usuario,UI: VALIDAÇÃO DE E-MAIL
    Usuario->>UI: acessarLinkValidacao(token)
    UI->>SE: validarToken(token)
    SE-->>UI: statusToken (valido | invalido | expirado | utilizado)

    alt Token válido
        UI-->>Usuario: "E-mail validado com sucesso"
    else Token inválido/expirado
        UI-->>Usuario: "Link inválido ou expirado"
        opt Reenvio de token
            Usuario->>UI: solicitar reenvio
            UI->>SE: enviarEmailValidacao(email, novoToken)
            SE-->>UI: enviado | erro
            UI-->>Usuario: "Novo link enviado" / "Falha no envio"
        end
    else Token já utilizado
        UI-->>Usuario: "Este link já foi utilizado"
    end
    end

    %% ===== ACEITE DO TERMO + CERTIDÕES + AFILIAÇÃO =====
    rect rgba(255,251,234,0.6)
    Note over Usuario,UI: ACEITE DO TERMO + CERTIDÕES + AFILIAÇÃO
    Usuario->>UI: solicitarTermoCompromisso()
    UI->>ST: obterTermoCompromisso()
    ST-->>UI: TermoCompromisso
    UI-->>Usuario: exibirTermoCompromisso()
    Usuario->>UI: aceitar(aceite=true)
    UI->>ST: registrarAceite(idCandidato, true)
    ST-->>UI: registrado

    Usuario->>UI: anexar certidões
    UI->>SV: validarCertidoes(certs)
    SV-->>UI: ok | erros(lista)

    alt Certidões OK
        UI->>SA: atualizarStatus(idCandidato, "ATIVO")
        SA-->>UI: ok
        UI->>SA: obterStatus(idCandidato)
        SA-->>UI: "ATIVO"
        UI-->>Usuario: "Termo aceito. Status: ATIVO"
    else Certidões com erro
        UI->>SA: atualizarStatus(idCandidato, "RECUSADO")
        SA-->>UI: ok
        UI->>SA: obterStatus(idCandidato)
        SA-->>UI: "RECUSADO"
        UI-->>Usuario: "Pendências nas certidões. Status: RECUSADO"
    end
    end

    %% ===== VOLUNTARIADO =====
    rect rgba(255,251,234,0.6)
    Note over ONG,UI: VOLUNTARIADO — oferta e participação
    ONG->>UI: criar Oferta de Voluntariado
    UI->>SA: atualizarStatus(idONG, "ATIVO")
    SA-->>UI: ok
    UI-->>ONG: oferta publicada

    Usuario->>UI: aplicar no Voluntariado
    UI-->>Usuario: solicitar certidões (se necessário)
    Usuario->>UI: anexar certidões
    UI->>SV: validarCertidoes(certs)
    SV-->>UI: ok | erros

    alt Certidões OK
        UI-->>Usuario: "Aplicação aceita"
        UI-->>ONG: "Novo voluntário aprovado"
    else Certidões com erro
        UI-->>Usuario: "Pendências nas certidões"
        UI-->>ONG: "Candidato com pendências"
    end
    end

    %% ===== LOG FINAL =====
    Note over UI: Todas as etapas registradas em log/auditoria
```