# Listas de Classes Candidatas

Essa pagina contém as **Classes Candidatas** para os dois fluxos do sistema, identificadas através dos protótipos e cenários de uso.

---

## 🔹Fluxo 1 – Cadastro e Avaliação

### 🔹Classes de Entidades:
| **Classe** | **Descrição** |
|-------------|----------------|
| **Afiliacao** | Relaciona o candidato a algum tipo de associação. |
| **Entidade** | Representa pessoas ou organizações cadastradas na plataforma. Possui dados pessoais ou jurídicos, como nome, CPF/CNPJ e documentos anexos. |
| **PessoaFisica** | Subclasse de `Entidade` que representa indivíduos. Possui uma `Identificacao` (RG, CPF e outros dados pessoais). |
| **PessoaJuridica** | Subclasse de `Entidade` que representa empresas ou organizações. Possui um representante legal e documentos anexos. |
| **Candidato** | Representa uma `PessoaFisica` cadastrada para participar de processos seletivos. Contém informações como `Formacao`, `Perfil`, `Habilidade`, `Interesses` e aceite dos `TermosDeUso`. |
| **Empresa** | Representa uma `PessoaJuridica` cadastrada na plataforma. Está associada a `Certidoes` e disponibiliza serviços ou vagas. |
| **Formacao** | Armazena informações educacionais da `PessoaFisica` ou `Candidato`, como curso, instituição, ano de conclusão e status. |
| **Identificacao** | Armazena dados de identificação da `PessoaFisica`, como CPF, RG, nome completo, nacionalidade e data de nascimento. |
| **Perfil** | Contém dados gerais do `Candidato`, como informações pessoais, profissionais, área de atuação e objetivos. |
| **Habilidade** | Representa as competências e aptidões do `Candidato` registradas em seu `Perfil` (ex.: comunicação, programação, liderança). |
| **Interesses** | Indica as áreas ou cargos de interesse do `Candidato`, vinculados ao seu `Perfil`. |
| **Contato** | Armazena informações de contato da `Entidade`, como email, telefones e redes sociais. |
| **Localizacao** | Define o endereço ou posição geográfica da `Entidade`, com atributos como CEP, cidade, país e logradouro. |
| **Telefone** | Registra números de telefone associados ao `Contato`, incluindo tipo (celular, fixo, comercial) e DDD. 
| **Certidao** | Documentos comprobatórios da `PessoaJuridica`, como certidões negativas e comprovantes de regularidade. |
| **Validacao** | Responsável por controlar o processo de ativação da conta do `Candidato`. Gera um token seguro, envia o link por email e verifica se o acesso foi realizado dentro do prazo. |
| **Consentimento** | Registra a aceitação ou recusa, por parte do `Candidato`, dos itens que compõem o `TermoDeUso`. Pode ser composto por vários itens, permitindo controle detalhado do que foi aceito. |
| **ConsentimentoItem** | Trata a respeito da aceitação ou recusação por parte do `Candidato`. |
| **ItemTermo** | Uma cláusula ou seção individual que faz parte do documento `TermosDeUso`. |
| **Template** | Define a estrutura visual e o leiaute do Termo de Uso|
| **Elemento** | Um bloco básico de conteúdo (como um parágrafo ou um link) que compõe o `Template` |
| **Texto** |Um `Elemento` que contém um bloco de texto formatado para exibição. |
| **Link** | Um `Elemento` que contém uma referência (URL) para um site ou documento externo. |
| **TermosDeUso** | Contrato digital que o `Candidato` deve aceitar ou recusar. Caso aceite, o cadastro é finalizado e validado no sistema. |

### 🔹Classes de Controle:
| **Classe** | **Descrição** |
|-------------|----------------|
| **Afiliacao** | Realizar o controle em relação ao cadastro e validação do candidato no Sistema do App |

### 🔹Collections:
| **Classe** | **Descrição** |
|-------------|----------------|
| **Canditatos** | Armazena e gerencia a coleção de todos os objetos Candidato cadastrados no sistema. Permite buscas, filtros e operações de consulta sobre os perfis disponíveis. |

---

## 🔹Fluxo 2 – Projetos e Voluntariado

### 🔹Classes de Entidades:
| Classe | Descrição |
|---------|------------|
| **ONG** | Representa uma organização cadastrada na plataforma, responsável por criar campanhas, oferecer vagas e gerenciar voluntários. Atributo: `+dados`. |
| **RepresentanteONG** | Representa oficialmente a ONG dentro da plataforma. Atua na administração das campanhas, vagas e relatórios. Atributo: `+dados`. |
| **Campanha** | Representa um projeto social promovido por uma ONG. Armazena informações da campanha e gerencia doações e relatórios. Atributo: `+dados`. |
| **Relatorio** | Armazena informações e resultados das campanhas, servindo como registro de atividades e prestação de contas. Atributo: `+texto`. |
| **MaterialDoacao** | Representa os itens ou recursos doados em uma campanha. Atributos: `+quantidade`, `+itens`. |
| **Vaga** | Representa uma oportunidade de voluntariado dentro de uma campanha. Atributo: `+dados`. |
| **Recomendacao** | Relaciona voluntários com vagas compatíveis, auxiliando na indicação de oportunidades adequadas. |
| **Voluntario** | Candidato após se afiliar ao aplicativo irá virar um voluntario, esse voluntario será recomendado para as vagas das campanhas|
| **Afiliacao** | Controla o status do processo (pendente, aprovado, rejeitado). Atributos: `+dados`, `+status`. |
| **RepresentanteAfiliacao** | Pessoa responsável por avaliar e gerenciar solicitações de afiliação e recomendação dentro do sistema. |
| **Feedback** | Facilita a troca de mensagens e avaliações entre ONG e candidato. Atributo: `+descrição`. |
| **Notificacao** | Informa os usuários sobre eventos e atualizações (aprovações, rejeições, vagas). |
| **Aprovacao** | Controla a aprovação ou rejeição de Candidatos. |
| **Doador** | Pessoa jurídica ou pessoa física que faz doações para campanhas. |
| **Doacao** | Representa uma doação feita a uma campanha, controlando seu status (pendente, recebida, entregue). Atributo: `+status`. |
| **MaterialDoacao** | Trata-se a respeito dos materiais que a `Doação` contém e seu status(A Receber, Recebido, Inconsistente) |

### 🔹Classes de Controle:
| **Classe** | **Descrição** |
|-------------|----------------|
| **Afiliacao** | Controla o processo de afiliação do Candidato à plataforma como Voluntario. Gerencia aprovação, rejeição, análise documental e comunicação com avaliadores. Também aciona notificações e atualiza o status de cada solicitação. |


### 🔹Collections:
| **Classe** | **Descrição** |
|-------------|----------------|
| **Candidato** | Representa uma coleção de todos os usuários que possuem perfis de candidato cadastrados para participação em processos de afiliação, recomendação ou avaliação pelas ONGs. |
| **Voluntario** | Gerencia todos os voluntários ativos dentro das campanhas, permitindo busca por habilidades, disponibilidade, área de atuação e histórico de participação. |
| **ONG** | Armazena todas as ONGs cadastradas e facilita operações como consulta, busca, filtros por área de atuação e gestão de campanhas e vagas associadas. |