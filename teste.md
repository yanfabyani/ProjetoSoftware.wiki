```mermaid
classDiagram
direction TB

%% ===== Camada 1: Interface e Serviços =====
class InterfaceSistema {
  + exibirFormularioIdentificacao()
  + exibirFormularioPerfil()
  + exibirTermoCompromisso()
  + exibirMensagemValidacao()
}
class ServicoCandidato {
  + buscarPorEmailOuCPF(email, cpfOuCnpj)
  + criarCandidato(c)
  + atualizarCandidato(c)
  + validarEmailExistente(email)
}
class ServicoValidacao {
  + validarFormularioIdentificacao(f) bool
  + validarFormularioPerfil(f) bool
  + validarCertidoes(certs) bool
}
class ServicoToken {
  + obterTermoCompromisso() TermoCompromisso
  + registrarAceite(idCandidato, aceite)
}
class ServicoEmail {
  + enviarEmailValidacao(email, token)
  + validarToken(token) bool
}
class ServicoAfiliacao {
  + atualizarStatus(idCandidato, status)
  + obterStatus(idCandidato) String
}

InterfaceSistema ..> ServicoCandidato : usa
InterfaceSistema ..> ServicoValidacao : usa
InterfaceSistema ..> ServicoToken : usa
InterfaceSistema ..> ServicoEmail : usa
InterfaceSistema ..> ServicoAfiliacao : usa

%% ===== Camada 2: Domínio =====
class Candidato
class Afiliacao
class Perfil
class TermoCompromisso
class ContaAcesso
class EmailValidacao

%% ===== Camada 3: Formulários e Entidades =====
class FormularioIdentificacao
class FormularioPerfil
class Certidao
class ONG
class Voluntariado
class VoluntarioPF
class VoluntarioPJ

VoluntarioPF --|> Voluntariado
VoluntarioPJ --|> Voluntariado

%% ===== Associações =====
ServicoCandidato ..> Candidato
ServicoValidacao ..> FormularioIdentificacao
ServicoValidacao ..> FormularioPerfil
ServicoValidacao ..> Certidao
ServicoToken ..> TermoCompromisso
ServicoEmail ..> EmailValidacao
ServicoAfiliacao ..> Afiliacao

Candidato "1" --> "0..1" Afiliacao : possui
Candidato "1" --> "1" Perfil : tem
Candidato "1" --> "0..1" TermoCompromisso : aceita
Candidato "1" --> "1" ContaAcesso : autentica
Candidato "1" --> "0..*" Certidao : apresenta
Candidato "1" --> "1" FormularioIdentificacao : preenche
Candidato "1" --> "1" FormularioPerfil : preenche
Candidato "1" --> "0..1" EmailValidacao : valida
ONG "1" --> "0..*" Voluntariado : oferece
Voluntariado "1" --> "0..*" Certidao : anexa
ONG "1" --> "0..*" Certidao : emite

%% ===== NOTAS com atributos (sem corte) =====
note for Candidato
"id
cpfOuCnpj
nome
sexo
dataNascimento
nacionalidade
enderecoResidencial
enderecoCorrespondencia
profissao
status
dataSolicitacao"
end note

note for Afiliacao
"status
dataAbertura
motivoRecusa"
end note

note for Perfil
"habilidades[ ]
interesses[ ]"
end note

note for TermoCompromisso
"conteudo
dataAceite"
end note

note for ContaAcesso
"login
senha
dataCriacao"
end note

note for EmailValidacao
"token
dataEnvio
dataValidacao
utilizado(bool)"
end note

note for FormularioIdentificacao
"nome
sexo
dataNascimento
nacionalidade
enderecoResidencial
enderecoCorrespondencia
profissao
(validarDados)"
end note

note for FormularioPerfil
"habilidades[ ]
interesses[ ]
(validarDados)"
end note

note for Certidao
"tipo
dataEmissao
valida(bool)"
end note

note for ONG
"nome
cnpj"
end note

note for Voluntariado
"tipo"
end note

note for VoluntarioPF
"cpf"
end note

note for VoluntarioPJ
"representante"
end note
```
