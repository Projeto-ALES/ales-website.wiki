# Architecture Decision Record

Olá! Se você tá aqui é porque tem interesse (ou necessidade) de saber mais sobre algumas decisões de arquitetura e/ou ferramenta. Pra isso, decidimos por fazer esse documento pra explicar um pouco melhor o motivo de termos tal arquitetura, tal estrutura de repositório, usar tais ferramentas, etc.

_**tl;dr**_ `O website do ALES é um CRUDzão`

## Objetivo

Mas antes, é legal (e importante) explicar o motivo desse projeto estar sendo desenvolvido, não é mesmo? Bom, o ALES como organização educacional, possui uma necessidade constante de gerenciar as atividades/matérias que oferece, bem como as aulas associadas, e além disso gerenciar e se comunicar com os alunos participantes dessas atividades. Por conta disso, ter uma plataforma onde é possível gerenciar as matérias, aulas e alunos matriculados - na visão dx Professorx - e ter a possibilidade de me inscrever em matérias e poder acessar materiais das aulas, bem como comunicar dúvidas - na visão dx Alunx - é essencial. Então essa é a principal motivação de ter tal plataforma. E claro, ter uma plataforma assim também é interessante pra divulgar o ALES, centralizar informações e até gerenciar outros processos internos.

## Por que um PWA?

