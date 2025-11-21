***

## Rede Mais Social – Implementação Caso de Uso 1: Solicitação de Afiliação (UC002)

***

### Tecnologias Utilizadas

- Java 21 
- Spring Boot 3.5.7  
- Spring Data JPA  
- MySQL  
- Thymeleaf  

### Estrutura do Caso de Uso

O fluxo do caso de uso UC002 é implementado através das telas, contoladores, entidades e repositórios ligados ao módulo de afiliação:

```
demo/
├── boundary/         # Formulários (DTOs) usados nas telas
├── web/              # Controllers Web (rotas e páginas)
├── controller/       # ControllerAfiliacao e ControllerEmail
├── domain/           # Entidades vinculadas à afiliação
└── repository/       # Acesso às tabelas via JPA
```

Diagrama de Sequencia:

<img width="1052" height="984" alt="image" src="https://github.com/user-attachments/assets/ee77f986-c9ee-4851-95f5-1634313ad88b" />

---
Como ficou a organização dos códigos:
Atualizei as tabelas com os nomes exatamente como aparecem no projeto (`*.java` para códigos e `*.html` para telas/templates). Basta copiar e colar na wiki.

### Web

| Camada | Pacote | Classe/Tela | Função no Fluxo |
| --- | --- | --- | --- |
| Web | `com.example.demo.web` | `HomeController.java` | Tela inicial via `templates/afiliacao/inicial.html`; escolhe “Solicitar Afiliação” ou “Já tenho cadastro”. |
| Web | `com.example.demo.web` | `AfiliacaoWebController.java` | Conduz as telas `afiliacao/escolher-tipo.html`, `formulario-pf.html`, `formulario-pj.html`, `formulario-perfil.html`, `certidao.html`, `termo-compromisso.html`, `confirmacao-email.html`, `validacao-email.html`. |
| Web | `com.example.demo.web` | `AuthWebController.java` | Usa as telas `auth/login.html`, `cadastro.html`, `redefinir-senha.html`, `senha-redefinida.html`, `status.html`, `token-invalido.html` para login, criação de conta, logout e redefinição de senha; mantém `pessoaId`, `pessoaEmail`, `pessoaNome` na sessão. |

### Controllers

| Camada | Pacote | Classe | Função no Fluxo |
| --- | --- | --- | --- |
| Controller | `com.example.demo.controller` | `ControllerAfiliacao.java` | Regras de negócio da afiliação: valida e-mail/CPF/CNPJ, cria `Pessoa` PF/PJ, grava `Perfil`, `Habilidade`, `Interesse`, cria `Afiliacao`, registra aceite de `TermoCompromisso` e dispara e-mails usando os repositórios. |
| Controller | `com.example.demo.controller` | `ControllerEmail.java` | Gera `EmailValidacao`, persiste o token e envia link `validar-email?token=...` após o aceite. |

### Formulários (DTOs)

| Camada | Pacote | Classe | Função no Fluxo |
| --- | --- | --- | --- |
| Formulário | `com.example.demo.boundary` | `FormularioIdentificacao.java` | DTO com nome, e-mail, CPF/CNPJ e demais dados iniciais. |
| Formulário | `com.example.demo.boundary` | `FormularioPF.java` | Campos específicos do voluntário PF. |
| Formulário | `com.example.demo.boundary` | `FormularioPJ.java` | Campos da pessoa jurídica (CNPJ, representante, certidão). |
| Formulário | `com.example.demo.boundary` | `FormularioPerfil.java` | Lista habilidades e interesses escolhidos no formulário. |

### Entidades

