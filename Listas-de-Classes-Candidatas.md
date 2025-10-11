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
| **ProjetoSocial** | Representa o projeto social criado por uma ONG. Contém informações como `nome`, `descricao`, `areaAtuacao`, `status` (ativo, pendente, encerrado), `dataInicio`, `dataFim`, `orcamentoEstimado`, `metaVoluntarios`, entre outros. |
|  **ParticipacaoVoluntario** | Ponte entre o voluntário e o projeto, representando a inscrição ou participação. Inclui atributos como `dataInscricao`, `status` (pendente, aprovado, recusado, ativo, concluído), `horasDisponiveis`, `atividadesDesignadas`, etc. |
| **Doacao** | Registra doações feitas por usuários ou empresas para ONGs ou projetos. Possui atributos como `valor`, `tipo` (financeira ou material), `data`, `destinatario` (projeto ou ONG), e `status` (pendente, confirmado). |
| **Notificacao** | Responsável por enviar mensagens aos usuários sobre eventos do fluxo 2, como novos projetos, vagas de voluntariado, confirmações de doação, convites e feedbacks. |
| **Habilidade** | Representa habilidades ou competências declaradas por voluntários, como “ensino”, “construção”, “administração”, facilitando a correspondência entre projetos e voluntários. |
| **Disponibilidade** | Armazena a disponibilidade temporal dos voluntários (dias da semana, horários, períodos) para participação em projetos. |
| **RelatorioProjeto** | Gera e armazena informações de acompanhamento e métricas dos projetos: número de voluntários inscritos, total de doações recebidas, progresso das atividades, entre outros. |
| **FeedbackVoluntario** | Registra avaliações ou comentários de ONGs sobre voluntários e de voluntários sobre projetos, contribuindo para o histórico e reputação dentro da plataforma. |
| **ConviteProjeto** | Representa convites enviados por ONGs a usuários específicos para participação em projetos, podendo conter `dataEnvio`, `mensagem`, `status` (pendente, aceito, recusado). |
| **MaterialDoacao** | Modela doações materiais (ex.: “cesta básica”, “roupas”, “computador”), contendo atributos como `descricao`, `quantidade`, `condicao`, `statusEntrega`. |
---
