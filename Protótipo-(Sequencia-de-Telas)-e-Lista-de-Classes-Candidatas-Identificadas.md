- Esta entrega foi corrigida conforme observação do primeiro bimestre.

***

### Sequencia de Telas (Correção em andamento)

***
#### UC002 — Solicitar Afiliação

- Tela 1 – Início (Identificação curta)
Entradas: e-mail, CPF/CNPJ.
Validações: formato, duplicidade (e-mail/CPF/CNPJ).
Saída: Se PF → Tela 2 (Identificação PF). Se PJ → Tela 2 (Identificação PJ).
- Tela 2A – Identificação PF
Entradas: nome, sexo, data nasc., nacionalidade, endereço (CEP/UF/Logradouro), profissão.
Validações: obrigatórios, CEP/UF válidos, RN3 (antecedentes).
Saída: Tela 4 (Perfil).
- Tela 2B – Identificação PJ
Entradas: razão social, CNPJ, endereço comercial, representante legal (nome, CPF, e-mail).
Validações: CNPJ, obrigatórios, CEP/UF, vínculo representante.
Saída: Tela 3 (Documentos PJ).
- Tela 3 – Documentos PJ
Entradas: upload Certidões Negativas (tipos exigidos).
Validações: formato/tamanho e completude (todas obrigatórias) → Fluxo alternativo: bloquear avanço se faltar (FA: PJ sem certidões válidas).
Saída: Tela 4 (Perfil).
- Tela 4 – Perfil/Habilidades
Entradas: biografia, lista de habilidades e lista de interesses.
Validações: ao menos 1 habilidade e 1 interesse.
Saída: Tela 5 (Termo).
- Tela 5 – Termo de Compromisso
Ação: Aceitar ou Recusar.
Validações: aceite explícito.
Saída:
– Aceitar: Tela 6 (Validação de E-mail).
– Recusar: encerra (estado volta/permanece em RASCUNHO, sem usuário criado).
- Tela 6 – Validação de E-mail
Ação do sistema: enviar link com expiração 24h (RN2) e Reenviar.
Status: AG_VALIDAÇÃO.
Saída: Tela 7 quando confirmado.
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
- Voluntário
- Perfil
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