| Camada | Pacote | Classe | Função no Fluxo |
| --- | --- | --- | --- |
| Entidade | `com.example.demo.domain` | `Pessoa.java` | Base do candidato: identificação, contato, status e datas. |
| Entidade | `com.example.demo.domain` | `VoluntarioPF.java` | Especialização PF; guarda CPF e atributos da pessoa física. |
| Entidade | `com.example.demo.domain` | `VoluntarioPJ.java` | Especialização PJ; CNPJ, representante e dados da empresa. |
| Entidade | `com.example.demo.domain` | `Perfil.java` | Relaciona habilidades e interesses do candidato. |
| Entidade | `com.example.demo.domain` | `Habilidade.java` | Cada habilidade declarada. |
| Entidade | `com.example.demo.domain` | `Interesse.java` | Interesses selecionados. |
| Entidade | `com.example.demo.domain` | `Afiliacao.java` | Liga `Pessoa` + `Perfil`; guarda status (AGUARDANDO_APROVACAO, FINALIZADA, BLOQUEADO...). |
| Entidade | `com.example.demo.domain` | `Certidao.java` | Documento obrigatório para PJ. |
| Entidade | `com.example.demo.domain` | `TermoCompromisso.java` | Texto/versão do termo exibido no fluxo. |
| Entidade | `com.example.demo.domain` | `EmailValidacao.java` | Token e expiração para validar o e-mail. |
| Entidade | `com.example.demo.domain` | `ContaAcesso.java` | Credenciais de login (email/login + hash de senha). |

### Repositórios (JpaRepository)

| Camada | Pacote | Classe | Função no Fluxo |
| --- | --- | --- | --- |
| Repositório | `com.example.demo.repository` | `PessoaRepository.java`, `VoluntarioPFRepository.java`, `VoluntarioPJRepository.java`, `PerfilRepository.java`, `HabilidadeRepository.java`, `InteresseRepository.java`, `AfiliacaoRepository.java`, `TermoCompromissoRepository.java`, `ContaAcessoRepository.java`, `EmailValidacaoRepository.java`, `CertidaoRepository.java` | Fornecem CRUD e consultas (`findByEmail`, `findByCpf`, `findByCnpj`, `findByToken` etc.) sem SQL manual. |

---

### Fluxo Completo do Caso de Uso UC002

### • **1. Tela Inicial**

- Apresenta dois caminhos: “Solicitar Afiliação” ou “Já tenho cadastro”.
- O usuário escolhe a opção desejada:
* Solicitar Afiliação segue para a escolha do tipo de voluntário (PF ou PJ).
* Já tenho cadastro leva para o fluxo de login, permitindo acessar status ou retomar a afiliação.

<img width="932" height="689" alt="image" src="https://github.com/user-attachments/assets/94a0c090-22ca-4d3e-a78d-2a7c782e5fa1" />

---

### • **2. Tela de Seleção PF/PJ**

- Apresenta como o voluntário quer se afiliar:
* Voluntário Pessoa Física (PF)
* Voluntário Pessoa Jurídica (PJ)
- Ao escolher:
* Se selecionar Pessoa Física, abre o formulário específico de PF.
* Se selecionar Pessoa Jurídica, abre o formulário específico de PJ.

<img width="859" height="629" alt="image" src="https://github.com/user-attachments/assets/358ea053-b673-42dd-8d97-f5b8d025abcc" />

---

Fluxo para novo voluntário PF

### • **3. Formulário Pessoa Física**

- Exibe campos de identificação da pessoa física (nome, e-mail, CPF, dados básicos).
- O sistema:
* Valida os campos obrigatórios.
* Verifica se já existe pessoa com o mesmo e-mail.
* Verifica se já existe voluntário PF com o mesmo CPF.
- Comportamentos:
* Se já existir pessoa com conta de acesso ativa, o usuário é orientado a fazer login para continuar.
* Se já existir afiliação cadastrada, mas sem conta de acesso, o usuário é orientado a criar a conta de acesso reaproveitando o e-mail.
* Se não houver conflitos, os dados da pessoa física são salvos e o fluxo segue para o preenchimento do perfil.

<img width="859" height="964" alt="image" src="https://github.com/user-attachments/assets/512f8f87-b773-4b92-a764-2811ebe2d5ca" />

---

### • **4. Tela de Perfil (PF)**

