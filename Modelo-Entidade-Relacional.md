# 🔹Mapeamento de Objetos para o Modelo Relacional

<img width="1192" height="839" alt="image" src="https://github.com/user-attachments/assets/0aa827ec-1709-453a-92dc-bd8d66974019" />

---
# 🔹Script de Contrução do Banco de Dados

```sql
USE bdredemaissocial;
SELECT DATABASE();
CREATE TABLE IF NOT EXISTS `localizacao` (
  `idLocalizacao` INT NOT NULL AUTO_INCREMENT,
  `cep` VARCHAR(8) NOT NULL,
  `cidade` VARCHAR(45),
  `estado` VARCHAR(45),
  `pais` VARCHAR(45),
  `logradouro` VARCHAR(45),
  PRIMARY KEY (`idLocalizacao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `telefone` (
  `idTelefone` INT NOT NULL AUTO_INCREMENT,
  `numero` VARCHAR(15) NOT NULL,
  `tipo` VARCHAR(45) NOT NULL,
  `ddd` VARCHAR(3) NOT NULL,
  PRIMARY KEY (`idTelefone`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `contato` (
  `idContato` INT NOT NULL AUTO_INCREMENT,
  `localizacao_id` INT NOT NULL,
  `telefone_id` INT NOT NULL,
  PRIMARY KEY (`idContato`),
  FOREIGN KEY (`localizacao_id`) REFERENCES `localizacao`(`idLocalizacao`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  FOREIGN KEY (`telefone_id`) REFERENCES `telefone`(`idTelefone`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `entidade` (
  `idEntidade` INT NOT NULL AUTO_INCREMENT,
  `nome` VARCHAR(45) NOT NULL,
  `contato_id` INT NOT NULL,
  PRIMARY KEY (`idEntidade`),
  FOREIGN KEY (`contato_id`) REFERENCES `contato`(`idContato`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `identificacao` (
  `idIdentificacao` INT NOT NULL AUTO_INCREMENT,
  `idade` INT NOT NULL,
  `sexo` VARCHAR(45),
  `profissao` VARCHAR(45),
  `nacionalidade` VARCHAR(45) NOT NULL,
  `aniversario` DATE NOT NULL,
  PRIMARY KEY (`idIdentificacao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `formacao` (
  `idFormacao` INT NOT NULL AUTO_INCREMENT,
  `curso` VARCHAR(45),
  `faculdade` VARCHAR(45),
  `ano` INT,
  `status` VARCHAR(45),
  PRIMARY KEY (`idFormacao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `pessoa_fisica` (
  `cpf` VARCHAR(50) NOT NULL,
  `entidade_id` INT NOT NULL,
  `identificacao_id` INT NOT NULL,
  `formacao_id` INT NOT NULL,
  PRIMARY KEY (`cpf`),
  FOREIGN KEY (`entidade_id`) REFERENCES `entidade`(`idEntidade`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  FOREIGN KEY (`identificacao_id`) REFERENCES `identificacao`(`idIdentificacao`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  FOREIGN KEY (`formacao_id`) REFERENCES `formacao`(`idFormacao`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `certidoes` (
  `idCertidao` INT NOT NULL AUTO_INCREMENT,
  `tipoCertidao` VARCHAR(45),
  `orgaoEmissor` VARCHAR(45),
  `dataEmissao` DATE,
  `dataValidade` DATE,
  `status` ENUM('valida', 'expirada', 'pendente'),
  `arquivo_link` VARCHAR(200),
  PRIMARY KEY (`idCertidao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `empresa` (
  `idEmpresa` INT NOT NULL AUTO_INCREMENT,
  `razao_social` VARCHAR(45),
  `representante_legal_cpf` VARCHAR(50) NOT NULL,
  `certidao_id` INT NOT NULL,
  PRIMARY KEY (`idEmpresa`),
  FOREIGN KEY (`representante_legal_cpf`) REFERENCES `pessoa_fisica`(`cpf`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  FOREIGN KEY (`certidao_id`) REFERENCES `certidoes`(`idCertidao`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `pessoa_juridica` (
  `cnpj` VARCHAR(50) NOT NULL,
  `entidade_id` INT NOT NULL,
  `empresa_id` INT NOT NULL,
  PRIMARY KEY (`cnpj`),
  FOREIGN KEY (`entidade_id`) REFERENCES `entidade`(`idEntidade`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  FOREIGN KEY (`empresa_id`) REFERENCES `empresa`(`idEmpresa`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `habilidades` (
  `idHabilidade` INT NOT NULL AUTO_INCREMENT,
  `descricao` VARCHAR(100),
  PRIMARY KEY (`idHabilidade`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `interesses` (
  `idInteresse` INT NOT NULL AUTO_INCREMENT,
  `descricao` VARCHAR(100),
  PRIMARY KEY (`idInteresse`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `perfil` (
  `idPerfil` INT NOT NULL AUTO_INCREMENT,
  `habilidade_id` INT NOT NULL,
  `interesse_id` INT NOT NULL,
  PRIMARY KEY (`idPerfil`),
  FOREIGN KEY (`habilidade_id`) REFERENCES `habilidades`(`idHabilidade`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  FOREIGN KEY (`interesse_id`) REFERENCES `interesses`(`idInteresse`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `termo_de_uso` (
  `idTermo` INT NOT NULL AUTO_INCREMENT,
  `texto` VARCHAR(200),
  `data_publicacao` DATE,
  `versao` VARCHAR(45),
  PRIMARY KEY (`idTermo`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `consentimento` (
  `idConsentimento` INT NOT NULL AUTO_INCREMENT,
  `aceito` TINYINT,
  `data` DATE,
  `termo_id` INT NOT NULL,
  PRIMARY KEY (`idConsentimento`),
  FOREIGN KEY (`termo_id`) REFERENCES `termo_de_uso`(`idTermo`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `candidato` (
  `idCandidato` INT NOT NULL AUTO_INCREMENT,
  `status` VARCHAR(45) NOT NULL,
  `pessoa_fisica_cpf` VARCHAR(50) NOT NULL,
  `perfil_id` INT NOT NULL,
  `pessoa_juridica_cnpj` VARCHAR(50) NOT NULL,
  `consentimento_id` INT NOT NULL,
  PRIMARY KEY (`idCandidato`),
  FOREIGN KEY (`pessoa_fisica_cpf`) REFERENCES `pessoa_fisica`(`cpf`),
  FOREIGN KEY (`perfil_id`) REFERENCES `perfil`(`idPerfil`),
  FOREIGN KEY (`pessoa_juridica_cnpj`) REFERENCES `pessoa_juridica`(`cnpj`),
  FOREIGN KEY (`consentimento_id`) REFERENCES `consentimento`(`idConsentimento`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `voluntario` (
  `idVoluntario` INT NOT NULL AUTO_INCREMENT,
  `pessoa_fisica_cpf` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`idVoluntario`),
  FOREIGN KEY (`pessoa_fisica_cpf`) REFERENCES `pessoa_fisica`(`cpf`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `ong` (
  `idONG` INT NOT NULL AUTO_INCREMENT,
  `pessoa_juridica_cnpj` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`idONG`),
  FOREIGN KEY (`pessoa_juridica_cnpj`) REFERENCES `pessoa_juridica`(`cnpj`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `campanha` (
  `idCampanha` INT NOT NULL AUTO_INCREMENT,
  `nome` VARCHAR(45),
  `descricao` VARCHAR(100),
  `data_ini` DATE,
  `data_fim` DATE,
  `ong_id` INT NOT NULL,
  PRIMARY KEY (`idCampanha`),
  FOREIGN KEY (`ong_id`) REFERENCES `ong`(`idONG`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `vaga` (
  `idVaga` INT NOT NULL AUTO_INCREMENT,
  `descricao` VARCHAR(100),
  `requisitos` VARCHAR(100),
  `campanha_id` INT NOT NULL,
  PRIMARY KEY (`idVaga`),
  FOREIGN KEY (`campanha_id`) REFERENCES `campanha`(`idCampanha`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `relatorio` (
  `idRelatorio` INT NOT NULL AUTO_INCREMENT,
  `texto` VARCHAR(100),
  `data` DATE,
  `campanha_id` INT NOT NULL,
  PRIMARY KEY (`idRelatorio`),
  FOREIGN KEY (`campanha_id`) REFERENCES `campanha`(`idCampanha`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `feedback` (
  `idFeedback` INT NOT NULL AUTO_INCREMENT,
  `descricao` VARCHAR(100),
  `ong_id` INT NOT NULL,
  `voluntario_id` INT NOT NULL,
  PRIMARY KEY (`idFeedback`),
  FOREIGN KEY (`ong_id`) REFERENCES `ong`(`idONG`),
  FOREIGN KEY (`voluntario_id`) REFERENCES `voluntario`(`idVoluntario`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `doador` (
  `idDoador` INT NOT NULL AUTO_INCREMENT,
  `tipo` ENUM('FISICA', 'JURIDICA') NOT NULL,
  `pessoa_juridica_cnpj` VARCHAR(50),
  `pessoa_fisica_cpf` VARCHAR(50),
  PRIMARY KEY (`idDoador`),
  FOREIGN KEY (`pessoa_juridica_cnpj`) REFERENCES `pessoa_juridica`(`cnpj`),
  FOREIGN KEY (`pessoa_fisica_cpf`) REFERENCES `pessoa_fisica`(`cpf`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `doacao` (
  `idDoacao` INT NOT NULL AUTO_INCREMENT,
  `tipo` ENUM('FINANCEIRO', 'MATERIAL') NOT NULL,
  `descricao` VARCHAR(100),
  `valor` DECIMAL(10,2) NOT NULL,
  `data` DATE NOT NULL,
  `campanha_id` INT NOT NULL,
  `doador_id` INT NOT NULL,
  PRIMARY KEY (`idDoacao`),
  FOREIGN KEY (`campanha_id`) REFERENCES `campanha`(`idCampanha`),
  FOREIGN KEY (`doador_id`) REFERENCES `doador`(`idDoador`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `RepresentanteAfiliacao` (
    `id_representante_afiliacao` INT NOT NULL AUTO_INCREMENT,
    `nome` VARCHAR(150) NOT NULL,
    `email` VARCHAR(150),
    `telefone` VARCHAR(20),
    `dados` JSON,
    PRIMARY KEY (`id_representante_afiliacao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `Afiliacao` (
    `id_afiliacao` INT NOT NULL AUTO_INCREMENT,
    `id_candidato` INT NOT NULL,
    `id_representante_afiliacao` INT NOT NULL,
    `data_solicitacao` DATE DEFAULT (CURRENT_DATE),
    `data_decisao` DATE,
    `status` ENUM('PENDENTE', 'EM_ANALISE', 'APROVADO', 'REJEITADO', 'RECOMENDADO') DEFAULT 'PENDENTE',
    `motivo` TEXT,
    PRIMARY KEY (`id_afiliacao`),
    FOREIGN KEY (`id_candidato`) REFERENCES `candidato`(`idCandidato`),
    FOREIGN KEY (`id_representante_afiliacao`) REFERENCES `RepresentanteAfiliacao`(`id_representante_afiliacao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `Recomendacao` (
    `id_recomendacao` INT NOT NULL AUTO_INCREMENT,
    `id_candidato` INT NOT NULL,
    `id_vaga` INT NOT NULL,
    `id_afiliacao` INT,
    `data_recomendacao` DATE DEFAULT (CURRENT_DATE),
    `comentario` TEXT,
    `status` ENUM('AGUARDANDO', 'ACEITA', 'RECUSADA') DEFAULT 'AGUARDANDO',
    PRIMARY KEY (`id_recomendacao`),
    FOREIGN KEY (`id_candidato`) REFERENCES `candidato`(`idCandidato`),
    FOREIGN KEY (`id_vaga`) REFERENCES `vaga`(`idVaga`),
    FOREIGN KEY (`id_afiliacao`) REFERENCES `Afiliacao`(`id_afiliacao`)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS `Aprovacao` (
  `id_aprovacao` INT NOT NULL AUTO_INCREMENT,
  `id_afiliacao` INT NOT NULL,
  `id_representante_afiliacao` INT NOT NULL,
  `id_candidato` INT NOT NULL,
  `status` ENUM('PENDENTE', 'APROVADO', 'REJEITADO') DEFAULT 'PENDENTE',
  `data` DATE DEFAULT (CURRENT_DATE),
  PRIMARY KEY (`id_aprovacao`),
  FOREIGN KEY (`id_afiliacao`) REFERENCES `Afiliacao`(`id_afiliacao`),
  FOREIGN KEY (`id_representante_afiliacao`) REFERENCES `RepresentanteAfiliacao`(`id_representante_afiliacao`),
  FOREIGN KEY (`id_candidato`) REFERENCES `Candidato`(`idCandidato`)
) ENGINE=InnoDB;
```

---
# 🔹MySQL WorkBench Pronto
<img width="1915" height="1025" alt="image" src="https://github.com/user-attachments/assets/411b85f6-a148-480c-81be-71e084cddb3e" />
