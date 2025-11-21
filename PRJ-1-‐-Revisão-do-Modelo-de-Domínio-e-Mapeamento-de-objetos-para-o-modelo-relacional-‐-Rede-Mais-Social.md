
***

## Diagrama de Domínio - Solicitar Afiliação - Revisado
- Todas as classes, seus atributos e relacionamentos.

Diagrama de Domínio:

- Diagrama da primeira entrega:

<img width="1263" height="977" alt="image" src="https://github.com/user-attachments/assets/9b2f03e4-e0b8-422c-a131-6fb3336c83c7" />

- Diagrama corrigido e somente para o caso UC002:
<img width="1288" height="984" alt="image" src="https://github.com/user-attachments/assets/9dd22f16-06fb-40ea-ba5e-ee855adfcd0e" />
- Corrigido os pontos informados no feedback (classes, atributos, associações)

***

## Modelo Relacional - MER

***

### Modelo Conceitual
- As classes foram transformadas em entidades, com seus respectivos atributos e relacionamentos, e as cardinalidades foram melhor definidas.
<img width="2029" height="1472" alt="MER-RedeMaisSocial" src="https://github.com/user-attachments/assets/d05633b0-3958-45d6-83d4-f8e71500cc21" />

- Para melhor visualização abrir a imagem em uma nova janela.

- MER do dominio corrigido:

<img width="1002" height="780" alt="image" src="https://github.com/user-attachments/assets/4bc5d351-4b64-44e0-9a96-1002b030ae36" />


***

### Script de construção do banco de dados exportado do MER (corrigido)

