## Descrição

O objetivo deste programa é fornecer apoio ao usuário na avaliação de visualizações de dados. Nele, o usuário carrega a imagem da sua visualização e responde a uma série de perguntas sobre o seu gráfico. A partir das respostas, são gerados feedbacks para que o usuário reflita sobre sua visualização. Os principais usuários deste programa são cientistas de dados, designers e pesquisadores que trabalham diretamente com visualizações de dados.

Esta é a primeira versão do programa. Após o desenvolvimento da pesquisa de mestrado, serão incluídas novas perguntas e novos feedbacks para aprimoramento.



<!-- inclua na breve descrição as seguintes informações:

~~a principal função de seu programa (e.g. gerenciador de datasets)~~
~~exemplos de funções específicas relevantes que o programa oferece (e.g. criação, organização, manutenção, busca e recuperação de datasets)~~
~~que usuário(s) o seu programa foi concebibo para atender primordialmente (e.g. pesquisadores especializados em [QUE ÁREA?], profissionais especializados em [QUE ÁREA?], professores [DE QUE DISCIPLINAS, EM QUE GRAU, ETC.], estudantes [DE QUE DISCIPLINAS, EM QUE GRAU, ETC.])~~
a natureza do seu programa (e.g. prova (parcial ou completa) de conceito, ferramenta utilitária (acabada ou inacabada), módulo de sistema em desenvolvimento (por você ou por colaboradores) [?]

ressalvas, se houver (informe de maneira breve, porém clara, qualquer ressalva de uso de que os interessados em seu programa devem estar cientes)-->



## Visão de Projeto


## Documentação Técnica do Projeto

<!-- Esta seção da Wiki se destina a pessoas que queiram reutilizar, total ou parcialmente, o seu programa. Portanto, ofereça todas as informações necessárias. Os três itens a seguir são os mais utilizados. Escolha com o(a) orientador(a) do projeto quais destes itens devem ser incluídos. Para cada item incluído, crie uma seção específica. -->

### Requisitos Funcionais

[RF1] O sistema permitirá que o usuário faça upload de uma visualização no formato de imagem;

[RF2] O sistema apresentará uma série de perguntas sobre a visualização para que o usuário responda;

[RF3] O sistema permitirá que o usuário responda a perguntas de múltipla escolha (seleção única e múltipla) e perguntas de texto livre;

[RF4] O sistema deverá ser capaz de fornecer feedback ao usuário após a resposta de uma pergunta e ao final do processo;

### Requisitos não funcionais

[RNF1] O sistema será uma aplicação web; {este requisito ainda faz sentido? A ideia é que a aplicação esteja online na versão final, mas por enquanto estará localmente}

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
   - preencher quando avançar mais para não ter retrabalho 
- **/.env**: Arquivo com as variáveis de ambiente do projeto
- **/.eslintrc.json**: Arquivo de configuração do ESlint
- **/.gitignore**: Arquivo que serão ignorados do git
- **/next-env.d.ts**: Arquivo gerado na inicialização do Next.js
- **/next.config.mjs**: Arquivo de configuração do Next.js
- **/package-lock.json**: Arquivo gerado automaticamente com a versão exata das dependencias instaladas (https://materialpublic.imd.ufrn.br/curso/disciplina/3/78/2/3)
- **/package.json**: Arquivo com os metadados do sistema e suas dependencias (https://materialpublic.imd.ufrn.br/curso/disciplina/3/78/2/3)
- **/postcss.config.mjs**: Arquivo gerado na inicialização do Next.js para gerenciamento do CSS
- **/README.md**: Arquivo com as orientações básicas de uso do sistema
- **/tailwind.config.ts**: Arquivo de confirgurações da biblioteca Tailwind
- **/tsconfig.json**: Arquivo de confirgurações da biblioteca Tailwind


### Descrição do modelo de dados

(( inserir imagem com o modelo atualizado de dados ))

(( precisa explicar 1 a 1? ))

- **mapping**: O objetivo dessa entidade é fazer o link entre as variáveis de dados e visuais entre si e/ou com a visualização
- **navigation_rule**: Entidade que controla o fluxo de navegação do usuário
  - *id*: Id incremntal
  - *rule*: Campo tipo json para gerenciamento da navegação do usuário. Hoje ele pode ter duas chaves: **action**: nome da função que será chamada após o usuáirio responder uma pergunta e **handleNext**: json com um *question_id* ou *question_group_id* que redireciona o usuário para essa pergunta ou grupo de perguntas. A ideia desse campo ser tipo json para que ele poder ser modificado no futuro caso o fluxo das perguntas do sistema mude.
  - *question_id*: Id da pergunta 
  - *option_id*: Id da opção (se vazio a regra vale para todas as opções da pergunta)
   

  