- Recebe a pessoa já identificada.
- Usuário informa:
* Lista de habilidades (uma por linha).
* Lista de interesses (uma por linha).
- Regras:
* É obrigatório informar pelo menos um item em habilidades.
* É obrigatório informar pelo menos um item em interesses.
- Após validação, o perfil é salvo e o fluxo segue para o termo de compromisso.

<img width="859" height="610" alt="image" src="https://github.com/user-attachments/assets/75306053-6584-48f5-b397-5240c0b5e129" />

---

### • **5. Tela de Termo de Compromisso (PF)**

- Exibe o texto do termo de compromisso vigente.
- O usuário pode:
- Aceitar o termo:
* O sistema registra o aceite.
* O status da afiliação é atualizado para seguir no fluxo.
* É enviado um e-mail de validação para o endereço informado.
- Recusar o termo:
* O status da pessoa é definido como BLOQUEADO.
* A tela informa que, sem aceite, a afiliação não pode prosseguir. 

<img width="859" height="666" alt="image" src="https://github.com/user-attachments/assets/15773dd1-25d7-449c-9771-3a382155dbdb" />

---

### • **6. Tela de Confirmação de E-mail (PF)**

- Informa para qual e-mail foi enviado o link de validação.
- Orienta o usuário a acessar a caixa de entrada e clicar no link recebido para validar o e-mail.
- Opção para cadastrar a senha de login.

<img width="859" height="836" alt="image" src="https://github.com/user-attachments/assets/627df5d0-1290-464b-81c3-941b0dab81d5" />

---

Fluxo para novo voluntário PJ

### • **3B. Formulário Pessoa Jurídica**

- Exibe campos da instituição (razão social, e-mail, CNPJ, dados de contato) e faz as mesmas verificações que a etapa PF porém para PJ.

<img width="859" height="836" alt="image" src="https://github.com/user-attachments/assets/f0e94b1b-f7d9-4a25-8647-87772c1d3990" />

---

### • **B. Tela de Certidões (PJ)**

- Apresenta uma lista de tipos de certidão:
* Certidão Negativa Federal
* Certidão Negativa Trabalhista
* Outros tipos necessários
- O usuário:
* Escolhe o tipo de certidão.
* Informa/Anexa o documento conforme regra do sistema.

<img width="859" height="540" alt="image" src="https://github.com/user-attachments/assets/277ca76b-ca58-4cde-8b2d-6078cb75d267" />

- Após essa etapa, o fluxo segue para o perfil, e continua igual o fluxo para PF.

---


### • **7. Envio de E-mail de Validação**

Nesta etapa o sistema aciona o **ControllerEmail**:

```
controllerEmail.dispararEmailVerificacao(email, baseUrl)
```

Esse controlador:

- Invalida tokens anteriores  
- Gera novo token com validade de 24h  
- Registra o token em `EmailValidacao`  
- Envia e-mail com o link:

```
/afiliacao/validar-email?token=XYZ
```

A tela `/afiliacao/confirmacao-email` informa que o e-mail foi enviado com sucesso.

---

### • **8. Validação do E-mail (`/afiliacao/validar-email?token=...`)**

Quando o usuário clica no link recebido por e-mail, o sistema:

1. Localiza o token via **ControllerEmail**
2. Verifica validade com:

```
controllerEmail.conferirTokenValido(token)
```

3. Atualiza o status da afiliação para:

```
AGUARDANDO_APROVACAO
```

4. Marca o token como utilizado:

```
controllerEmail.marcarTokenComoUtilizado(token)
```

5. Redireciona para a criação da senha.

---

### • **9. Usuário com cadastro prévio**

- Sempre que o sistema detecta que o e-mail/CPF/CNPJ já pertence a:
- Uma pessoa com conta de acesso ativa:
* Exibe mensagem informando que já existe cadastro.
* Orienta o usuário a fazer login para acompanhar a afiliação ou iniciar nova solicitação (se permitido).
- Uma afiliação já existente, mas sem conta de acesso:
* Exibe mensagem explicando que é necessário criar uma senha de acesso.
* Direciona para a tela de cadastro de conta, reutilizando o e-mail já cadastrado.

