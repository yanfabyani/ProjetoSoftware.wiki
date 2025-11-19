- Entrega do primeiro bimestre.

#### **PROTÓTIPO (UC002 — Solicitar Afiliação)**

* **Tela 1: Início**
    * **Descrição:** O usuário informa e-mail e CPF/CNPJ. O sistema valida formato e duplicidade.
    * **Saída:** Próxima tela de Identificação.
* **Tela 2: Identificação**
    * **Descrição:** Coleta dados PF (nome, sexo, nascimento, endereço) ou PJ (razão social, CNPJ, representante). Valida obrigatórios, CEP/UF.
    * **Saída:** Documentos (PJ) ou Perfil (PF).
* **Tela 3: Documentos PJ**
    * **Descrição:** Upload de certidões negativas obrigatórias. Valida formato e tamanho.
    * **Saída:** Tela de Perfil.
* **Tela 4: Perfil/Habilidades**
    * **Descrição:** Biografia curta, seleção de habilidades/interesses. Obrigatório ao menos um de cada.
    * **Saída:** Termo.
* **Tela 5: Termo de Compromisso**
    * **Descrição:** Usuário aceita ou não. Se recusar, o processo é encerrado.
    * **Saída:** Se aceitar, segue para Validação de E-mail.
* **Tela 6: Validação de E-mail**
    * **Descrição:** O sistema envia link válido por 24h, com opção de reenviar.
    * **Status:** 'Aguardando Validação'.
* **Tela 7: E-mail Validado**
    * **Descrição:** Usuário confirma link.
    * **Status:** 'Aguardando Aprovação'.

---
#### **PROTÓTIPO (UC003 — Aprovar Afiliação)**

* **Tela 1: Painel de Pendências** 
    * **Descrição:** Lista candidatos aguardando aprovação. Possui filtros de busca (texto, PF/PJ, período). 
    * **Saída:** Tela de Detalhe.
* **Tela 2: Detalhe do Candidato**
    * **Descrição:** Mostra Identificação, Perfil, Documentos, Histórico. 
    * **Ações:** Aprovar ou Rejeitar. 
* **Tela 3: Motivo de Rejeição**
    * **Descrição:** Campo obrigatório. 
    * **Saída:** envia e-mail automático e retorna ao painel.
* **Tela 4: Wizard de Recomendação**
    * **Descrição:** Sistema sugere ONGs/campanhas compatíveis. Usuário aprova sugestões ou escolhe manualmente.
* **Tela 5: Confirmação & Envio** 
    * **Descrição:** Gera login/senha provisória e envia e-mails de credenciais e recomendações.

---
#### **FLUXOS ALTERNATIVOS**

* E-mail já cadastrado → orientar recuperação. 
* Link expirado → permitir reenvio. 
* PJ sem certidões válidas → bloquear avanço. 
* Falha no envio de e-mail → log + reenvio. 
* Sem recomendações disponíveis → prosseguir só com credenciais.

---
#### **REGRAS DE NEGÓCIO (UC002)**

As regras de negócio garantem integridade e segurança no cadastro.

* **RN1:** Usuário só é criado após validação de e-mail e aprovação.
* **RN2:** Link de validação expira em 24h, mas pode ser reenviado.
* **RN3:** Para Pessoa Física (PF), exigir ausência de antecedentes criminais.
* **RN4:** Para Pessoa Jurídica (PJ), anexar certidões negativas obrigatórias.

---
#### **CONDIÇÕES (UC003)**

**Pré-Condições**

* O **UC002** precisa ter sido concluído com o e-mail validado.
* Devem existir candidatos com o status **'Aguardando Aprovação'**.
* Os aprovadores precisam estar autenticados no sistema.

**Pós-Condições**

* **Aprovação:** As credenciais de acesso devem ser entregues e as recomendações registradas.
* **Rejeição:** O motivo da rejeição precisa ser salvo e um comunicado enviado ao candidato.
* O status do candidato deve ser atualizado corretamente no sistema.

