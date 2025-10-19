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

| Classe          | Descrição                                                                                     |
|-----------------|------------------------------------------------------------------------------------------------|
| **Aprovacao**          | Registra a aprovação ou rejeição de candidatos realizada por um `RepresentanteRS`.           |
| **ProjetoSocial** | Representa o projeto social criado por uma ONG. Contém informações como `nome`, `descricao`, `areaAtuacao`, `status` (ativo, pendente, encerrado), `dataInicio`, `dataFim`, `orcamentoEstimado`, `metaVoluntarios`, entre outros. |
|  **ParticipacaoVoluntario** | Ponte entre o voluntário e o projeto, representando a inscrição ou participação. Inclui atributos como `dataInscricao`, `status` (pendente, aprovado, recusado, ativo, concluído), `horasDisponiveis`, `atividadesDesignadas`, etc. |
| **Doacao** | Registra doações feitas por usuários ou empresas para ONGs ou projetos. Possui atributos como `valor`, `tipo` (financeira ou material), `data`, `destinatario` (projeto ou ONG), e `status` (pendente, confirmado). |
| **Notificacao** | Responsável por enviar mensagens aos usuários sobre eventos do fluxo 2, como novos projetos, vagas de voluntariado, confirmações de doação, convites e feedbacks. |
| **Habilidade** | Representa habilidades ou competências declaradas por voluntários, como “ensino”, “construção”, “administração”, facilitando a correspondência entre projetos e voluntários. |
| **Disponibilidade** | Armazena a disponibilidade temporal dos voluntários (dias da semana, horários, períodos) para participação em projetos. |
| **RelatorioProjeto** | Gera e armazena informações de acompanhamento e métricas dos projetos: número de voluntários inscritos, total de doações recebidas, progresso das atividades, entre outros. |
| **FeedbackVoluntario** | Registra avaliações ou comentários de ONGs sobre voluntários e de voluntários sobre projetos, contribuindo para o histórico e reputação dentro da plataforma. |
| **MaterialDoacao** | Modela doações materiais (ex.: “cesta básica”, “roupas”, “computador”), contendo atributos como `descricao`, `quantidade`, `condicao`, `statusEntrega`. |
---
