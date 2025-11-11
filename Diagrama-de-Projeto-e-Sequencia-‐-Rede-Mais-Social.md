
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
    %% ===== fluxo principal — solicitacao de afiliacao =====
    %% fronteira recebe os estimulos; controllers executam logica; collections persistem

    actor A as Candidato (ator)
    participant UI as Fronteira:InterfaceSistema
    participant CA as ControllerAfiliacao
    participant CE as ControllerEmail
    participant ColCand as Candidatos{colecao}
    participant ColPerf as Perfis{colecao}
    participant ColTerm as Termos{colecao}
    participant ColEmail as EmailsValidacao{colecao}
    participant ColAfil as Afiliacoes{colecao}

    %% ===== identificacao =====
    A->>UI: abrirFormularioIdentificacao()
    UI->>CA: validarIdentificacao(form)
    alt dados validos
        CA->>ColCand: localizarPorContato(email, cpfOuCnpj)
        alt candidato encontrado
            CA->>ColCand: atualizarDados(candidato)
            CA-->>UI: candidato atualizado
        else novo candidato
            CA->>ColCand: criar(candidato)
            CA-->>UI: candidato criado
        end
    else dados invalidos
        UI-->>A: exibir erros de campo
    end

    %% ===== perfil (colecao) =====
    UI->>A: abrirFormularioPerfil()
    A->>UI: preencher habilidades/interesses (lista)
    UI->>CA: validarPerfil(form)
    alt dados validos
        loop para cada item em perfis
            CA->>ColPerf: salvarOuAtualizar(item)
        end
        CA-->>UI: perfis persistidos
    else erros
        UI-->>A: exibir erros de campo
    end

    %% ===== termo de compromisso =====
    UI->>CA: obterTermoAtual()
    CA->>ColTerm: buscarTermoAtual()
    CA-->>UI: termoCompromisso
    UI->>A: exibirTermoCompromisso()
    A->>UI: aceitar
    UI->>CA: registrarAceite(idCandidato)
    CA->>ColTerm: registrarAceite(idCandidato)

    %% ===== email de verificacao =====
    loop ate 3 tentativas
        UI->>CE: dispararEmailVerificacao(email)
        CE->>ColEmail: gerarTokenRegistrarEnvio(email)
        CE-->>UI: email enviado
    end
    opt email enviado
        UI-->>A: mostrarMensagemConfirmacaoEmail()
    end

    %% ===== afiliacao inicial =====
    UI->>CA: alterarStatusAfiliacao(idCandidato,"PENDENTE")
    CA->>ColAfil: upsertStatus(idCandidato,"PENDENTE")

    %% ===== verificacao de token =====
    A->>UI: acessarLink(token)
    UI->>CE: conferirTokenValido(token)
    CE->>ColEmail: validarToken(token)
    alt token valido
        CE-->>UI: ok
        UI->>CA: alterarStatusAfiliacao(idCandidato,"APROVADO")
        CA->>ColAfil: atualizarStatus(idCandidato,"APROVADO")
    else token invalido ou expirado
        CE-->>UI: invalido
        UI->>CA: alterarStatusAfiliacao(idCandidato,"REJEITADO")
        CA->>ColAfil: atualizarStatus(idCandidato,"REJEITADO")
    end

    %% ===== notas =====
    note over UI
        fronteira: telas e formularios que recebem os estimulos do usuario
    end
    note over CA
        controller: aplica regras e orquestra chamadas para collections
    end
    note over CE
        controller email: lida com envio e validacao de tokens
    end
    note over ColCand
        colecao candidatos: persiste e busca dados de identificacao
    end
    note over ColPerf
        colecao perfis: guarda habilidades/interesses
    end
    note over ColTerm
        colecao termos: armazena termos de compromisso e aceite
    end
    note over ColEmail
        colecao emailvalidacao: registra tokens e envios
    end
    note over ColAfil
        colecao afiliacoes: controla status (pendente/aprovado/rejeitado)
    end


```

***

- Contém apenas 1 caso conforme orientado pela professora.




