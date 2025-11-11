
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
    title FLUXO PRINCIPAL — SOLICITACAO DE AFILIACAO (getters/setters)

    actor A as Candidato (ator)
    participant UI as Fronteira:InterfaceSistema
    participant CA as ControllerAfiliacao
    participant CE as ControllerEmail
    participant CCand as CollectionCandidatos
    participant CPerf as CollectionPerfis
    participant CAfil as CollectionAfiliacoes
    participant CTerm as CollectionTermos
    participant CEmail as CollectionEmailsValidacao
    participant C as Candidato
    participant P as Perfil
    participant T as TermoCompromisso
    participant E as EmailValidacao
    participant AF as Afiliacao

    %% ===== identificacao (get/set) =====
    A->>UI: abrirFormularioIdentificacao()
    UI->>CA: setIdentificacao(form)
    CA->>CCand: getByContato(email, cpfOuCnpj)          %% getter da collection
    CCand-->>CA: candidato
    CA->>C: setDados(form)                               %% setter na entidade
    CA->>CCand: set(candidato)                           %% persiste (upsert)
    CA-->>UI: identificacao ok

    %% ===== perfil (get/set) =====
    UI->>A: abrirFormularioPerfil()
    A->>UI: preencher habilidades/interesses
    UI->>CA: setPerfil(formPerfil)
    CA->>CPerf: getByCandidato(idCandidato)              %% getter
    CPerf-->>CA: perfil
    CA->>P: setHabilidadesInteresses(lista)
    CA->>CPerf: set(perfil)                               %% persiste
    CA-->>UI: perfil salvo

    %% ===== termo (get/set) =====
    UI->>CA: getTermoAtual()
    CA->>CTerm: getAtual()                                %% getter
    CTerm-->>CA: termo
    CA-->>UI: termo exibido
    A->>UI: aceitar termo
    UI->>CA: setAceite(idCandidato)
    CA->>CTerm: setAceite(idCandidato)                    %% registra aceite

    %% ===== email (get/set) =====
    UI->>CE: setEmailValidacao(email)
    CE->>CEmail: setToken(email)                          %% gera e registra envio
    CEmail-->>CE: token
    CE-->>UI: email enviado

    %% ===== afiliacao inicial (get/set) =====
    UI->>CA: setAfiliacao(idCandidato,"PENDENTE")
    CA->>CAfil: getByCandidato(idCandidato)               %% getter
    CAfil-->>CA: afiliacao
    CA->>AF: setStatus("PENDENTE")
    CA->>CAfil: set(afiliacao)                            %% persiste
    CA-->>UI: status pendente criado

    %% ===== verificacao de token (mantem alt apenas para resultado do token) =====
    A->>UI: acessarLink(token)
    UI->>CE: getValidacao(token)
    CE->>CEmail: getValido(token)                          %% getter
    alt token valido
        CEmail-->>CE: valido
        CE-->>CA: validado
        CA->>CAfil: getByCandidato(idCandidato)
        CAfil-->>CA: afiliacao
        CA->>AF: setStatus("APROVADO")
        CA->>CAfil: set(afiliacao)
        CA-->>UI: afiliacao aprovada
    else token invalido
        CEmail-->>CE: invalido
        CE-->>CA: erro
        CA->>CAfil: getByCandidato(idCandidato)
        CAfil-->>CA: afiliacao
        CA->>AF: setStatus("REJEITADO")
        CA->>CAfil: set(afiliacao)
        CA-->>UI: afiliacao rejeitada
    end

```

***

- Contém apenas 1 caso conforme orientado pela professora.