---
#### **ESTADOS DE AFILIAÇÃO**

* **RASCUNHO** → **AG_VALIDAÇÃO** → **AG_APROVAÇÃO** → **APROVADA** (ou **REJEITADA** se negada).
* **Regra:** Não criar `Usuário` antes de **APROVADA**.
* Recusa do Termo encerra o processo imediatamente.

---

#### **CLASSES CANDIDATAS (UC002)**

* `CandidatoVoluntario` — PF/PJ e estado da afiliação.
* `PerfilVoluntario` — Biografia, habilidades, interesses.
* `Habilidade / Interesse` — Listas simples associadas.
* `DocumentoIdentificacao` — CPF/RG ou CNPJ.
* `Endereco` — dados residenciais/comerciais.
* `CertidaoNegativa` — obrigatória para PJ.
* `TokenValidacaoEmail` — token + expiração 24h.
* `Afiliação` — controla estados da solicitação.

---
#### **CLASSES CANDIDATAS (para serviços)**

* `ServicoAfiliação` — Orquestra o UC002 e gerencia os estados.
* `ServicoAprovacaoAfiliação` — Cuida do fluxo de aprovação e rejeição.
* `ValidadorCandidato` — Aplica regras PF/PJ, antecedentes e certidões.
* `ServicoEmail` — Responsável por validação, aprovação, rejeição e notificações.
* `MotorRecomendacao` — Sugere ONGs/campanhas com base no perfil.
* `GeradorCredenciais` — Cria login/senha provisória.
* `Repositorio*` — Lida com a persistência de dados (candidatos, tokens, ONGs).

---
#### **CLASSES CANDIDATAS (boundary/interface)**

* **UC002:** `TelaInicio`, `TelaIdentificacao`, `TelaDocumentosPJ`, `TelaPerfil`, `TelaTermo`, `TelaValidacao`, `TelaConcluida`.
* **UC003:** `TelaPendencias`, `TelaDetalhe`, `TelaMotivoRejeicao`, `TelaWizardRecomendacao`, `TelaConfirmacaoEnvio`.

---
#### **RELAÇÕES SIMPLIFICADAS**

* `CandidatoVoluntario` 1-1 (1 para 1) e `PerfilVoluntario`.
* `PerfilVoluntario` 1-* (1 para muitos) `Habilidade/Interesse`.
* `CandidatoVoluntario` 1-1 (1 para 1) `CredencialAcesso`.
* `Afiliação` 1-1 (1 para 1) `CandidatoVoluntario`.
* `ONG` 1-* (1 para muitos) `Campanha`.
* `Recomendacao` liga `Voluntário` ↔ `ONG/Campanha`.

***

- Entrega corrigida conforme observação do primeiro bimestre:

***

### Sequencia de Telas

***
#### UC002 — Solicitar Afiliação

== 1. Tela Inicial — /afiliacao ==
* Apresenta informações sobre o processo de afiliação.
* Usuário clica em Solicitar Afiliação para iniciar.

### <img width="1024" height="1024" alt="tela1" src="https://github.com/user-attachments/assets/3f92a076-cc03-4ddc-b4f8-a75e1cb45f68" />

***

== 2. Formulário de Identificação — /afiliacao/solicitar ==
* O sistema coleta:
E-mail
CPF ou CNPJ
=== Validações ===
Formato do e-mail
Formato do CPF/CNPJ
Documento ou e-mail já cadastrados
=== Saídas ===
CPF → Identificação PF
CNPJ → Identificação PJ

<img width="1024" height="1024" alt="tela2" src="https://github.com/user-attachments/assets/ffd1f661-aac8-46d7-9070-9fdf597b7330" />

***

== 3A. Identificação PF — /afiliacao/identificacao-pf ==
(Usado apenas quando o documento é CPF)
=== Validações ===
Todos os campos obrigatórios

<img width="1024" height="1536" alt="tela10" src="https://github.com/user-attachments/assets/11941481-0cd3-4492-a74c-26b426dea2d4" />