```sql
-- Criação da Entidade Principal
CREATE TABLE CANDIDATO (
    id INT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    cpfOuCnpj VARCHAR(18) UNIQUE,
    email VARCHAR(255) UNIQUE NOT NULL,
    dataNascimento DATE,
    nacionalidade VARCHAR(100),
    enderecoResidencial VARCHAR(255),
    profissao VARCHAR(100)
);

-- Tabela de Herança: Voluntário Pessoa Física (PF)
-- Usa o id do Candidato como PK e FK
CREATE TABLE VOLUNTARIO_PF (
    id_candidato INT PRIMARY KEY,
    cpf VARCHAR(14) UNIQUE,
    formacao VARCHAR(100),
    FOREIGN KEY (id_candidato) REFERENCES CANDIDATO(id)
);

-- Tabela de Entidade Independente: Representante Legal
CREATE TABLE REPRESENTANTE_LEGAL (
    cpf VARCHAR(14) PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    cargo VARCHAR(100),
    enderecoComercial VARCHAR(255)
);

-- Tabela de Herança: Voluntário Pessoa Jurídica (PJ)
-- Relacionamento N:1 com RepresentanteLegal (representadoPor)
CREATE TABLE VOLUNTARIO_PJ (
    id_candidato INT PRIMARY KEY,
    cnpj VARCHAR(18) UNIQUE,
    representante DATE, -- Não está claro se é a data do representante ou um campo de string
    data DATE,
    cpf_representante_legal VARCHAR(14),
    FOREIGN KEY (id_candidato) REFERENCES CANDIDATO(id),
    FOREIGN KEY (cpf_representante_legal) REFERENCES REPRESENTANTE_LEGAL(cpf)
);

-- Tabela de Afiliacao (Relacionamento 1:1 com Candidato)
CREATE TABLE AFILIACAO (
    id_candidato INT PRIMARY KEY, -- Usa o id do Candidato como PK/FK para garantir 1:1
    dataSolicitacao DATETIME NOT NULL,
    dataAprovacao DATETIME,
    status VARCHAR(50),
    motivoRecusa VARCHAR(255),
    FOREIGN KEY (id_candidato) REFERENCES CANDIDATO(id)
);

-- Tabela de ContaAcesso (Relacionamento 1:1 com Afiliacao)
CREATE TABLE CONTA_ACESSO (
    id_afiliacao INT PRIMARY KEY, -- Usa o id da Afiliacao (que é o id do Candidato) como PK/FK
    login VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL,
    dataCriacao DATETIME NOT NULL,
    ativo BOOLEAN,
    FOREIGN KEY (id_afiliacao) REFERENCES AFILIACAO(id_candidato)
);

-- Tabela de EmailValidacao (Relacionamento 0..1 com Afiliacao)
CREATE TABLE EMAIL_VALIDACAO (
    token VARCHAR(255) PRIMARY KEY,
    id_afiliacao INT UNIQUE NOT NULL, -- FK de Afiliacao. UNIQUE garante 0..1
    dataEnvio DATETIME,
    dataExpiracao DATETIME,
    utilizado BOOLEAN,
    FOREIGN KEY (id_afiliacao) REFERENCES AFILIACAO(id_candidato)
);

-- Tabela de TermoCompromisso (Entidade Principal)
CREATE TABLE TERMO_COMPROMISSO (
    versao VARCHAR(50) PRIMARY KEY,
    conteudo TEXT,
    creationDateTime DATETIME,
    data DATE
);

-- Tabela de ItemTermo (Relacionamento N:1 com TermoCompromisso)
CREATE TABLE ITEM_TERMO (
    id INT PRIMARY KEY AUTO_INCREMENT, -- Chave sintética para garantir PK
    descricao VARCHAR(255),
    ordem INT,
    versao_termo VARCHAR(50) NOT NULL,
    FOREIGN KEY (versao_termo) REFERENCES TERMO_COMPROMISSO(versao)
);

-- Tabela de ItemAceiteTermo (Relacionamento N:1 com TermoCompromisso)
CREATE TABLE ITEM_ACEITE_TERMO (
    id INT PRIMARY KEY AUTO_INCREMENT,
    aceite BOOLEAN,
    versao_termo VARCHAR(50) NOT NULL,
    FOREIGN KEY (versao_termo) REFERENCES TERMO_COMPROMISSO(versao)
);

-- Tabela de Aceite (Relacionamento N:1 com TermoCompromisso e Afiliacao)
CREATE TABLE ACEITE_AFILIACAO_TERMO (
    id_afiliacao INT NOT NULL,
    versao_termo VARCHAR(50) NOT NULL,
    -- Aqui poderiam ir os detalhes do aceite, se necessário.
    PRIMARY KEY (id_afiliacao, versao_termo), -- Chave composta
    FOREIGN KEY (id_afiliacao) REFERENCES AFILIACAO(id_candidato),
    FOREIGN KEY (versao_termo) REFERENCES TERMO_COMPROMISSO(versao)
);

-- Tabela de Perfil (Relacionamento N:1 com Candidato)
CREATE TABLE PERFIL (
    id INT PRIMARY KEY AUTO_INCREMENT, -- Chave sintética
    id_candidato INT NOT NULL,
    data DATETIME NOT NULL,
    status VARCHAR(50),
    FOREIGN KEY (id_candidato) REFERENCES CANDIDATO(id)
);

-- Tabela de Habilidade (Relacionamento N:1 com Perfil)
CREATE TABLE HABILIDADE (
    id_perfil INT NOT NULL,
    nome VARCHAR(100) NOT NULL,
    nivel VARCHAR(50),
    PRIMARY KEY (id_perfil, nome), -- Chave composta
    FOREIGN KEY (id_perfil) REFERENCES PERFIL(id)
);

-- Tabela de Interesse (Relacionamento N:1 com Perfil)
CREATE TABLE INTERESSE (
    id_perfil INT NOT NULL,
    nome VARCHAR(100) NOT NULL,
    prioridade INT,
    PRIMARY KEY (id_perfil, nome), 
    FOREIGN KEY (id_perfil) REFERENCES PERFIL(id)
);

-- Tabela de Certidao (Relacionamento N:1 com Perfil)
CREATE TABLE CERTIDAO (
    id_perfil INT NOT NULL,
    tipo VARCHAR(100) NOT NULL,
    dataEmissao DATE,
    dataValidade DATE,
    arquivo VARCHAR(255),
    valido BOOLEAN,
    PRIMARY KEY (id_perfil, tipo), 
    FOREIGN KEY (id_perfil) REFERENCES PERFIL(id)
);
```

***

### Link do video explicativo: 
[[Projeto de Software - Fabyani Tiva Yan.mp4]](https://youtu.be/oGWLsElPkZE)