```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#FAFAFA",
    "primaryBorderColor": "#000000",
    "lineColor": "#000000",
    "tertiaryColor": "#FAFAFA",
    "fontFamily": "Arial, sans-serif",
    "fontSize": "12px"
  }
}}%%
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

%% ======= Relações principais (sem voluntários ainda) =======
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

%% ========= Âncoras invisíveis para organizar o bloco de voluntários =========
class _VolAnchorTop
class _VolAnchorBottom

classDef invis fill:transparent,stroke:transparent,color:transparent
class _VolAnchorTop invis
class _VolAnchorBottom invis

%% Posiciona âncoras abaixo de ONG/Certidao ligando-as levemente
ONG ..> _VolAnchorTop : layout
_VolAnchorTop ..> _VolAnchorBottom : layout
Certidao ..> _VolAnchorTop : layout

%% ========= Bloco Voluntariado (vai ficar abaixo por causa das âncoras) =========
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

ONG "1" --> "0..*" Voluntariado : oferece
Voluntariado "1" --> "0..*" Certidao : anexa
ONG "1" --> "0..*" Certidao : emite

%% ======= Estilo P&B para todas as caixas =======
classDef padrao fill:#FAFAFA,stroke:#000,stroke-width:1px
class InterfaceSistema padrao
class ServicoCandidato padrao
class ServicoValidacao padrao
class ServicoToken padrao
class ServicoEmail padrao
class ServicoAfiliacao padrao
class Candidato padrao
class Afiliacao padrao
class Perfil padrao
class TermoCompromisso padrao
class ContaAcesso padrao
class EmailValidacao padrao
class FormularioIdentificacao padrao
class FormularioPerfil padrao
class Certidao padrao
class ONG padrao
class Voluntariado padrao
class VoluntarioPF padrao
class VoluntarioPJ padrao
```
