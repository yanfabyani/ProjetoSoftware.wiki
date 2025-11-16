
***

# Rede Mais Social – Implementação Caso de Uso 1: Solicitação de Afiliação (UC002)

***

## Tecnologias Utilizadas

- Java 21  
- Spring Boot 3.5.7  
- Spring Data JPA  
- MySQL  
- Thymeleaf  
- Spring Mail  

## Estrutura do Caso de Uso

O fluxo do caso de uso UC002 é implementado através das telas, controladores, entidades e repositórios ligados ao módulo de afiliação:

```
com.example.demo/
├── boundary/         # Formulários (DTOs) usados nas telas
├── web/              # Controllers Web (rotas e páginas)
├── controller/       # ControllerAfiliacao (regras de negócio)
├── domain/           # Entidades vinculadas à afiliação
└── repository/       # Acesso às tabelas via JPA
```

---

# Fluxo Completo do Caso de Uso UC002

## 1. Tela Inicial (`/afiliacao`)

- Apresenta informações sobre como funciona a afiliação.  
- Usuário inicia o processo clicando em *"Solicitar Afiliação"*.

---

## 2. Formulário de Identificação (`/afiliacao/solicitar`)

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

---

## 3. Formulário de Perfil (`/afiliacao/perfil`)

Após a identificação válida, o sistema coleta:

- Habilidades  
- Interesses  

O perfil é vinculado automaticamente ao candidato.

Validações:

- É necessário selecionar ao menos **uma** habilidade  
- É necessário selecionar ao menos **um** interesse  

---

## 4. Termo de Compromisso (`/afiliacao/termo`)

- O sistema exibe o Termo de Compromisso.  
- O candidato deve marcar que **concorda** com o termo.

Caso o termo não seja aceito:

- A solicitação é interrompida.  
- O status da afiliação é definido como `BLOQUEADO`.

---

## 5. Registro da Solicitação de Afiliação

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

## 6. Envio de E-mail de Validação

O sistema envia automaticamente um e-mail contendo:

- Link para validação  
- Token seguro com validade de 24h  

A tela `/afiliacao/confirmacao-email` informa que o e-mail foi enviado com sucesso.

---

## 7. Validação do E-mail (`/afiliacao/validar-email?token=...`)

O sistema:

1. Localiza o token  
2. Verifica a validade (24 horas)  
3. Atualiza o status da afiliação para:

```
AGUARDANDO_APROVACAO
```

4. Redireciona o usuário para a etapa de criação de senha.

---

## 8. Criação da Senha (`/auth/cadastro`)

Após validar o e-mail, o candidato é direcionado para a tela de criação de senha:

- Definição da senha  
- Confirmação da senha  

Ao concluir:

- Uma `ContaAcesso` é criada e vinculada ao voluntário.  
- O usuário é direcionado para a tela de login.

---

## 9. Tela de Login (`/auth/login`)

O usuário informa:

- E-mail  
- Senha criada na etapa anterior  

Em caso de sucesso, é autenticado e redirecionado para a tela de status da afiliação.

---

## 10. Tela de Status da Solicitação (Pós-login)

Após o login, o usuário visualiza uma tela de acompanhamento da afiliação.

- Texto informando que a solicitação foi recebida e está em análise pela equipe da Rede Mais Social.  
- Informação de que as atualizações serão enviadas para o e-mail do candidato (exibindo o e-mail cadastrado em negrito).   

Enquanto a afiliação estiver em análise, o status permanece como:

```
AGUARDANDO_APROVACAO
```

e essa tela é a principal referência do usuário para acompanhar o processo.

---

# Fluxo de Dados

1. **Boundary (Formulários Thymeleaf)**  
   Recebem a entrada do usuário.

2. **Web Controller (camada web)**  
   Gerencia rotas e renderização de páginas.

3. **Controller de Negócio (ControllerAfiliacao)**  
   Aplica regras de validação e registra o processo.

4. **Repository (Spring Data JPA)**  
   Realiza operações no banco de dados.

5. **Domain (Entidades)**  
   Representam objetos como Candidato, Perfil, Afiliação, ContaAcesso etc.

---

# Status da Afiliação

- `AGUARDANDO_VALIDACAO` – aguardando clique no e-mail  
- `AGUARDANDO_APROVACAO` – e-mail validado, aguardando análise  
- `APROVADO` – afiliação aprovada pela equipe  
- `REJEITADO` – análise rejeitada  
- `BLOQUEADO` – candidato recusou o termo  

---

# Regras de Negócio do UC002

- CPF com 11 dígitos → PF  
- CNPJ com 14 dígitos → PJ  
- E-mail deve ser único  
- CPF/CNPJ não pode estar já afiliado  
- Token expira em 24h  
- Termo deve ser aceito obrigatoriamente  
- Voluntário PJ deve ter representante legal (fluxo futuro)  
- Idade mínima de 18 anos  
- A senha só pode ser criada após a validação do e-mail  
- Apenas usuários autenticados visualizam a tela de status pós-login  

---

# Observações Importantes

- Tokens são registrados no banco com data de expiração automática.  
- A criação da senha acontece **somente** depois da validação do e-mail.  
- Após o login, a tela principal informa claramente o status atual da solicitação e orienta o usuário a acompanhar seu e-mail para futuras atualizações.  
