## Breve Descrição

O objetivo deste programa é fornecer apoio ao usuário na avaliação de visualizações de dados. Nele, o usuário carrega a imagem da sua visualização e responde a uma série de perguntas sobre o seu gráfico. A partir das respostas, são gerados feedbacks para que o usuário reflita sobre sua visualização. Os principais usuários deste programa são designers e pesquisadores, iniciantes ou com pouco conhecimento, que trabalham diretamente com visualizações de dados. Além disso, a ferramenta pode ser populada com novas questões e feedbacks para serem avaliados. Neste caso, os usuários serão cientistas de dados, designers e pesquisadores da área de visualizações de dados especialistas no domínio.

Esse projeto é uma Prova de Conceito com objetivo de validar a estrutura e mecanismo da ferramenta. O foco no desenvolvimento foi construir o mecanismo da ferramenta para que depois possam ser populados diferentes tipos de dados. Como trabalhos futuros temos uma revisão de literatura, que já está em curso, para que sejam inseridos dados relacionados à aspectos éticos e morais de visualizações de dados. Esta é a primeira versão do programa. Após o desenvolvimento da pesquisa de mestrado, serão incluídas novas perguntas e novos feedbacks para aprimoramento.

## Visão de Projeto

### Cenário Positivo 1 (i.e. cenário que dá certo)

Maria é uma designer júnior e está usando o programa para aprimorar sua visualização de dados. Ela abre a ferramenta já configurada em seu computador e começa o processo. Primeiro ela preenche o seu nome de usuário, depois sobe a imagem da sua visualização e define um nome para ela. A partir daí, ela segue um fluxo respondendo diversas perguntas relacionadas a sua visualização. Até que ela chega à pergunta sobre se sua visualização possui um título. Ao responder "Não" aparece uma modal em sua tela indicando que é importante que uma visualização tenha um título. Então, ela avança e é redirecionada para a página final com os feedbacks. Ela reflete sobre as informações e altera o que achar relevante em sua visualização com intuito de aprimorá-la.

### Cenário Positivo 2

Joana é especialista em visualização de dados. Ela deseja aprimorar a ferramenta inserindo um novo fluxo. Ela mapeia o fluxo, definindo perguntas, suas possíveis opções de respostas e seus feedbacks com suas respectivas referências. A partir daí, ela escreve um script SQL para popular este novo fluxo no seu banco de dados. Após rodar o script, ela valida que as perguntas e feedbacks foram criados no banco e roda o programa validando que o fluxo foi criado corretamente e já está disponível para futuros usuários. 

### Cenário Positivo 3

Laura é especialista em visualização de dados e quer criar um novo fluxo relacionado a variáveis visuais da visualização. Em uma das perguntas é necessário criar uma ação para criar uma variável visual no banco de dados e mapeá-la com a visualização. Laura abre então o arquivo `actions.ts` e cria a função `saveVisualVariable`. Então, ela cria uma regra de navegação (`navegation_rule`) no banco com atributo rule igual a  `{"action": "saveVisualVarible"}` e vinculá-la a respectiva pergunta e opção, através de um script SQL.  Então, ela roda o projeto e valida que a variável visual foi criada, após responder a pergunta.

<!--- ### Cenário Positivo 3

Laura é especialista em visualização de dados. Ela deseja criar uma nova regra de navegação. Ela deseja criar uma condição para uma pergunta que olhe um grupo de respostas anteriores, para definir qual é a pergunta seguinte. Para isso, ela abre o código do projeto em seu computador e na função `handleNavigationRule` localizada no arquivo `src\app\questionnaire\[questionId]\page.tsx`. Ela edita a função inserindo o código abaixo: 
 
```
if(rule?.lookBack){
    await lookBack(rule?.lookBack?.value)
} 
```

Então, ela cria o arquivo `lookBack.ts` na pasta `src\nagevationsRules`. 
-->

### Cenário Negativo 1 (i.e. cenário que expõe uma limitação conhecida e esperada do programa)

Maria é uma designer júnior e está usando o programa para aprimorar sua visualização de dados. Ela está respondendo as perguntas até que ela percebe que cometeu um erro em uma pergunta anterior e tenta voltar para a pergunta pelo botão voltar do _browser_. Mas, ao retornar a pergunta desejada, ela vê uma mensagem dizendo que ela já respondeu a esta pergunta e o sistema apresenta duas opções: "Seguir para a próxima pergunta" ou "Recomeçar". Como Maria desejava apenas editar aquela resposta específica, ela fica frustrada e recomeça o processo. 

