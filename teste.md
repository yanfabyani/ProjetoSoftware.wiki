# Fluxos de Telas – Rede Mais Social

Este documento resume o fluxo atual das principais telas Thymeleaf encontradas nos pacotes `afiliacao` e `auth`, facilitando o registro na wiki. As informações foram levantadas a partir dos controladores de `com.example.demo.web` e dos templates em `src/main/resources/templates`.

---

## 1. Visão Geral das Rotas

| Rota | Template | Objetivo | Próximo passo padrão |
| --- | --- | --- | --- |
| `/afiliacao` | `afiliacao/inicial.html` | Tela de entrada com CTA para afiliação ou login | `/afiliacao/solicitar` ou `/auth/login` |
| `/afiliacao/solicitar` | `afiliacao/escolher-tipo.html` | Usuário escolhe PF ou PJ | `/afiliacao/solicitar/pf` ou `/afiliacao/solicitar/pj` |
| `/afiliacao/solicitar/pf` | `afiliacao/formulario-pf.html` | Captura dados pessoais do voluntário PF | `/afiliacao/perfil?pessoaId=...` |
| `/afiliacao/solicitar/pj` | `afiliacao/formulario-pj.html` | Captura dados da organização voluntária PJ | `/afiliacao/certidao?pessoaId=...` |
| `/afiliacao/certidao` | `afiliacao/certidao.html` | PJ envia certidões | `/afiliacao/perfil?pessoaId=...` |
| `/afiliacao/perfil` | `afiliacao/formulario-perfil.html` | Habilidades e interesses | `/afiliacao/termo?pessoaId=...` |
| `/afiliacao/termo` | `afiliacao/termo-compromisso.html` | Aceite do termo | `/afiliacao/confirmacao-email?pessoaId=...` |
| `/afiliacao/confirmacao-email` | `afiliacao/confirmacao-email.html` | Notifica disparo do e-mail | `/auth/status` após login |
| `/afiliacao/validar-email?token=...` | `afiliacao/validacao-email.html` | Usuario confirma o token enviado | Redirecionamentos manuais |
| `/auth/login` | `auth/login.html` | Login com modal “Esqueci minha senha” | `/auth/status` ou rota informada |
| `/auth/cadastro` | `auth/cadastro.html` | Criação da conta de acesso | `/auth/login?email=...` |
| `/auth/status` | `auth/status.html` | Mostra status “aguardando aprovação” | `/afiliacao` ou `/auth/logout` |
| `/auth/redefinir-senha` | `auth/redefinir-senha.html` | Redefinição manual via token | `/auth/senha-redefinida` |

---

## 2. Fluxo de Entrada e Decisão

1. **Tela inicial (`/afiliacao`)**: apresenta dois caminhos.
   - `Solicitar Afiliação` leva ao seletor de tipo (`/afiliacao/solicitar`).
   - `Já tenho cadastro` direciona direto para `/auth/login?redirect=/afiliacao/solicitar`, garantindo que usuários autenticados retornem para a seleção de fluxo caso necessário.
2. **Seletor de tipo (`/afiliacao/solicitar`)**: usuário escolhe entre PF ou PJ. Há link de volta para a tela inicial.

---

## 3. Fluxo para novo voluntário PF

1. **Formulário PF (`/afiliacao/solicitar/pf`)**:
   - Controller valida campos obrigatórios.  
   - Antes de salvar, há verificação por e-mail (`PessoaRepository.findByEmail`) e por CPF (`VoluntarioPFRepository.findByCpf`).  
   - Se já existir pessoa com conta, ocorre **desvio automático** para `/auth/login?email=...`. Se houver afiliação sem conta de acesso, o fluxo desvia para `/auth/cadastro?email=...`.
2. **Perfil (`/afiliacao/perfil`)**:
   - Recebe `pessoaId` via flash ou query string.
   - Usuário lista habilidades e interesses (uma entrada por linha).  
   - Nova validação garante ao menos um item em cada lista.
3. **Termo (`/afiliacao/termo`)**:
   - Mostra termo atual via `ControllerAfiliacao`.
   - Se o usuário recusa, o status da pessoa vai para `BLOQUEADO` e a tela mostra mensagem.
   - Aceitando, o sistema registra o aceite e envia e-mail de validação.
4. **Confirmação de e-mail (`/afiliacao/confirmacao-email`)**:
   - Exibe para qual e-mail foi enviado o link de validação.
