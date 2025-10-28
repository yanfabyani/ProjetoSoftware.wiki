
***

### Diagrama de Projeto - UC002 - Solicita Afiliação

***
- Completo:
<img width="1369" height="952" alt="image" src="https://github.com/user-attachments/assets/e69b6c93-840e-450e-b0d8-e4fc0fcc249e" />
- Simplificado:
<img width="1004" height="952" alt="image" src="https://github.com/user-attachments/assets/3c4a489e-4fda-4afe-9931-af7a01584c44" />

***

### Diagrama de Sequencia - UC002 - Solicita Afiliação

```mermaid
sequenceDiagram
    %% ===== FLUXO PRINCIPAL - SOLICITAÇÃO DE AFILIAÇÃO =====
    title FLUXO PRINCIPAL — SOLICITAÇÃO DE AFILIAÇÃO
    actor A as Candidato (ator)
    participant UI as InterfaceSistema
    participant CC as ControladorCandidato
    participant CV as ControladorValidacao
    participant CT as ControladorTermo
    participant CE as ControladorEmail
    participant CA as ControladorAfiliacao
    participant EC as Candidato (entidade)
    participant PF as Perfil
    participant TC as TermoCompromisso
    participant EV as EmailValidacao
    participant AF as Afiliacao

    %% ===== Identificação =====
    A->>UI: abrirFormularioIdentificacao()
    UI->>CV: checarFormularioIdentificacao(form)
    CV-->>UI: OK / erros

    alt dados válidos
        UI->>CC: localizarPorContato(email, cpfOuCnpj)
        alt candidato encontrado
            CC-->>UI: retorna Candidato
            UI->>CC: atualizarDados(candidato)
            activate CC
            CC->>EC: atualizar()
            deactivate CC
        else novo candidato
            UI->>CC: registrarNovo(candidato)
            activate CC
            CC->>EC: «create»
            deactivate CC
        end
    else dados inválidos
        UI-->>A: exibir erros de campo
    end

    %% ===== Perfil =====
    UI->>A: abrirFormularioPerfil()
    A->>UI: preencher habilidades/interesses
    UI->>CV: checarFormularioPerfil(form)
    CV-->>UI: OK / erros

    opt dados válidos
        UI->>CC: atualizarDados(candidato + perfil)
        activate CC
        CC->>PF: salvar/atualizar()
        deactivate CC
    end

    %% ===== Termo =====
    UI->>CT: buscarTermoAtual()
    CT-->>UI: TermoCompromisso
    UI->>A: exibirTermoCompromisso()
    A->>UI: aceitar
    UI->>CT: confirmarAceite(idCandidato, true)
    activate CT
    CT->>TC: registrarAceite()
    deactivate CT

    %% ===== E-mail =====
    loop até 3 tentativas
        UI->>CE: dispararEmailVerificacao(email, token)
        activate CE
        CE->>EV: gerar token / registrar envio
        CE-->>UI: e-mail enviado
        deactivate CE
    end

    opt e-mail enviado
        UI-->>A: mostrarMensagemConfirmacaoEmail()
    end

    %% ===== Afiliação inicial =====
    UI->>CA: alterarStatusAfiliacao(idCandidato, "PENDENTE")
    activate CA
    CA->>AF: criar/atualizar status
    deactivate CA

    %% ===== Verificação de Token =====
    A->>UI: acessar link (token)
    UI->>CE: conferirTokenValido(token)
    alt token válido
        CE-->>UI: ok
        UI->>CA: alterarStatusAfiliacao(idCandidato, "APROVADO")
        activate CA
        CA->>AF: atualizar status
        deactivate CA
    else token inválido/expirado
        CE-->>UI: inválido
        UI->>CA: alterarStatusAfiliacao(idCandidato, "REJEITADO")
        activate CA
        CA->>AF: atualizar status
        deactivate CA
        note right of EV: token expirado/invalidado
    end
```

***

- Contém apenas 1 caso conforme orientado pela professora.




