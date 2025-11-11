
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
    title FLUXO PRINCIPAL — SOLICITACAO DE AFILIACAO

    actor A as Candidato (ator)
    participant UI as <<boundary>> Fronteira:InterfaceSistema
    participant CA as <<controller>> ControllerAfiliacao
    participant CE as <<controller>> ControllerEmail
    participant CCand as <<collection>> CollectionCandidatos
    participant CPerf as <<collection>> CollectionPerfis
    participant CAfil as <<collection>> CollectionAfiliacoes
    participant CTerm as <<collection>> CollectionTermos
    participant CEmail as <<collection>> CollectionEmailsValidacao
    participant C as <<entity>> Candidato
    participant P as <<entity>> Perfil
    participant T as <<entity>> TermoCompromisso
    participant E as <<entity>> EmailValidacao
    participant AF as <<entity>> Afiliacao

    %% ===== IDENTIFICACAO =====
    A->>UI: abrirFormularioIdentificacao()
    UI->>CA: setIdentificacao [form]
    CA->>CCand: getByContato [email, cpfOuCnpj]
    CCand-->>CA: retorna Candidato
    CA->>C: setDados [form]
    CA->>CCand: set [candidato]
    CA-->>UI: identificacao ok

    %% ===== PERFIL =====
    UI->>A: abrirFormularioPerfil()
    A->>UI: preencher habilidades/interesses
    UI->>CA: setPerfil [formPerfil]
    CA->>CPerf: getByCandidato [idCandidato]
    CPerf-->>CA: retorna Perfil
    CA->>P: setHabilidadesInteresses [lista]
    CA->>CPerf: set [perfil]
    CA-->>UI: perfil salvo

    %% ===== TERMO =====
    UI->>CA: getTermoAtual []
    CA->>CTerm: getAtual []
    CTerm-->>CA: retorna TermoCompromisso
    CA-->>UI: termo exibido
    A->>UI: aceitar termo
    UI->>CA: setAceite [idCandidato]
    CA->>CTerm: setAceite [idCandidato]

    %% ===== EMAIL =====
    UI->>CE: setEmailValidacao [email]
    CE->>CEmail: setToken [email]
    CEmail-->>CE: retorna Token
    CE-->>UI: email enviado

    %% ===== AFILIACAO INICIAL =====
    UI->>CA: setAfiliacao [idCandidato, "PENDENTE"]
    CA->>CAfil: getByCandidato [idCandidato]
    CAfil-->>CA: retorna Afiliacao
    CA->>AF: setStatus ["PENDENTE"]
    CA->>CAfil: set [afiliacao]
    CA-->>UI: status pendente criado

    %% ===== VERIFICACAO DE TOKEN =====
    A->>UI: acessarLink [token]
    UI->>CE: getValidacao [token]
    CE->>CEmail: getValido [token]
    alt token valido
        CEmail-->>CE: valido
        CE-->>CA: validado
        CA->>CAfil: getByCandidato [idCandidato]
        CAfil-->>CA: retorna Afiliacao
        CA->>AF: setStatus ["APROVADO"]
        CA->>CAfil: set [afiliacao]
        CA-->>UI: afiliacao aprovada
    else token invalido
        CEmail-->>CE: invalido
        CE-->>CA: erro
        CA->>CAfil: getByCandidato [idCandidato]
        CAfil-->>CA: retorna Afiliacao
        CA->>AF: setStatus ["REJEITADO"]
        CA->>CAfil: set [afiliacao]
        CA-->>UI: afiliacao rejeitada
    end

```

***

- Contém apenas 1 caso conforme orientado pela professora.




