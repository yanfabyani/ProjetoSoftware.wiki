***

## Rede Mais Social – Implementação Caso de Uso 1: Solicitação de Afiliação (UC002)

***

### Tecnologias Utilizadas

- Java 21  
- Spring Boot 3.5.7  
- Spring Data JPA  
- MySQL  
- Thymeleaf  
- Spring Mail  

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

---

### Fluxo Completo do Caso de Uso UC002

### • **1. Tela Inicial (`/afiliacao`)**

- Apresenta informações sobre como funciona a afiliação.  
- Usuário inicia o processo clicando em *"Solicitar Afiliação"*.

<img width="1662" height="890" alt="image" src="https://github.com/user-attachments/assets/a689e647-3042-4a1c-9ff4-4a875c274571" />

---

### • **2. Formulário de Identificação (`/afiliacao/solicitar`)**

O sistema coleta os dados pessoais do candidato:

- E-mail  
- CPF ou CNPJ  
- Nome completo  
- Sexo  
- Data de nascimento  
- Nacionalidade  
- Endereço (rua, número, bairro, estado, CEP)  
- Profissão  

Validações:

- E-mail não cadastrado anteriormente  
- Todos os campos obrigatórios  

Caso a validação falhe, o usuário permanece na mesma tela com mensagem de erro.

<img width="1662" height="1019" alt="image" src="https://github.com/user-attachments/assets/6111df5c-642b-4412-9ea5-983add2e9fbd" />

---

### • **3. Formulário de Perfil (`/afiliacao/perfil`)**

Após a identificação válida, o sistema coleta:

- Habilidades  
- Interesses  

O perfil é vinculado automaticamente ao candidato.

Validações:

- É necessário selecionar ao menos **uma** habilidade  
- É necessário selecionar ao menos **um** interesse  

---

### • **4. Termo de Compromisso (`/afiliacao/termo`)**

- O sistema exibe o Termo de Compromisso.  
- O candidato deve marcar que **concorda** com o termo.

Caso o termo não seja aceito:

- A solicitação é interrompida.  
- O status da afiliação é definido como `BLOQUEADO`.

---

### • **5. Registro da Solicitação de Afiliação**

Após o aceite do termo:

- Cria-se um registro na tabela `afiliacao`.  
- O status inicial é definido como:

```
AGUARDANDO_VALIDACAO
```

- O sistema identifica se o documento é:
  - CPF → Pessoa Física (VoluntarioPF)  
  - CNPJ → Pessoa Jurídica (VoluntarioPJ)  

---

### • **6. Envio de E-mail de Validação**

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

### • **7. Validação do E-mail (`/afiliacao/validar-email?token=...`)**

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

### • **8. Criação da Senha (`/auth/cadastro`)**

Após validar o e-mail, o candidato é direcionado para criar sua senha de acesso.

- Definição da senha  
- Confirmação da senha  

Ao concluir:

- Uma `ContaAcesso` é criada e vinculada ao `Candidato`  
- O usuário é direcionado para o login

---

### • **9. Tela de Login (`/auth/login`)**

O usuário informa:

- E-mail  
- Senha criada anteriormente  

Após autenticação, é redirecionado à tela principal do candidato.

<img width="1662" height="890" alt="image" src="https://github.com/user-attachments/assets/f62908b5-373c-46a8-be26-463766ef1449" />

---

### • **10. Tela de Status da Solicitação (Pós-login)**

Após o login, o usuário visualiza uma tela de acompanhamento da afiliação.

- Texto informando que a solicitação foi recebida e está em análise pela equipe da Rede Mais Social.  
- Informação de que as atualizações serão enviadas para o e-mail do candidato (exibindo o e-mail cadastrado em **negrito**).  

Enquanto a afiliação estiver em análise, o status permanece como:

```
AGUARDANDO_APROVACAO
```

e essa tela é a principal referência do usuário para acompanhar o processo.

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

O `ControllerEmail` é o serviço responsável por todo o fluxo relacionado ao envio e ao controle de tokens usados na validação de e-mail e na recuperação de senha.

Ele atua diretamente nos passos **6** e **7** do UC002.

---

### • **1. Disparo de E-mail de Validação**

Chamado no passo 6:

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

Chamado no passo 7:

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

### Observações Importantes

- Tokens possuem validade automática de 24h.  
- Cada pessoa possui **apenas um token ativo** por vez.  
- O ControllerEmail garante segurança e encadeamento correto entre as etapas.  
- Após o login, o usuário vê seu status atual e aguarda aprovação.  