***

== 3B. Identificação PJ — /afiliacao/identificacao-pj ==
(Usado apenas quando o documento é CNPJ)
Entradas:
Razão social
CNPJ
Endereço comercial
Representante legal (nome, CPF, e-mail)
=== Validações ===
CNPJ válido
CEP e UF válidos
Todos os campos obrigatórios
=== Saída ===
→ Avança para Documentos PJ

<img width="1024" height="1536" alt="tela4" src="https://github.com/user-attachments/assets/ff478966-1390-4f23-94a9-d1752ff07223" />

***

== 4. Documentos PJ — /afiliacao/documentos-pj ==
(Etapa obrigatória somente para CNPJ)
Entradas:
Upload das certidões negativas exigidas
=== Validações ===
Todas as certidões obrigatórias devem ser anexadas
=== Saída ===
→ Avança para Perfil

<img width="1024" height="1024" alt="tela5" src="https://github.com/user-attachments/assets/a0cae41b-863f-47f2-ba2f-e2b7be9719fe" />

***

== 5. Formulário de Perfil — /afiliacao/perfil ==
(Para CPF → vem direto da Identificação PF)
(Para CNPJ → chega após Documentos PJ)
Entradas:
Biografia
Habilidades
Interesses
=== Validações ===
Pelo menos 1 habilidade
Pelo menos 1 interesse
=== Saída ===
→ Avança para Termo de Compromisso

<img width="1024" height="1536" alt="tela6" src="https://github.com/user-attachments/assets/7d5ead63-0b5b-4224-b604-6171751b2eb9" />

***

== 6. Termo de Compromisso — /afiliacao/termo ==
O usuário deve ler e aceitar o termo.
=== Regras ===
Se recusar → processo encerrado, status permanece em RASCUNHO
Se aceitar → segue para validação de e-mail

<img width="1024" height="1024" alt="tela7" src="https://github.com/user-attachments/assets/be1fdf59-1f47-43c6-b07e-f1b47ba20ec8" />

***

== 7. Envio de E-mail de Validação — /afiliacao/confirmacao-email ==
O sistema:
Invalida tokens anteriores
Gera token com validade de 24h
Envia link de validação:
Também oferece opção de reenviar ao e-mail.

<img width="1024" height="1024" alt="tela8" src="https://github.com/user-attachments/assets/25bc2651-0700-4dfe-8303-10bb316da7af" />

***

== 8. Validação do E-mail — /afiliacao/validar-email ==
Ao clicar no link:
Token é validado
Status muda para AGUARDANDO_APROVACAO
Token é marcado como utilizado
Usuário é redirecionado para criar senha

<img width="1024" height="1024" alt="tela9" src="https://github.com/user-attachments/assets/6f52a82a-729c-448a-b521-ae9bed5a32d9" />

***

#### UC003 — Aprovar Afiliação
- Tela 1 – Pendências: filtros por texto, PF/PJ e período; lista candidatos em AG_APROVAÇÃO.
- Tela 2 – Detalhe do Candidato: Identificação (PF/PJ), Perfil, Documentos PJ, Histórico. Ações: Aprovar/Rejeitar.
- Tela 3 – Motivo de Rejeição: obrigatório → envia e-mail automático e volta às pendências.
- Tela 4 – Wizard de Recomendação: sugere ONG/Campanhas por perfil; aprovador pode editar.
- Tela 5 – Confirmação & Envio: gera CredencialAcesso e envia e-mails (credenciais e recomendações).
- Fluxo alternativo: sem recomendações → prossegue só com credenciais.


***

### Lista de Classes Candidatas

***

- Candidato
- Voluntário PF
- Voluntario PJ
- Perfil
- Habilidades
- Interesses
- EmailValidação
- Conta Acesso
- Termo de Compromisso
- Afiliacao
- Certidão
- Representante
- ONG
- Campanha
- Notificação
- Recomendação
- Aceite do Termo
- Itens de Aceite