> Este caso demonstra uma limitação do sistema, pois não foi contemplada nesta versão a possibilidade de o usuário editar sua resposta. Ainda são necessários estudos para determinar como essa funcionalidade seria implementada. O objetivo do sistema não é permitir que o usuário edite suas respostas para se alinhar com o feedback recebido, mas sim usar os feedbacks como suporte para reflexão e, se for pertinente, ajustar sua visualização.


### Cenário Negativo 2

Joana é especialista em visualização de dados e está incorporando um novo fluxo de perguntas na ferramenta. Em uma das questões de múltipla escolha que ela planejou, deseja incluir uma opção com um input de texto livre, permitindo que os usuários inseriram opções não previstas por ela. Como no exemplo abaixo: 


```
Qual opção se encaixa com sua visualização?
() xxx
() yyy
() zzz
() Outra: [     ] -> input com texto livre
```

Ela cadastrou a opção xxx, yyy e zzz como o tipo `singleSelect` e a opção 'Outra' como `text`. Porém ao rodar o programa para testar o fluxo criado, ela percebeu que a opção 'Outra' aparece como um `singleSelect` normal, sem a opção de adicionar um texto livre ao lado. Joana fica frustrada e resolve tirar a pergunta do seu fluxo.

> Esse caso mostra uma limitação do programa, apesar do tipo estar relacionado a opção e não a pergunta, neste primeiro momento estamos olhando apenas para o tipo da primeira opção e considerando que esse tipo vale para todas as outras. Temos como objetivo superar essa limitação em versões futuras.

### Cenário Negativo 3

Clara é uma pesquisadora iniciante que está respondendo as perguntas relacionadas a sua visualização. Até que após salvar uma respostas aparece uma mensagem de erro e a única opção que o sistema oferece a ela é recomeçar o processo. 

> Não foram feitos testes suficientes que mapeiem todos os erros possíveis que possam ocorrer no sistema. Hoje, caso ocorra um erro, seja no banco de dados ou no lado do cliente, o sistema mostra apenas uma mensagem de erro e oferece a opção de recomeçar, esta é uma limitação do sistema. Para trabalhos futuros pretendemos validar as respostas do usuário antes de salvar e mapear mais erros para melhorar a experiência do usuário.

## Documentação Técnica do Projeto

### Requisitos Funcionais

[RF1] O sistema permitirá que o usuário faça upload de uma visualização no formato de imagem;

[RF2] O sistema apresentará uma série de perguntas sobre a visualização para que o usuário responda;

[RF3] O sistema permitirá que o usuário responda a perguntas de múltipla escolha (seleção única) e perguntas de texto livre;

[RF4] O sistema deverá ser capaz de fornecer feedback ao usuário após a resposta de uma pergunta e ao final do processo;


### Requisitos não funcionais

[RNF1] O sistema será uma aplicação web; 

[RNF2] O sistema será desenvolvido utilizando o framework Next.js (versão 14.2.3) com a biblioteca Ant Design (versão 5.17.4) para o desenvolvimento da UI e a ORM Prisma (versão 5.17.4) para o gerenciamento do banco de dados;

[RNF3] O sistema utilizará um banco de dados PostgreSQL local;

[RNF4] O sistema deverá utilizar uma versão do Node.js igual ou superior a 21.2.0.

### Descrição da arquitetura

O sistema segue o modelo padrão sugerido pelo framework Next.js. 

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/03485a13-3147-4564-8898-5feb8209457e)

- **/.next/** : Pasta gerada automaticamente pelo Next.js
- **/image/** : Pasta com as imagens utilizadas para fim de teste do projeto
- **/node_modules/**: Dependências do projeto instaladas pelo npm
- **/prisma/**: Pasta de gerenciamento do banco de dados
   - **/migrations**: Pasta contendo as alterações feitas no banco de dados ao longo do desenvolvimento
   - **/schema.prisma**: Arquivo com o esquema do banco de dados
