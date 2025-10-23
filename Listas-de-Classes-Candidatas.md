# Listas de Classes Candidatas

Essa pagina contém as **Classes Candidatas** para os dois fluxos do sistema, identificadas através dos protótipos e cenários de uso.

---


## 🔹Fluxo 1 – Cadastro e Avaliação
| **Classe** | **Descrição** |
|-------------|----------------|
| **Entidade** | Representa pessoas ou organizações cadastradas na plataforma. Possui dados pessoais ou jurídicos, como nome, CPF/CNPJ e documentos anexos. |
| **PessoaFisica** | Subclasse de `Entidade` que representa indivíduos. Possui uma `Identificacao` (RG, CPF e outros dados pessoais). |
| **PessoaJuridica** | Subclasse de `Entidade` que representa empresas ou organizações. Possui um representante legal e documentos anexos. |
| **Candidato** | Representa uma `PessoaFisica` cadastrada para participar de processos seletivos. Contém informações como `Formacao`, `Perfil`, `Habilidade`, `Interesses` e aceite dos `TermosDeUso`. |
| **Empresa** | Representa uma `PessoaJuridica` cadastrada na plataforma. Está associada a `Certidoes` e disponibiliza serviços ou vagas. |
| **Formacao** | Armazena informações educacionais da `PessoaFisica` ou `Candidato`, como curso, instituição, ano de conclusão e status. |
| **Perfil** | Contém dados gerais do `Candidato`, como informações pessoais, profissionais, área de atuação e objetivos. |
| **Habilidade** | Representa as competências e aptidões do `Candidato` registradas em seu `Perfil` (ex.: comunicação, programação, liderança). |
| **Interesses** | Indica as áreas ou cargos de interesse do `Candidato`, vinculados ao seu `Perfil`. |
| **Contato** | Armazena informações de contato da `Entidade`, como email, telefones e redes sociais. |
| **Localizacao** | Define o endereço ou posição geográfica da `Entidade`, com atributos como CEP, cidade, país e logradouro. |
| **Telefone** | Registra números de telefone associados ao `Contato`, incluindo tipo (celular, fixo, comercial) e DDD. |
| **Identificacao** | Armazena dados de identificação da `PessoaFisica`, como CPF, RG, nome completo, nacionalidade e data de nascimento. |
| **Certidoes** | Documentos comprobatórios da `PessoaJuridica`, como certidões negativas e comprovantes de regularidade. |
| **TermosDeUso** | Contrato digital que o `Candidato` deve aceitar ou recusar. Caso aceite, o cadastro é finalizado e validado no sistema. |

---

## 🔹Fluxo 2 – Projetos e Voluntariado

| Classe | Descrição |
|---------|------------|
| **ONG** | Representa uma organização cadastrada na plataforma, responsável por criar campanhas, oferecer vagas e gerenciar voluntários. Atributo: `+dados`. |
| **RepresentanteONG** | Representa oficialmente a ONG dentro da plataforma. Atua na administração das campanhas, vagas e relatórios. Atributo: `+dados`. |
| **Campanha** | Representa um projeto social promovido por uma ONG. Armazena informações da campanha e gerencia doações e relatórios. Atributo: `+dados`. |
| **Relatorio** | Armazena informações e resultados das campanhas, servindo como registro de atividades e prestação de contas. Atributo: `+texto`. |
| **Doacao** | Representa uma doação feita a uma campanha, controlando seu status (pendente, recebida, entregue). Atributo: `+status`. |
| **MaterialDoacao** | Representa os itens ou recursos doados em uma campanha. Atributos: `+quantidade`, `+itens`. |
| **Vaga** | Representa uma oportunidade de voluntariado dentro de uma campanha. Atributo: `+dados`. |
| **Validacao** | Responsável por validar se o voluntario é adequado para o serviço da vaga. Atributo: `+dados`. |
| **Recomendacao** | Relaciona voluntários com vagas compatíveis, auxiliando na indicação de oportunidades adequadas. |
| **ValidaçãoVoluntarioONG** | direcionará os candidados adequados para a campanha escolhida pela ONG. |
| **Voluntario** | Representa o usuário que realiza trabalhos voluntários na plataforma. Armazena dados e está associado a campanhas, notificações e feedbacks. Atributo: `+dados`. |
| **Afiliacao** | Controla o status do processo (pendente, aprovado, rejeitado). Atributos: `+dados`, `+status`. |
| **RepresentanteAfiliacao** | Pessoa responsável por avaliar e gerenciar solicitações de afiliação dentro do sistema. |
| **Aprovacao** | Registra o resultado do processo de afiliação, indicando o status e data de envio da decisão. Atributos: `+envio`, `+status`. |
| **Feedback** | Facilita a troca de mensagens e avaliações entre ONG e voluntário/candidato. Atributo: `+descrição`. |
| **Notificacao** | Informa os usuários sobre eventos e atualizações (aprovações, rejeições, vagas, feedbacks). |
| **Rejeicao/Aprovacao** | Subclasse de Notificação que informa o resultado de um processo de afiliação. Atributos: `+status`, `+texto`. |
| **AvisoVagas** | Subclasse de Notificação que informa voluntários sobre novas vagas de voluntariado. Atributo: `+texto`. |
