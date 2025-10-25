```mermaid
classDiagram
direction TB

%% ========= Camada 1: Interface e Serviços =========
class InterfaceSistema {
  + exibirFormularioIdentificacao()
  + exibirFormularioPerfil()
  + exibirTermoCompromisso()
  + exibirMensagemValidacao()
}

class ServicoCandidato {
  + buscarPorEmailOuCPF(email:String, cpfOuCnpj:String)
  + criarCandidato(c:Candidato)
  + atualizarCandidato(c:Candidato)
  + validarEmailExistente(email:String)
}

class ServicoValidacao {
  + validarFormularioIdentificacao(f:FormularioIdentificacao) bool
  + validarFormularioPerfil(f:FormularioPerfil) bool
  + validarCertidoes(certs:List~Certidao~) bool
}

class ServicoToken {
  + obterTermoCompromisso() TermoCompromisso
  + registrarAceite(idCandidato:long, aceite:boolean)
}

class ServicoEmail {
  + enviarEmailValidacao(email:String, token:String)
  + validarToken(token:String) bool
}

class ServicoAfiliacao {
  + atualizarStatus(idCandidato:long, status:String)
  + obterStatus(idCandidato:long) String
}

InterfaceSistema ..> ServicoCandidato : usa
InterfaceSistema ..> ServicoValidacao : usa
InterfaceSistema ..> ServicoToken : usa
InterfaceSistema ..> ServicoEmail : usa
InterfaceSistema ..> ServicoAfiliacao : usa

%% ========= Camada 2: Domínio =========
class Candidato {
  - id:String
  - cpfOuCnpj:String
  - nome:String
  - sexo:String
  - dataNascimento:LocalDate
  - nacionalidade:String
  - enderecoResidencial:String
  - enderecoCorrespondencia:String
  - profissao:String
  - status:String
  - dataSolicitacao:LocalDateTime
}

class Afiliacao {
  - status:String
  - dataAbertura:LocalDateTime
  - motivoRecusa:String
}

class Perfil {
  - habilidades:List~String~
  - interesses:List~String~
}

class TermoCompromisso {
  - conteudo:String
  - dataAceite:LocalDateTime
}

class ContaAcesso {
  - login:String
  - senha:String
  - dataCriacao:LocalDateTime
}