Bom, sabendo que essa plataforma pode ser acessada durante a aula (o que significa acesso pelo celular/smartphone e uso de dados móveis) e que, tanto alunos quanto professores devem acessá-la em várias plataformas (mobile, tablet e desktop), a opção de ser uma plataforma _**web**_ veio naturalmente. Além disso, como o uso de dados móveis pode ser uma limitação no uso da plataforma e também como há necessidade de ter notificações para contato /avisos, a ideia da aplicação ser um [PWA](https://developers.google.com/web/fundamentals/codelabs/your-first-pwapp?hl=pt-br) também foi natural.

## Arquitetura

Com a decisão de ter uma plataforma web, partimos pra definição da arquitetura. Pensando na simplicidade e também flexibilidade da aplicação, decidimos por ter 3 componentes principais: `banco de dados`, `backend` e `frontend`. Ter tudo desacoplado nos permite depois adicionar e remover serviços tranquilamente no futuro.

Segue aqui um esquema da arquitetura (já com as tecnologia utilizadas):

![MERN Stack](https://webassets.mongodb.com/_com_assets/cms/mern-stack-b9q1kbudz0.png)

### Banco de Dados

O banco de dados, como você deve saber, é essencial pra armazenar dados. Porém, quais dados queremos armazenar? Humm, foi essa pergunta que fizemos no começo e a resposta foi: _"não temos certeza"_. Tínhamos noção, claro, de alguns dados essenciais mas havia outros dados possíveis. Por isso, optamos por um banco flexível o suficiente (até demais nesse caso hehe) pra não termos dor de cabeça no futuro com possíveis mudanças. Portanto, a escolha foi de usar o [MongoDB](https://www.mongodb.com/). No MongoDB os dados são armazenados no que eles chamam de documentos e esses documentos seguem o formato _JSON_ (mais sobre isso [aqui](https://docs.mongodb.com/guides/server/introduction/)). Essa estrutura permite que campos sejam adicionados e removidos facilmente (bem flexível né). Além disso, o MongoDB possui uma comunidade bem grande atualmente e sua documentação é muito boa também \o/

### Backend

Agora que já temos um lugar pra armezenar os nossos dados, precisamos acessá-los. Em geral, é pra isso que existe um `backend` (não é uma especificidade do ALES, acredite). O backend então vai ser o serviço responsável por se comunicar com o banco de dados (acessar e enviar dados) e de também aplicar a lógica de negócio necessária. Além disso, é o backend que vai ser responsável por disponibilizar os dados "publicamente". Por _publicamente_ quero dizer que interfaces (web ou nativas) podem interagir com esse backend pra acessar e enviar dados. No nosso caso, temos apenas um serviço de interface web, o famoso `frontend`. Existem 2 tipos populares de comunicação/protocolo atualmente para integrar backend e frontend: [REST](https://restfulapi.net/) e [GraphQL](https://graphql.org/). Optamos pelo REST por questões de simplicidade e familiaridade. Dizemos então que a interface pra acessar esses dados é uma _API REST._

Nosso `backend` roda em cima do [Node](https://nodejs.org/en/) e usamos o framework [Express.js](https://expressjs.com/pt-br/), bem popular para construção de APIs web. A motivação de se usar tais ferrementas foi principalmente em relação à flexibilidade e simplicidade de desenvolver features de acordo com a nossa necessidade. Além, claro, de todo o ecossistema que o Node nos possibilita. Para a comunicação com o MongoDB, estamos utilizando o [Mongoose](https://mongoosejs.com/), que é um [ODM (Object Document Mapper)](https://www.mongodb.com/blog/post/part-2-introducing-mongoose-to-your-nodejs-and-restify-api) bem popular e que integra muito bem com o _Express.js_.

### Frontend

E finalmente, o `frontend` é o serviço de interface gráfica da aplicação, famosa _UI_. Como é um serviço web, pode ser acessado em qualquer navegador de qualquer plataforma. E como já foi dito, se comunica com o `backend` para acessar e enviar dados. É o serviço que vai ser acessado diretamente por professores e alunos pra interagir com a aplicação. Por conta disso, deve aplicar os fluxos necessários de interação e dita as regras de negócio definidas na API.

Para construção das interfaces, utilizamos o [React](https://pt-br.reactjs.org/), que é a biblioteca mais usada pela comunidade frontend hoje e possui um ecossistema gigante. Em especial, estamos utilizando a _toolchain_ [create-react-app](https://github.com/facebook/create-react-app), que já fornece uma pré-configuração de projeto React bem conveniente (com webpack e Babel já configurados e também com suporte a PWA, por exemplo). Para aplicação de estilos aos componentes, estamos utilizando o pré-processador [SASS](https://sass-lang.com/), que podemos dizer que é um CSS com alguns super-poderes.

## Estrutura do Repositório

Para organização do projeto, decidimos por manter tudo em um mesmo repositório por termos poucas pessoas trabalhando no projeto e pela maior facilidade de gerenciamento e configuração. Além disso, como a aplicação possui apenas 3 serviços, fica bem conveniente manter tudo no mesmo repositório tanto pra rodar a aplicação localmente, quanto pra fazer deploy. Isto porque com o uso do [Docker](https://www.docker.com/), podemos isolar cada serviço mas ainda mantendo tudo no mesmo lugar. O Docker é interessante pois nos possibilita rodar todos os serviços em segundos e sem precisar instalar nada localmente (além do Docker rsrs). A estrutura do repositório fica assim então:

```
backend/
frontend/
docker-compose.yml
docker-compose.prod.yml
```

> O MongoDB possui uma imagem Docker oficial, ela é suficiente pra gente e portante não precisamos buildá-la.

Cada serviço, `backend` e `frontend` possui um `Dockerfile` próprio (que é o arquivo necessário para construir a imagem do serviço), um README próprio, `.gitignore` e por aí vai...

## Autenticação
Pensando numa estrutura simples e suficientemente segura para autenticação e autorização, acabamos por deixar uma arquitetura com a API _stateless_ em relação à sessão do usuário e pra isso usamos [JSON Web Tokens](https://jwt.io/introduction/).

### Gerando o JWT
O _token_ é basicamente uma sequência de símbolos que possui alguns dados "escondidos" e que podem ser descobertos a partir de um _SECRET_. Assim que a autenticação via _email/senha_ é feita, o `backend` gera um _token_ a partir desse _SECRET_ usado para _encoding_ do _token_. Esse _token_ então é enviado como resposta ao request de login e armazenado como `cookie` do navegador. Dessa forma, todo request feito pelo navegador já manda automaticamente os _cookies_ associados àquele domínio e a API valida esse _token_ (se possui autorização pra acessar algum recurso ou se o token expirou e é necessário fazer login novamente, por exemplo).

### Refresh Token
De acordo com o padrão de arquitetura de autenticação utilizando JWT, é interessante ter também um `refresh-token`, isto é, um _token_ para gerar um novo _token_. A ideia é que o _token_ padrão tenha expiração bem curta (alguns minutos) e que seja renovado depois da expiração utilizando o _refresh-token_ para validação. Dessa forma, o usuário só precisa fazer login novamente quando o _refresh-token_ é expirado, e aí nesse caso ele pode ter uma expiração bem maior (alguns dias no nosso caso). No `frontend`, assim que o _token_ do usuário expira após alguns minutos, todo próximo request feito retornaria um erro de `401 UNAUTHORIZED`, certo? Certo! Para evitar isso, o que acontece é que assim que um erro desse tipo é retornado, um novo request é feito pra renovar o _token_, e caso o _refresh-token_ ainda seja válido, um novo _token_ é retornado pro cliente, e o request original é feito novamente. Uma observação importante é que esse fluxo fica totalmente transparente pro usuário.

### Usando cookies
Uma necessidade que surge utilizando essa arquitetura é a de armazenar e lidar com o _token_ no `frontend`. E em geral, existem 2 maneiras para isso: usando o _Local Storage_ e _Cookies_. Preferimos utilizar cookies nesse caso pois eles são muito convenientes de lidar na API e também mais seguros, pois não são manipulados via JavaScript no `frontend`. Na prática, sempre assumimos que um usuário está logado na aplicação. Assim que o `frontend` é montado, fazemos uma requisição pra ver se há algum _token_ como cookie e se esse _token_ é valido. Caso nenhum _token_ tenha sido enviado ou o _token_ enviado tenha expirado (o `refresh-token` no caso), deslogamos o usuário e removemos os cookies pela API.

[Esse guia](https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/) explica muito bem alguns dos conceitos citados sobre JWT (apesar de ser aplicado com GraphQL, os conceitos da arquitetura e fluxo são os mesmos).