- **/public/**: Arquivos estáticos acessíveis publicamente
- **/src/**: Pasta com o todo o gerenciamento do front-end do projeto
   - **/app/**: Pasta de gerenciamento de rotas 
      - **/feedback/**: Pasta da rota de feedback
         - **/page.tsx**: Página rota de feedback
         - **/utils.ts**: Funções auxiliares da página de feedback
      - **/questionnaire/[questionId]/**: Pasta da rota de cada pergunta do questionário
         - **/page.tsx**: Página rota de cada pergunta do questionário
      - **/upload/**: Pasta da rota de upload
         - **/page.tsx**: Página rota de upload
      - **/favicon.ico**: Ícone associado ao site
      - **/globals.css**: Configurações de css globais da aplicação
      - **/layout.tsx**: Arquivo de padronização do layout da página
      - **/page.tsx**: Homepage da aplicação
   - **/components/**: Pasta com componentes compartilhados
      - **/FeedbackModal.tsx**: Componente com a modal de feedback
      - **/QuestionInput.tsx**: Componente de Questão tipo input
      - **/QuestionSelect.tsx**: Componente de Questão tipo select
      - **/uploader.tsx**: Componente de upload
   - **/lib/**: Pasta de com o singleton do prisma
      - **/prisma.ts**: Arquivo de iniciação do singleton do prisma global
   - **/navegation_rule/**: Pasta com as regras de navegação
      - **/actions.ts**: Arquivo com as ações das regras de navegação
      - **/handleNext.ts**: Arquivo que gerencia o fluxo de navegação
   - **/requests/**: Pasta com as requisições ao banco de dados
      - **/create.ts**: Arquivo com as requisições ao prisma client do tipo create
      - **/find.ts**: Arquivo com as requisições ao prisma client do tipo find
      - **/update.ts**: Arquivo com as requisições ao prisma client do tipo update
      - **/utils.ts**: Arquivo com as funções auxiliares das requisições
