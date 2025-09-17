# Listas de Classes Candidatas

Essa pagina contém as **Classes Candidatas** para os dois fluxos do sistema, identificadas através dos protótipos e cenários de uso.

---


# Fluxo 1 – Cadastro e Avaliação
**Classes Candidatas**

| Classe          | Descrição                                                                 |
|-----------------|---------------------------------------------------------------------------|
| **Usuario**     | Representa pessoas que acessam a plataforma. Possui dados como nome, email, senha, CPF/CNPJ, telefone e tipo de usuário. |
| **ONG**         | Representa organizações cadastradas. Possui dados institucionais, área de atuação, CNPJ, endereço e é responsável por divulgar projetos sociais. |
| **Avaliador**   | Usuário com função especial de validar cadastros de usuários e ONGs. Registra aprovações e rejeições. |
| **Recomendacao** | Ligada ao Avaliador, registra quando um avaliador recomenda ou aprova um usuário ou ONG. |
| **Notificacao** | Mensagens enviadas aos usuários após aprovação/rejeição, confirmação de cadastro, etc. |
| **GerenciadorSenha** | Tem como objetivo gerenciar a troca e validação de senhas dos usuários do sistema. |


---

# Fluxo 2 – Projetos e Voluntariado
**Classes Candidatas**

| Classe          | Descrição                                                                 |
|-----------------|---------------------------------------------------------------------------|
| **ProjetoSocial** | Representa os projetos criados pelas ONGs. Contém nome, descrição, área de impacto e status (ativo, pendente, encerrado). |
| **Voluntario**  | Usuários cadastrados como voluntários em projetos. Possuem informações sobre disponibilidade e habilidades. |
| **EmpresaParceira** | Empresas que apoiam projetos ou ONGs (patrocínio, doações, parcerias institucionais). |
| **Doacao**      | Registra doações feitas por usuários ou empresas para ONGs/projetos. Contém valor, tipo (financeira ou material) e data. |
| **Notificacao** | Mensagens enviadas aos usuários sobre novos projetos, doações recebidas ou oportunidades de voluntariado. |