5. **Validação (`/afiliacao/validar-email?token=...`)**:
   - Quando o link é acessado e o token é válido, o status muda para `AGUARDANDO_APROVACAO`.  
   - A tela informa sucesso ou erro e o usuário deve seguir manualmente para login/status.

---

## 4. Fluxo para novo voluntário PJ

O caminho se assemelha ao de PF, com etapas extras:

1. **Formulário PJ (`/afiliacao/solicitar/pj`)**:
   - Verificação de e-mail (pessoa já existente) e CNPJ (`VoluntarioPJRepository.findByCnpj`).  
   - Desvio para login/cadastro reaproveita o mesmo método auxiliar `tratarPessoaExistente`.
2. **Upload de certidão (`/afiliacao/certidao`)**:
   - Lista fixa de opções (`Certidão Negativa Federal`, `Trabalhista`, etc.) carregada pelo controller.
   - Ao escolher, segue para o formulário de perfil.
3. **Perfil, Termo, Confirmar e Validar e-mail**: iguais ao fluxo PF.

---

## 5. Fluxo para usuários já cadastrados

1. **Acesso pelo CTA “Já tenho cadastro” ou por qualquer tentativa de reenvio de formulário**:
   - Sempre que um e-mail/CPF/CNPJ já existe com conta ativa, o controller mostra mensagem (“Já existe cadastro... Faça login.”) via `RedirectAttributes` e envia para `/auth/login` com o e-mail preenchido e `redirect=/auth/status`.
   - Se existe afiliação aprovada mas **sem conta de acesso**, o desvio vai para `/auth/cadastro`, preservando o e-mail e o redirect.
2. **Tela de login (`auth/login.html`)**:
   - Formulário para e-mail/senha com botão voltar à tela inicial.
   - Link **“Esqueci minha senha”** abre modal com formulário AJAX que chama `POST /auth/recuperar-senha`. A resposta JSON mostra feedback e fecha o modal após 3 s em caso de sucesso.
   - Após autenticação, a sessão recebe `pessoaId`, `pessoaEmail` e `pessoaNome` e o usuário é redirecionado para a rota indicada pelo hidden `redirect` (padrão `/auth/status`).
3. **Tela de cadastro de conta (`auth/cadastro.html`)**:
   - Valida confirmação de senha e tamanho mínimo.
   - Caso a pessoa não seja encontrada, apresenta erro solicitando completar a afiliação primeiro.
   - Após criar senha, redireciona automaticamente de volta para o login com o e-mail pronto.

---

## 6. Fluxo pós-login e acompanhamento

1. **Status (`/auth/status`)**:
   - Mostra badge “Aguardando aprovação” e destaca o e-mail em análise.
   - Há botão para voltar ao início e outro para logout.
2. **Logout (`/auth/logout`)**:
   - Invalida a sessão e leva de volta ao login.
3. **Recuperação de senha**:
   - O modal do login envia uma solicitação para `POST /auth/recuperar-senha`, que hoje responde fixamente com sucesso (stub).  
   - Existe o fluxo de redefinição (`/auth/redefinir-senha?token=...`) e a tela final `auth/senha-redefinida.html`, embora ainda em modo simulado.

---

## 7. Resumo das Quebras de Fluxo Automáticas

| Situação detectada | Mensagem exibida | Redirecionamento |
| --- | --- | --- |
| E-mail já cadastrado com conta de acesso | “Já existe cadastro com este e-mail. Faça login para continuar.” | `/auth/login?email=...&redirect=/auth/status` |
| E-mail com afiliação mas sem conta | “Você já possui um registro de afiliação, mas falta criar sua conta de acesso.” | `/auth/cadastro?email=...&redirect=/auth/status` |
| CPF (PF) já cadastrado | “Já existe cadastro com este CPF. Faça login.” | `/auth/login?...` |
| CPF sem conta | “Já existe cadastro com este CPF, mas falta criar sua conta.” | `/auth/cadastro?...` |
| CNPJ (PJ) já cadastrado | “Já existe cadastro com este CNPJ. Faça login.” | `/auth/login?...` |
| CNPJ sem conta | “Já existe cadastro com este CNPJ, mas falta criar sua conta.” | `/auth/cadastro?...` |
| Termo não aceito | “Processo de afiliação encerrado...” | Usuário permanece em `/afiliacao/termo` até aceitar |

Com estas referências é possível reproduzir o fluxo completo na wiki, conectando cada tela às condições de entrada, validações e desvios aplicados pelo backend.
