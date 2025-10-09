# Listas de Classes Candidatas

Essa pagina contém as **Classes Candidatas** para os dois fluxos do sistema, identificadas através dos protótipos e cenários de uso.

---


## 🔹Fluxo 1 – Cadastro e Avaliação (área azul do diagrama)

| Classe                 | Descrição                                                                                     |
|------------------------|------------------------------------------------------------------------------------------------|
| **Entidade**          | Representa pessoas ou organizações que se candidatam à plataforma. Possui dados pessoais ou jurídicos, como nome, CPF/CNPJ, e anexos de documentos. |
| **PessoaFisica** | Subclasse de `Entidade` que representa pessoas físicas. Possui uma Identificação (RG, CPF, Dados da pessoa).|
| **PessoaJuridica** | Subclasse de `Entidade` que representa pessoas jurídicas. Possui representante legal e documentos anexos. |
| **Aprovacao**          | Registra a aprovação ou rejeição de candidatos realizada por um `RepresentanteRS`.           |
| **Identificacao**      | Dados registrado da `PessoaFisica` como CPF, RG, nome.           |
| **Documento**          | Arquivos anexados a candidatos jurídicos, utilizados para comprovação.                        |

---

## 🔹Fluxo 2 – Projetos e Voluntariado (área verde do diagrama)

| Classe          | Descrição                                                                                     |
|-----------------|------------------------------------------------------------------------------------------------|
| **Usuario**     | Representa pessoas que acessam a plataforma após aprovação. Possui dados como nome, email, senha, CPF/CNPJ, telefone e tipo de usuário. |
| **Voluntario**  | Subclasse de `Usuario`, representa usuários que participam de projetos sociais com informações de disponibilidade e habilidades. |
| **ONG**         | Subclasse de `Usuario`, representa organizações que criam e divulgam projetos sociais.        |
| **ProjetoSocial** | Projetos criados por ONGs, com nome, descrição, área de impacto e status (ativo, pendente, encerrado). |
| **Doacao**      | Registra doações feitas por usuários ou empresas para ONGs/projetos. Contém valor, tipo (financeira ou material) e data. |
| **Notificacao** | Mensagens enviadas aos usuários sobre aprovações, novos projetos, doações recebidas ou oportunidades de voluntariado. |

---