- **/.env**: Arquivo com as variáveis de ambiente do projeto
- **/.eslintrc.json**: Arquivo de configuração do ESlint
- **/.gitignore**: Arquivo que serão ignorados do git
- **/next-env.d.ts**: Arquivo gerado na inicialização do Next.js
- **/next.config.mjs**: Arquivo de configuração do Next.js
- **/package-lock.json**: Arquivo gerado automaticamente com a versão exata das dependencias instaladas (https://materialpublic.imd.ufrn.br/curso/disciplina/3/78/2/3)
- **/package.json**: Arquivo com os metadados do sistema e suas dependencias (https://materialpublic.imd.ufrn.br/curso/disciplina/3/78/2/3)
- **/postcss.config.mjs**: Arquivo gerado na inicialização do Next.js para gerenciamento do CSS
- **/README.md**: Arquivo com as orientações básicas de uso do sistema
- **/script_inicial.sql**: Arquivo com os scripts iniciais SQL
- **/tailwind.config.ts**: Arquivo de configurações da biblioteca Tailwind
- **/tsconfig.json**: Arquivo de configurações da biblioteca Tailwind



### Descrição do modelo de dados

![modelo banco de dados](https://github.com/carolfjunger/pfp-app/assets/37667113/014e193d-a178-4981-bf3d-44374eda3be9)


O esquema está definido também no arquivo [schema.prisma](https://github.com/carolfjunger/pfp-app/blob/main/prisma/schema.prisma). 
A descrição das entidades e atributos está abaixo. Em negrito é o nome da entidade e em itálico os atributos relacionado a ela. 

Quando a descrição do atributo é seguida de colchetes, significa que este atributo só pode ser os tipos descritos entre os colchetes. Isso pode ser alterado por um futuro desenvolvedor, basta modificar o [schema.prisma](https://github.com/carolfjunger/pfp-app/blob/main/prisma/schema.prisma) e seguir este [tutorial](https://www.prisma.io/docs/orm/prisma-migrate) para realizar as alterações diretamente no seu banco.

- **data_variable**: Entidade com as variáveis de dados
  - *id*: Id (incremental) da variável de dado
  - *name*: Nome da variável de dado
  - *data_type*: Tipo da variável de dado ['categoric', 'numeric' ou 'timeseries']
  - *mapping_id*: Id do mapping relacionado
  - *ordered*: Valor que indica se o dado está ordenado ['descending', 'ascending', 'notOrdered', NULL]
- **feedback**: Entidade com os feedbacks
  - *id*: Id (incremental) do feedback
  - *text*: Texto da mensagem de feedback
  - *option_id*:  Id da opção relacionada
  - *question_id*: Id da questão relacionada
  - *after_question*: Booleano indicando se o feedback aparece depois da pergunta ou não (se 'true' aparece, se não não aparece)
- **graph_types**: Entidade com os tipos de gráficos
  - *id*: Id (incremental) do tipo de gráfico
  - *name*: Nome do tipo de gráfico
  - *graph_data_types_option*: Tipo das variáveis do gráfico ['numeric', 'categoric', 'numeric and categoric', 'timeseries']
  - *number_of_variables*: Quantas varáveis podem ter no gráfico ['single',  'multiple']
  - *ordered*: Booleano indicando se o dados do gráfico devem ser ordenados (se 'true' é ordenado, se não, não é)
- **mapping**: O objetivo dessa entidade é fazer o link entre as variáveis de dados e visuais entre si e com a visualização. Sempre deve estar relacionado a uma variável, ou seja, data_variable_id ou visual_variable_id não podem ser nulos juntos.
  - *id*: Id (incremental) do mapping
  - *data_variable_id*: Id da variável de dado relacionada
  - *visual_variable_id*: Id da variável de visual relacionada
  - *variables_type*: Tipo da variável ['nominal', 'ordinal', 'generic', 'informative']*Esse tipo vale para variáveis de dado e visuais 
  - *visualization_id*: Id da visualização relacionada
  - *aggregator*: Agregador do dado ['count',  'frequency', 'percentage']
- **navigation_rule**: Entidade que controla o fluxo de navegação do usuário
  - *id*: Id (incremntal) da navegation rule
  - *rule*: Campo tipo json para gerenciamento da navegação do usuário. Hoje ele pode ter duas chaves: **action**: nome da função que será chamada após o usuário responder uma pergunta e **handleNext**: json com um *question_id* ou *question_group_id* que redireciona o usuário para essa pergunta ou grupo de perguntas. A ideia desse campo é ser tipo json para que ele possa ser modificado no futuro caso o fluxo das perguntas do sistema mude.
  - *question_id*: Id da pergunta 
  - *option_id*: Id da opção (se vazio a regra vale para todas as opções da pergunta)
- **option**: Entidade com as opções das questões
  - *id*: Id (incremental) da opção
  - *text*: Texto da opção, se tiver.
  - *type*: Tipo da opção ['bigText', 'text', 'singleSelect' e 'number'] 
  - *question_id*: Id da questão relacionada
- **question**: Entidade com as questões
  - *id*: Id (incremental) da questão
  - *text*: Texto da questão
  - *is_first_question*: Booleano que indica se é a primeira questão do grupo
  - *question_group_id*: Id do grupo de questão relacionado
- **question_group**: Entidade com os grupos de questões
  - *id*: Id (incremental) do grupo de questão
  - *topic*: Tópico relacionado a questão
- **references**: Entidade com as referências usadas nos feedbacks
  - *id*: Id (incremental) da referência
  - *author*: Nome dos autores (cadastrar separado por virgula caso tenha mais de um autor) 
  - *title*: Título da publicação
  - *DOI*: Digital Object Identifier (https://www.doi.org/)
  - *url*: URL da publicação 
  - *citation*: Forma de referenciar a publicação (o formato usado hoje é "(Sobrenomes, Ano)")
- **user_answer**: Entidade com as respostas do usuário 
  - *id*: Id (incremental) da resposta
  - *option_id*: Id da opção relacionado
  - *question_id*: Id da questão relacionado
  - *user_id*: Id do usuário relacionado
  - *value*: Texto da questão 
- **user**: Entidade com os usuário 
  - *id*: Id (incremental) do usuário
  - *name*: Nome do usuário
- **visual_variable**: Entidade com as variáveis visuais
  - *id*: Id (incremental) da variável 
  - *name*: Nome da variável 
  - *mapping_id*: Id do mapping relacionado
  - *type*: Tipo da variável ['title'] * Esse foi o único tipo mapeada nesta versão, mas para adicionar outros é só alterar o ``enum`` relacionado
- **visualization**: Entidade com as visualizações
  - *id*: Id (incremental) da visualização
  - *name*: Nome da visualização
  - *file*: Arquivo em Base64
  - *graph_types_id*: Id do tipo de gráfico relacionado
  - *user_id*: Id do usuário relacionado
- **_feedbackToreferences**: Entidade com a relação N-N de feedback e referencias
  - *A*: Id do feedback
  - *B*: Id da referencia
- **_graph_typesToquestion_group**: Entidade com a relação N-N de graph types e question group
  - *A*: Id do graph types
  - *B*: Id do question group

## Manual de Utilização para Usuários Contemplados

Para ultilizar o sistema é necessário ter a versão do Node.js igual ou superior a 21.2.0 instaladas no seu computador. Caso tenha uma outra versão você pode usar um [Node Version Manager](https://github.com/nvm-sh/nvm) para usar a versão adequada.

É necessário também ter um banco PostgreSQL para popular os dados. Para usar um banco local você deve instalar o [PostgreSQL](https://www.postgresql.org/download/) e criar um banco no [pgAdmin](https://medium.com/@authfy/how-to-create-a-database-in-postgresql-76cd799f578e)

### Usuário que pretende usar o sistema

Para utilizar o sistema é necessário que você clone este repositório localmente e instale os pacotes necessários.

Rode os seguintes comandos na sua linha de comando


1. Clone este repositório

```git clone git@github.com:carolfjunger/pfp-app.git```

2. Instale as dependencias necessárias

```npm install```

Para popular o seu banco local com os fluxos já previstos você deve

1. Criar um arquivo `.env ` e adicionar a variável de ambiente DATABASE_URL no seguinte formato `postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=SCHEMA` como o exemplo abaixo:

**.env**

```DATABASE_URL=your url" ```

2. Para popular o banco com o modelo de dados basta rodar o seguinte comando

```npx prisma migrate dev --name init ```

3. Para carregar os fluxos já criados basta rodar o script [script_inicial.sql](https://github.com/carolfjunger/pfp-app/blob/main/script_inicial.sql)


Com os fluxos carregados basta rodar o seguinte comando e o projeto estára rodando em `http://localhost:3000/`

` npm run dev `


**Cenários ilustrados**

Nesta secção iremos ilustrar alguns dos possíveis cenários de uso do sistema para auxiliar usuários que possam ter alguma dúvida.

1. Página inicial => Nome do usuário

![Captura de tela 2024-06-24 125903](https://github.com/carolfjunger/pfp-app/assets/37667113/e4bacac5-6642-4fd3-b952-b4e127a1ba01)
 
Exemplo preenchido: 

![Captura de tela 2024-06-24 125940](https://github.com/carolfjunger/pfp-app/assets/37667113/56a86483-a8bb-4177-86f5-244a934eb168)

2. Página de upload de imagem

![Captura de tela 2024-06-24 125952](https://github.com/carolfjunger/pfp-app/assets/37667113/922c7377-5a57-4a00-a080-54d5b1d0c59b)

Exemplo preenchido: 

![Captura de tela 2024-06-24 130029](https://github.com/carolfjunger/pfp-app/assets/37667113/c03dc3f9-b7ae-4404-9d69-9531619f22e9)

3. Página com pergunta exemplo do tipo `bigText`

![Captura de tela 2024-06-24 130045](https://github.com/carolfjunger/pfp-app/assets/37667113/4b9801f4-8a07-4d3d-93fd-e9bb0072088b)

Exemplo preenchido: 

![Captura de tela 2024-06-24 130107](https://github.com/carolfjunger/pfp-app/assets/37667113/63485676-ea7c-427a-b21b-275e64ae75c9)

4. Página com pergunta exemplo do tipo `number`

![Captura de tela 2024-06-24 130134](https://github.com/carolfjunger/pfp-app/assets/37667113/96239f89-1255-456e-b9ff-ac0ca77fc505)

Exemplo preenchido: 

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/e078da8e-6327-4398-b8de-b6bc7a58af46)

5. Modal de feedback com referência

![Captura de tela 2024-06-24 130153](https://github.com/carolfjunger/pfp-app/assets/37667113/4101e797-4354-4af1-981f-d59aabdb89c8)

6. Página com pergunta exemplo do tipo `singleSelect`

![Captura de tela 2024-06-24 130208](https://github.com/carolfjunger/pfp-app/assets/37667113/b4669438-6555-48d9-84f4-a590918fecbd)

Exemplo preenchido: 

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/9be99708-68d3-49d9-afeb-8cdd8d3471ba)

7. Modal de feedback sem referência

![Captura de tela 2024-06-24 130218](https://github.com/carolfjunger/pfp-app/assets/37667113/6983bd0c-a236-4ee6-b74a-23ff6be218c5)

8. Página com pergunta exemplo do tipo `text`

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/c7720a54-abd2-4e70-b903-1c75b065c1bb)

Exemplo preenchido:

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/b0f305bc-900b-42da-bc33-602df488530d)

9. Página com os feedbacks finais

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/5ec62bea-efc9-458a-8499-9e261e43cdd1)

![image](https://github.com/carolfjunger/pfp-app/assets/37667113/81a15d0b-9339-4830-9400-7f9dc56ac8f7)




### Usuário que pretende aprimorar o sistema com novos fluxos

Usuários especialista no domínio podem aprimorar o sistema criando novas perguntas para os fluxos já existentes, novos fluxos de perguntas e novas regras de navegação. 

**Criando um novo grupo de perguntas**

1. Definir um tópico/nome para o novo grupo de perguntas
2. Criar um script SQL para inserir o novo grupo no banco de dados

```
INSERT INTO question_group(topic)
VALUES ('nome_do_topic');
```

**Criando uma nova pergunta**

1. Definir o texto da nova pergunta 
2. Criar um script SQL para inserir a nova pergunta no banco de dados

```
INSERT into question(text, question_group_id)
VALUES ('texto_da_pergunt', id_do_question_group_criado);
```

**Criando uma opção para uma pergunta**

1. Definir o texto e tipo da opção

  1.1. Hoje os possíveis tipos são: `bigText `(texto longo com multiplas linhas), `text `(texto curto com uma única linha), `number `(apenas números) e `singleSelect` (select único)

  1.2 Caso sua opção seja `bigText` ou `text` ou `number`, basta deixar o texto da opção como string vazia ('')

2. Criar um script SQL para inserir a nova opção no banco de dados

```
INSERT into "option"(text, "type", question_id)
VALUES ('texto_da_opção', 'singleSelect', id_da_questão);
```

**Criando um novo tipo de opção**

1. Alterar o arquivo [schema.prisma](https://github.com/carolfjunger/pfp-app/blob/main/prisma/schema.prisma)

  1.1. Em `enum option_type {}` adicionar uma nova linha com o nome do novo tipo

```
enum option_type {
  bigText
  text
  singleSelect
  number
  novo_tipo
}
```
   1.2. Abra a linha de comando e rodar o comando abaixo. Ele criará e rodará o script sql para fazer a alterção necessária no banco de dados 
```
npx prisma migrate dev --name add_new_option_type
npx prisma migrate deploy
``` 

2. Alterar o código para ele lidar com esse novo tipo de opção

2.1. Abra o arquivo [src/app/questionnaire/[questionId]/page.tsx](https://github.com/carolfjunger/pfp-app/blob/main/src/app/questionnaire/%5BquestionId%5D/page.tsx). Caso o seu novo tipo seja um Select ou Input diferente, basta editar os componentes `QuestionSelect` ou  `QuestionInput` para aceitar o seu novo tipo criado. Se não, você deve criar um novo componente para o seu novo tipo, sugerimos que você duplique o arquivo `QuestionSelect` ou  `QuestionInput` e adpate-o para o seu novo tipo. Eles ficam na pasta [src/components](https://github.com/carolfjunger/pfp-app/tree/main/src/components)
 

**Criando uma nova regra de navegação**

1. Mapear qual a regra de navegação. Se for necessário chamar uma função interna você deve cadastrar uma `action` e se for para seguir para uma outra pergunta deve ser cadastrado um `handleNext`, no atributo `rule`. 
2. Criar um script SQL para inserir a nova regra de navegação no banco de dados
```
INSERT INTO navegation_rule(rule, question_id, option_id)
VALUES ('{ "action": "função_a_ser_chamada", "handleNext": {"question_id": id_da_proxima_questao }  }', id_da_questão, id_da_opção);
```
3. Caso seja cadastrado uma action: Você deve inserir a função/ação no arquivo [src/nagevationsRules/actions.ts](https://github.com/carolfjunger/pfp-app/blob/main/src/nagevationsRules/actions.ts). Os parametros dela devem ser (optionId, visualizationId) caso a `option` seja do tipo `singleSelect` e (value, visualizationId) caso contrário, sendo value o valor do input. 

A função responsável por chamar a action é:
```
export default async function callAction(name : string, params : Array<any>){
  const values = params.map(str => `\`${str}\``).join(',')
  return await eval(`${name}(${values})`)
}
```

4. Caso tenha sido cadastrado um `handleNext`. É possível passar duas chaves para o `handleNext`: `question_id`, que redireciona o usuário para a próxima questão, e `question_group_id`, que redireciona o usuário para a primeira questão do question_group. Caso queira criar um novo fluxo de redirecionamento basta editar a lógica da função handleNext, no arquivo [src/nagevationsRules/handleNext.ts](https://github.com/carolfjunger/pfp-app/blob/main/src/nagevationsRules/handleNext.ts).

5. Caso queira criar uma nova regra. 

5.1. Você deve adicionar uma nova chave no atributo rule, como exemplificado abaixo.

```
UPDATE navegation_rule
SET rule = '{ "action": "função_a_ser_chamada", "handleNext": {"question_id": id_da_proxima_questao }, "nova_regra": "valor_nova_regra"  }'
WHERE condição;
```

5.2 Editar a função `handleNavigationRule` no arquivo [src/app/questionnaire/[questionId]/page.tsx](https://github.com/carolfjunger/pfp-app/blob/main/src/app/questionnaire/%5BquestionId%5D/page.tsx) e adicionar a condição para tratar a nova regra.

```
const handleNavigationRule = async (optionId: number | null, value: string | null) => {
    const navigationRule = optionId ? await getnavigationRule(question.id, optionId) : null
    if(!navigationRule) {
      route.replace(`/feedback?visualizationId=${visualizationId}`)
      return
    } 
    const rule = JSON.parse(navigationRule?.rule || '')
    if(rule?.action){
      await callAction(rule?.action, [value, visualizationId])
    } if(rule?.nova_regra){
      // executa tarefa relacionada a nova regra
    } 
    handleNext(rule?.handleNext, Number(visualizationId))
  }
```

**Criando um feedback**

1. Definir a mensagem de feedback, se ela deve aparecer logo após o usuário responder a questão ou não e se ela estará vinculada apenas à uma opção ou à pergunta como um todo.
2. Criar e rodar um script SQL
```
INSERT INTO feedback("text", question_id, option_id, after_question)
VALUES ('texto_do_feedback', id_da_questão, id_da_opção, TRUE/FALSE);
```
3. Caso você queira vincular uma referencia a este feedback: 
3.1. Criar o script SQL para inserir a referência no banco de dados:
```
INSERT INTO "references"(author, title, DOI, url, citation)
VALUES ('nome_do_autor', 'titulo_da_obra', 'DOI', 'url', '(autor, ano)');
```
3.2. Vincular a referência a citação. Como essa é uma ligação N-N, temos a tabela auxilar `_feedbackToreferences` para tratar este caso. 
```
INSERT INTO "_feedbackToreferences"(A,B)
VALUES (id_do_feedback, id_da_referencia);
```

## Observações sobre o conteúdo

O conteúdo inserido na ferramenta foi baseado em uma pequena pesquisa anterior, mas ele não revela o conteúdo final do sistema. O objetivo foi criar um fluxo de navegação aberto em que depois da revisão de literatura, que está em curso, ou caso algum outro pesquisador deseje utilizar o sistema, possa ser simples criar um novo fluxo e/ou uma nova regra de navegação.

Hoje, o feedback é apresentado para cada questão e/ou opção. No caso das questões de multipla escolha, o feedback é apresentado de acordo com a opção, mas no caso de questões do tipo input, não existe uma validação da resposta antes de apresentar o feedback (ele sempre aparece após o usuário responder a pergunta), no futuro pretendemos inserir uma validação na resposta para o feedback aparecer de acordo com o que o usuário respondeu. 

O conteúdo atual segue um fluxo de árvore/floresta, com as perguntas definidas como a imagem abaixo. Cada árvore delimitada por um retangulo pontilhado  é um `question_group`, a saída está sempre para a primeira questão do grupo seguinte. A cor preta indica início e fim dos fluxos. A cor amarela é uma pergunta. A cor azul é um feedback. E, a cor cinza são as referências vinculadas ao feedback. 

![arvore de perguntas PFP](https://github.com/carolfjunger/pfp-app/assets/37667113/19e35232-41af-4179-8075-cb902afa4770)




















  








