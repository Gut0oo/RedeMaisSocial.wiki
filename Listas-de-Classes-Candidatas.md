# Listas de Classes Candidatas

Essa pagina contém as **Classes Candidatas** para os dois fluxos do sistema, identificadas através dos protótipos e cenários de uso.

---


## 🔹Fluxo 1 – Cadastro e Avaliação
| Classe                 | Descrição                                                                                     |
|------------------------|------------------------------------------------------------------------------------------------|
| **Entidade**          | Representa pessoas ou organizações que se candidatam à plataforma. Possui dados pessoais ou jurídicos, como nome, CPF/CNPJ, e anexos de documentos. |
| **PessoaFisica** | Subclasse de `Entidade` que representa pessoas físicas. Possui uma Identificação (RG, CPF, Dados da pessoa).|
| **PessoaJuridica** | Subclasse de `Entidade` que representa pessoas jurídicas. Possui representante legal e documentos anexos. |
| **Representante**      | Subclasse de `PessoaFisica` que constará o representante da Empresa (`PessoaJuridica`).           |
| **Aprovacao**          | Registra a aprovação ou rejeição de candidatos realizada por um `RepresentanteRS`.           |
| **Identificacao**      | Dados registrado da `PessoaFisica` como CPF, RG, nome.     |
| **Certidoes**          | Certidões da entidade `PessoaJuridica` que contem seus *Comprovantes Documentais*.           |      
| **Documentos**          | Arquivos anexados a `Certidoes` utilizados para comprovação.                        |
| **TermosDeUso**        | Um contrato onde o candidato pode aceitar ou recusar. Caso aceite, continuará para a finalização do seu cadastro |

---

## 🔹Fluxo 2 – Projetos e Voluntariado

| Classe          | Descrição                                                                                     |
|-----------------|------------------------------------------------------------------------------------------------|
| **Usuario**     | Representa pessoas que acessam a plataforma após aprovação. Possui dados como nome, email, senha, CPF/CNPJ, telefone e tipo de usuário. |
| **Voluntario**  | Subclasse de `Usuario`, representa usuários que participam de projetos sociais com informações de disponibilidade e habilidades. |
| **ONG**         | Subclasse de `Usuario`, representa organizações que criam e divulgam projetos sociais.        |
| **ProjetoSocial** | Projetos criados por ONGs, com nome, descrição, área de impacto e status (ativo, pendente, encerrado). |
| **Doacao**      | Registra doações feitas por usuários ou empresas para ONGs/projetos. Contém valor, tipo (financeira ou material) e data. |
| **Notificacao** | Mensagens enviadas aos usuários sobre aprovações, novos projetos, doações recebidas ou oportunidades de voluntariado. |

---