---

### • **10. Tela de Login**

O usuário informa:

- E-mail  
- Senha criada anteriormente  
- Opção de recuperação de senha.

<img width="859" height="540" alt="image" src="https://github.com/user-attachments/assets/dae379f8-8a75-4759-88c0-ebda963bb59f" />

---

### • **11. Tela de Status da Solicitação (Pós-login)**

Após o login, o usuário visualiza uma tela de acompanhamento da afiliação.

- Texto informando que a solicitação foi recebida e está em análise pela equipe da Rede Mais Social.  
- Informação de que as atualizações serão enviadas para o e-mail do candidato (exibindo o e-mail cadastrado em **negrito**).  

Enquanto a afiliação estiver em análise, o status permanece como:

```
AGUARDANDO_APROVACAO
```

e essa tela é a principal referência do usuário para acompanhar o processo.

<img width="859" height="540" alt="image" src="https://github.com/user-attachments/assets/6d0e178a-8b31-4545-aaaf-2a3be4e6522d" />


---

### Fluxo de Dados

1. **Boundary (Formulários Thymeleaf)**  
2. **Web Controller (camada web)**  
3. **Controller de Negócio (ControllerAfiliacao)**  
4. **Controller de E-mail (ControllerEmail)**  
5. **Repository (Spring Data JPA)**  
6. **Domain (Entidades)**  

---

## ControllerEmail (Serviço de Envio e Validação de E-mail)

O `ControllerEmail` é o serviço responsável por todo o fluxo relacionado ao envio e ao controle de tokens usados na validação de e-mail, na recuperação de senha e também para enviar a notificação de aprovação/recusa do candidato.

Ele atua diretamente nos passos **7** e **8** do UC002.

---

### • **1. Disparo de E-mail de Validação**

Chamado no passo 7:

```
controllerEmail.dispararEmailVerificacao(email, baseUrl)
```

Responsabilidades:

- Verificar se o e-mail existe  
- Inutilizar tokens antigos  
- Gerar novo token com validade de 24h  
- Registrar envio em `EmailValidacao`  
- Disparar o e-mail para o candidato  

---

### • **2. Verificação de Token**

Chamado no passo 8:

```
controllerEmail.conferirTokenValido(token)
```

- Verifica existência do token  
- Verifica validade (24h)  
- Permite seguir para criação de senha  

---

### • **3. Marcar Token como Utilizado**

Após validação:

```
controllerEmail.marcarTokenComoUtilizado(token)
```

- Impede que o mesmo link seja usado duas vezes  
- Ajuda a garantir segurança durante o fluxo  

---

### • **4. Disparo de E-mail de Recuperação de Senha**

Esse mesmo serviço também lida com o fluxo de recuperação de senha:

```
controllerEmail.enviarEmailRecuperacaoSenha(email, token, baseUrl, nome)
```

- Invalida tokens anteriores  
- Gera novo token  
- Envia link de redefinição:

```
/auth/redefinir-senha?token=XYZ
```

---

### Status da Afiliação

- `AGUARDANDO_VALIDACAO`  
- `AGUARDANDO_APROVACAO`  
- `APROVADO`  
- `REJEITADO`  
- `BLOQUEADO`  

---

### Regras de Negócio do UC002

- CPF com 11 dígitos → PF  
- CNPJ com 14 dígitos → PJ  
- E-mail deve ser único  
- Token expira em 24h  
- Termo obrigatório  
- Idade mínima: 18 anos  
- Tokens são sempre únicos por pessoa  
- A senha só pode ser criada após validação de e-mail  
- Apenas autenticados visualizam o painel de status   

---
### Demonstração Mysql
Como ficou o banco de dados da tabela candidato e conta_acesso após as solicitações:

<img width="856" height="791" alt="image" src="https://github.com/user-attachments/assets/122c4f6e-4acd-4f60-b826-9ebb0e0e67e0" />

---

### Link video
Link do video do YouTube: https://www.youtube.com/watch?v=ue5u9dnM55Q 

***
