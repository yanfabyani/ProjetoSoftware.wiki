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

- Tela 1 – Início (Identificação curta)
Entradas: e-mail, CPF/CNPJ.
Validações: formato, duplicidade (e-mail/CPF/CNPJ).
* Saída: Se PF → Tela 2 (Identificação PF). Se PJ → Tela 2 (Identificação PJ).
- Tela 2A – Identificação PF
Entradas: nome, sexo, data nasc., nacionalidade, endereço (CEP/UF/Logradouro), profissão.
Validações: obrigatórios, CEP/UF válidos, RN3 (antecedentes).
* Saída: Tela 4 (Perfil).
- Tela 2B – Identificação PJ
Entradas: razão social, CNPJ, endereço comercial, representante legal (nome, CPF, e-mail).
Validações: CNPJ, obrigatórios, CEP/UF, vínculo representante.
* Saída: Tela 3 (Documentos PJ).
- Tela 3 – Documentos PJ
Entradas: upload Certidões Negativas (tipos exigidos).
Validações: formato/tamanho e completude (todas obrigatórias) → Fluxo alternativo: bloquear avanço se faltar (FA: PJ sem certidões válidas).
* Saída: Tela 4 (Perfil).
- Tela 4 – Perfil/Habilidades
Entradas: biografia, lista de habilidades e lista de interesses.
Validações: ao menos 1 habilidade e 1 interesse.
* Saída: Tela 5 (Termo).
- Tela 5 – Termo de Compromisso
Ação: Aceitar ou Recusar.
Validações: aceite explícito.
* Saída:
– Aceitar: Tela 6 (Validação de E-mail).
– Recusar: encerra (estado volta/permanece em RASCUNHO, sem usuário criado).
- Tela 6 – Validação de E-mail
Ação do sistema: enviar link com expiração 24h (RN2) e Reenviar.
Status: AG_VALIDAÇÃO.
* Saída: Tela 7 quando confirmado.
- Tela 7 – E-mail Validado
Ação: usuário clica no link.
Status: muda para AG_APROVAÇÃO (aguardando aprovação).
Fluxos alternativos visíveis nas telas:
E-mail já cadastrado → orientar “recuperação”.
Link expirado → Reenviar.
Falha envio de e-mail → Log + Reenvio.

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



