```mermaid
classDiagram
direction TB

%% ========= Camada 1: Interface e Serviços =========
class InterfaceSistema {
  + exibirFormularioIdentificacao()\n
  + exibirFormularioPerfil()\n
  + exibirTermoCompromisso()\n
  + exibirMensagemValidacao()
}

class ServicoCandidato {
  + buscarPorEmailOuCPF(email:String, cpfOuCnpj:String)\n
  + criarCandidato(c:Candidato)\n
  + atualizarCandidato(c:Candidato)\n
  + validarEmailExistente(email:String)
}

class ServicoValidacao {
  + validarFormularioIdentificacao(f:FormularioIdentificacao) bool\n
  + validarFormularioPerfil(f:FormularioPerfil) bool\n
  + validarCertidoes(certs:List~Certidao~) bool
}

class ServicoToken {
  + obterTermoCompromisso() TermoCompromisso\n
  + registrarAceite(idCandidato:long, aceite:boolean)
}

class ServicoEmail {
  + enviarEmailValidacao(email:String, token:String)\n
  + validarToken(token:String) bool
}

class ServicoAfiliacao {
  + atualizarStatus(idCandidato:long, status:String)\n
  + obterStatus(idCandidato:long) String
}

InterfaceSistema ..> ServicoCandidato : usa
InterfaceSistema ..> ServicoValidacao : usa
InterfaceSistema ..> ServicoToken : usa
InterfaceSistema ..> ServicoEmail : usa
InterfaceSistema ..> ServicoAfiliacao : usa

%% ========= Camada 2: Domínio =========
class Candidato {
  - id:String\n
  - cpfOuCnpj:String\n
  - nome:String\n
  - sexo:String\n
  - dataNascimento:LocalDate\n
  - nacionalidade:String\n
  - enderecoResidencial:String\n
  - enderecoCorrespondencia:String\n
  - profissao:String\n
  - status:String\n
  - dataSolicitacao:LocalDateTime
}

class Afiliacao {
  - status:String\n
  - dataAbertura:LocalDateTime\n
  - motivoRecusa:String
}

class Perfil {
  - habilidades:List~String~\n
  - interesses:List~String~
}

class TermoCompromisso {
  - conteudo:String\n
  - dataAceite:LocalDateTime
}

class ContaAcesso {
  - login:String\n
  - senha:String\n
  - dataCriacao:LocalDateTime
}

class EmailValidacao {
  - token:String\n
  - dataEnvio:LocalDateTime\n
  - dataValidacao:LocalDateTime\n
  - utilizado:boolean
}

%% ========= Camada 3: Formulários e Entidades =========
class FormularioIdentificacao {
  - nome:String\n
  - sexo:String\n
  - dataNascimento:LocalDate\n
  - nacionalidade:String\n
  - enderecoResidencial:String\n
  - enderecoCorrespondencia:String\n
  - profissao:String\n
  + validarDados() bool
}

class FormularioPerfil {
  - habilidades:List~String~\n
  - interesses:List~String~\n
  + validarDados() bool
}

class Certidao {
  - tipo:String\n
  - dataEmissao:LocalDate\n
  - valida:boolean
}

class ONG {
  - nome:String\n
  - cnpj:String
}

class Voluntariado {
  - tipo:String
}

class VoluntarioPF {
  - cpf:String
}

class VoluntarioPJ {
  - representante:String
}

VoluntarioPF --|> Voluntariado
VoluntarioPJ --|> Voluntariado

%% ======= Relações entre as camadas =======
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
```
