
***

## Diagrama de Domínio - Solicitar Afiliação - Revisado
- Todas as classes, seus atributos e relacionamentos.

Diagrama de Domínio da pagina anterior, apresentado novamente para melhor visualização com o MER.
<img width="1275" height="981" alt="Captura de Tela 2025-11-19 às 16 24 17" src="https://github.com/user-attachments/assets/b2ee49ff-458d-4f61-ac8e-2c425c839042" />

***

## Modelo Relacional - MER

***

### Modelo Conceitual
- As classes foram transformadas em entidades, com seus respectivos atributos e relacionamentos, e as cardinalidades foram melhor definidas.
<img width="2029" height="1472" alt="MER-RedeMaisSocial" src="https://github.com/user-attachments/assets/d05633b0-3958-45d6-83d4-f8e71500cc21" />

- Para melhor visualização abrir a imagem em uma nova janela.
***

### Modelo Lógico 
- Cada entidade do MER virou uma tabela, e todos os relacionamentos foram transformados em chaves primárias e estrangeiras.
<img width="2009" height="1686" alt="RedeMaisSocialLogico" src="https://github.com/user-attachments/assets/a5663702-d099-4083-aefe-34406bcdff1d" />

- Para melhor visualização abrir a imagem em uma nova janela.
***

### Script de construção do banco de dados exportado do MER
```sql
/* Script Rede Mais Social*/

CREATE TABLE Candidato (
    ID BIGINT PRIMARY KEY,
    cpfOucnpj VARCHAR(20) NOT NULL,
    email VARCHAR(20) NOT NULL,
    dataNascimento DATE,
    nacionalidade VARCHAR(20),
    enderecoResidencial VARCHAR(20),
    profissao VARCHAR(20),
    status VARCHAR(20),
    dataSolicitacao DATETIME NOT NULL,
    nome VARCHAR(50) NOT NULL,
    UNIQUE (cpfOucnpj, email)
);

CREATE TABLE ONG (
    FK_Candidato_ID BIGINT PRIMARY KEY,
    missao VARCHAR(20),
    cnpj VARCHAR(20) UNIQUE NOT NULL,
    razaoSocial VARCHAR(20),
    enderecoComercial VARCHAR(50),
    areaAtuacao VARCHAR(20)
);

CREATE TABLE voluntarioPJ (
    fk_Voluntario_fk_Candidato_ID BIGINT PRIMARY KEY,
    representante VARCHAR(50) NOT NULL
);

CREATE TABLE Voluntario (
    fk_Candidato_ID BIGINT PRIMARY KEY,
    tipo VARCHAR(20) NOT NULL
);

CREATE TABLE voluntarioPF (
    fk_Voluntario_fk_Candidato_ID BIGINT PRIMARY KEY,
    cpf VARCHAR(20) UNIQUE NOT NULL
);

CREATE TABLE Habilidades (
    ID BIGINT PRIMARY KEY,
    fk_Perfil_ID BIGINT NOT NULL,
    categoria VARCHAR(20) NOT NULL,
    nome VARCHAR(50) NOT NULL,
    nivel VARCHAR(20)
);

CREATE TABLE Perfil (
    ID BIGINT PRIMARY KEY,
    fk_Candidato_ID BIGINT NOT NULL,
    UNIQUE (fk_Candidato_ID)
);

CREATE TABLE Interesses (
    ID BIGINT PRIMARY KEY,
    fk_Perfil_ID BIGINT NOT NULL,
    categoria VARCHAR(20) NOT NULL,
    nome VARCHAR(50) NOT NULL,
    prioridade VARCHAR(20)
);

CREATE TABLE Necessidade (
    ID BIGINT PRIMARY KEY,
    fk_ONG_FK_Candidato_ID BIGINT NOT NULL,
    tipo VARCHAR(20) NOT NULL,
    descricao VARCHAR(50) NOT NULL,
    prioridade VARCHAR(20),
    dataNecessidade DATE
);

CREATE TABLE Capacidade (
    ID BIGINT PRIMARY KEY,
    fk_ONG_FK_Candidato_ID BIGINT NOT NULL,
    tipo VARCHAR(20) NOT NULL,
    descricao VARCHAR(50) NOT NULL,
    disponibilidade VARCHAR(20)
);

CREATE TABLE Afiliacao (
    ID BIGINT PRIMARY KEY,
    fk_RepresentanteRede_ID BIGINT,
    fk_Candidato_ID BIGINT UNIQUE NOT NULL,
    dataSolicitacao DATETIME NOT NULL,
    dataAprovacao DATETIME,
    status VARCHAR(20) NOT NULL,
    motivoRecusa VARCHAR(80)
);

CREATE TABLE TermoCompromisso (
    ID BIGINT PRIMARY KEY,
    fk_Candidato_ID BIGINT UNIQUE NOT NULL,
    conteudo VARCHAR(20) NOT NULL,
    versao VARCHAR(20) NOT NULL,
    dataAceite DATETIME NOT NULL
);

CREATE TABLE Certidao (
    ID BIGINT PRIMARY KEY,
    fk_ONG_FK_Candidato_ID BIGINT,
    fk_voluntarioPJ_fk_Voluntario_fk_Candidato_ID BIGINT,
    tipo VARCHAR(20) NOT NULL,
    dataEmissao DATE NOT NULL,
    dataValidade DATE,
    arquivo VARCHAR(20) NOT NULL,
    valido BOOLEAN DEFAULT TRUE,
    CHECK (
      (fk_ONG_FK_Candidato_ID IS NOT NULL AND fk_voluntarioPJ_fk_Voluntario_fk_Candidato_ID IS NULL)
      OR
      (fk_ONG_FK_Candidato_ID IS NULL AND fk_voluntarioPJ_fk_Voluntario_fk_Candidato_ID IS NOT NULL)
    )
);

CREATE TABLE EmailValidacao (
    ID BIGINT PRIMARY KEY,
    fk_Candidato_ID BIGINT NOT NULL,
    token VARCHAR(20) UNIQUE NOT NULL,
    dataEnvio DATETIME NOT NULL,
    dataExpiracao DATETIME NOT NULL,
    utilizado BOOLEAN DEFAULT FALSE
);

CREATE TABLE RepresentanteLegal (
    ID BIGINT PRIMARY KEY,
    fk_voluntarioPJ_fk_Voluntario_fk_Candidato_ID BIGINT UNIQUE NOT NULL,
    nome VARCHAR(50) NOT NULL,
    email VARCHAR(20) NOT NULL,
    cpf VARCHAR(20) NOT NULL,
    cargo VARCHAR(20)
);

CREATE TABLE ContaAcesso (
    ID BIGINT PRIMARY KEY,
    fk_Candidato_ID BIGINT NOT NULL,
    login VARCHAR(20) NOT NULL,
    senha VARCHAR(20) NOT NULL,
    dataCriacao DATETIME NOT NULL,
    ativo BOOLEAN DEFAULT TRUE,
    UNIQUE (login, fk_Candidato_ID)
);

CREATE TABLE RepresentanteRede (
    ID BIGINT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL,
    email VARCHAR(50) NOT NULL,
    matricula VARCHAR(20) NOT NULL,
    UNIQUE (matricula, email)
);

CREATE TABLE Campanha (
    ID BIGINT PRIMARY KEY,
    titulo VARCHAR(80) NOT NULL,
    descricao VARCHAR(80),
    dataInicio DATE NOT NULL,
    dataFim DATE,
    ativa BOOLEAN
);

CREATE TABLE Notificacao (
    ID BIGINT PRIMARY KEY,
    fk_Afiliacao_ID BIGINT NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    assunto VARCHAR(80) NOT NULL,
    mensagem VARCHAR(50),
    dataEnvio DATETIME NOT NULL,
    enviada BOOLEAN DEFAULT FALSE
);

CREATE TABLE Recomendacao (
    ID BIGINT PRIMARY KEY,
    fk_RepresentanteRede_ID BIGINT NOT NULL,
    fk_Candidato_ID BIGINT NOT NULL,
    dataRecomendacao DATETIME NOT NULL,
    observacao VARCHAR(50)
);

CREATE TABLE inclui (
    fk_Recomendacao_ID BIGINT NOT NULL,
    fk_Campanha_ID BIGINT NOT NULL,
    PRIMARY KEY (fk_Recomendacao_ID, fk_Campanha_ID)
);

CREATE TABLE tem (
    fk_Recomendacao_ID BIGINT NOT NULL,
    fk_ONG_FK_Candidato_ID BIGINT NOT NULL,
    PRIMARY KEY (fk_Recomendacao_ID, fk_ONG_FK_Candidato_ID)
);
 
ALTER TABLE ONG ADD CONSTRAINT FK_ONG_2
    FOREIGN KEY (FK_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE voluntarioPJ ADD CONSTRAINT FK_voluntarioPJ_2
    FOREIGN KEY (fk_Voluntario_fk_Candidato_ID)
    REFERENCES Voluntario (fk_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE Voluntario ADD CONSTRAINT FK_Voluntario_2
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE voluntarioPF ADD CONSTRAINT FK_voluntarioPF_2
    FOREIGN KEY (fk_Voluntario_fk_Candidato_ID)
    REFERENCES Voluntario (fk_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE Habilidades ADD CONSTRAINT FK_Habilidades_2
    FOREIGN KEY (fk_Perfil_ID)
    REFERENCES Perfil (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Perfil ADD CONSTRAINT FK_Perfil_2
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Interesses ADD CONSTRAINT FK_Interesses_2
    FOREIGN KEY (fk_Perfil_ID)
    REFERENCES Perfil (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Necessidade ADD CONSTRAINT FK_Necessidade_2
    FOREIGN KEY (fk_ONG_FK_Candidato_ID)
    REFERENCES ONG (FK_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE Capacidade ADD CONSTRAINT FK_Capacidade_2
    FOREIGN KEY (fk_ONG_FK_Candidato_ID)
    REFERENCES ONG (FK_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_2
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_3
    FOREIGN KEY (fk_RepresentanteRede_ID)
    REFERENCES RepresentanteRede (ID)
    ON DELETE SET NULL;
 
ALTER TABLE TermoCompromisso ADD CONSTRAINT FK_TermoCompromisso_2
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Certidao ADD CONSTRAINT FK_Certidao_2
    FOREIGN KEY (fk_ONG_FK_Candidato_ID)
    REFERENCES ONG (FK_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE Certidao ADD CONSTRAINT FK_Certidao_3
    FOREIGN KEY (fk_voluntarioPJ_fk_Voluntario_fk_Candidato_ID)
    REFERENCES voluntarioPJ (fk_Voluntario_fk_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE EmailValidacao ADD CONSTRAINT FK_EmailValidacao_2
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE RepresentanteLegal ADD CONSTRAINT FK_RepresentanteLegal_2
    FOREIGN KEY (fk_voluntarioPJ_fk_Voluntario_fk_Candidato_ID)
    REFERENCES voluntarioPJ (fk_Voluntario_fk_Candidato_ID)
    ON DELETE CASCADE;
 
ALTER TABLE ContaAcesso ADD CONSTRAINT FK_ContaAcesso_2
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Notificacao ADD CONSTRAINT FK_Notificacao_2
    FOREIGN KEY (fk_Afiliacao_ID)
    REFERENCES Afiliacao (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Recomendacao ADD CONSTRAINT FK_Recomendacao_2
    FOREIGN KEY (fk_RepresentanteRede_ID)
    REFERENCES RepresentanteRede (ID)
    ON DELETE CASCADE;
 
ALTER TABLE Recomendacao ADD CONSTRAINT FK_Recomendacao_3
    FOREIGN KEY (fk_Candidato_ID)
    REFERENCES Candidato (ID)
    ON DELETE CASCADE;
 
ALTER TABLE inclui ADD CONSTRAINT FK_inclui_1
    FOREIGN KEY (fk_Recomendacao_ID)
    REFERENCES Recomendacao (ID)
    ON DELETE RESTRICT;
 
ALTER TABLE inclui ADD CONSTRAINT FK_inclui_2
    FOREIGN KEY (fk_Campanha_ID)
    REFERENCES Campanha (ID)
    ON DELETE RESTRICT;
 
ALTER TABLE tem ADD CONSTRAINT FK_tem_1
    FOREIGN KEY (fk_Recomendacao_ID)
    REFERENCES Recomendacao (ID)
    ON DELETE RESTRICT;
 
ALTER TABLE tem ADD CONSTRAINT FK_tem_2
    FOREIGN KEY (fk_ONG_FK_Candidato_ID)
    REFERENCES ONG (FK_Candidato_ID)
    ON DELETE RESTRICT;
```

***

### Link do video explicativo: 
[[Projeto de Software - Fabyani Tiva Yan.mp4]](https://youtu.be/oGWLsElPkZE)