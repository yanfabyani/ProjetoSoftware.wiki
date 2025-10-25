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

class EmailValidacao {
  - token:String
  - dataEnvio:LocalDateTime
  - dataValidacao:LocalDateTime
  - utilizado:boolean
}

%% ========= Camada 3: Formulários e Entidades =========
class FormularioIdentificacao {
  - nome:String
  - sexo:String
  - dataNascimento:LocalDate
  - nacionalidade:String
  - enderecoResidencial:String
  - enderecoCorrespondencia:String
  - profissao:String
  + validarDados() bool
}

class FormularioPerfil {
  - habilidades:List~String~
  - interesses:List~String~
  + validarDados() bool
}

class Certidao {
  - tipo:String
  - dataEmissao:LocalDate
  - valida:boolean
}

class ONG {
  - nome:String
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

%% ======= CORES (uma classe por linha para compatibilidade do GitHub) =======
classDef servico fill:#E6E0FF,stroke:#555,stroke-width:1px
classDef dominio fill:#D9EAFD,stroke:#333,stroke-width:1px
classDef entidade fill:#D9FDD9,stroke:#333,stroke-width:1px

class InterfaceSistema servico
class ServicoCandidato servico
class ServicoValidacao servico
class ServicoToken servico
class ServicoEmail servico
class ServicoAfiliacao servico

class Candidato dominio
class Afiliacao dominio
class Perfil dominio
class TermoCompromisso dominio
class ContaAcesso dominio
class EmailValidacao dominio

class FormularioIdentificacao entidade
class FormularioPerfil entidade
class Certidao entidade
class ONG entidade
class Voluntariado entidade
class VoluntarioPF entidade
class VoluntarioPJ entidade
```
