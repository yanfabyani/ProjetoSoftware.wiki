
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
    %% fronteira recebe estimulos; controllers aplicam logica; collections persistem entidades

    actor A as Candidato (ator)
    participant UI as Fronteira:InterfaceSistema
    participant CA as ControllerAfiliacao
    participant CE as ControllerEmail
    participant CCand as CollectionCandidatos
    participant CPerf as CollectionPerfis
    participant CAfil as CollectionAfiliacoes
    participant C as Candidato
    participant P as Perfil
    participant T as TermoCompromisso
    participant E as EmailValidacao
    participant AF as Afiliacao

    %% ===== identificacao =====
    A->>UI: abrirFormularioIdentificacao()
    UI->>CA: validarIdentificacao(form)
    CA->>CCand: localizarPorContato(email, cpfOuCnpj)
    alt encontrado
        CCand-->>CA: retorna entidade Candidato
        CA->>C: atualizarDados()
    else novo
        CA->>CCand: criar(Candidato)
        CCand-->>CA: retorna novo Candidato
    end
    CA-->>UI: candidato carregado

    %% ===== perfil =====
    UI->>A: abrirFormularioPerfil()
    A->>UI: preencher habilidades/interesses
    UI->>CA: salvarPerfil()
    CA->>CPerf: salvar(Perfil)
    CPerf-->>CA: confirma persistencia
    CA-->>UI: perfil salvo

    %% ===== termo de compromisso =====
    UI->>CA: obterTermoAtual()
    CA->>T: buscarTermoAtual()
    CA-->>UI: termo exibido
    UI->>A: exibirTermoCompromisso()
    A->>UI: aceitar termo
    UI->>CA: registrarAceite()
    CA->>T: registrarAceite(idCandidato)

    %% ===== email de verificacao =====
    UI->>CE: enviarEmailValidacao(email)
    CE->>E: gerarToken()
    E-->>CE: token criado
    CE-->>UI: email enviado

    %% ===== afiliacao inicial =====
    UI->>CA: criarAfiliacao("PENDENTE")
    CA->>CAfil: salvar(Afiliacao)
    CAfil-->>CA: confirma persistencia
    CA-->>UI: status pendente criado

    %% ===== verificacao de token =====
    A->>UI: acessarLink(token)
    UI->>CE: validarToken(token)
    CE->>E: conferirValidade(token)
    alt token valido
        E-->>CE: token valido
        CE-->>CA: validacao confirmada
        CA->>CAfil: atualizarStatus("APROVADO")
        CAfil-->>CA: status atualizado
    else token invalido
        E-->>CE: token expirado/invalido
        CE-->>CA: erro de validacao
        CA->>CAfil: atualizarStatus("REJEITADO")
        CAfil-->>CA: status atualizado
    end
    CA-->>UI: exibir resultado ao usuario

    %% ===== notas =====
    Note over UI: fronteira — telas/formularios que recebem os estimulos do usuario
    Note over CA: controller de afiliacao — aplica regras e orquestra chamadas
    Note over CE: controller de email — gera e valida tokens
    Note over CCand: collection candidatos — CRUD e busca por contato
    Note over CPerf: collection perfis — armazena habilidades/interesses
    Note over CAfil: collection afiliacoes — controla status pendente/aprovado/rejeitado
    Note over C: entidades de dominio — representam os objetos manipulados (C, P, T, E, AF)

```

***

- Contém apenas 1 caso conforme orientado pela professora.




