## Testes Principais

Atualmente, existe uma pipeline de testes para a API (pasta `backend`) apenas.

Os testes da API são executados pelo [Jest](https://jestjs.io/) com o auxílio de outras libs (a serem mencionadas logo menos) e estes testes podem ser divididos em 3 tipos (sendo cada tipo relacionado a uma camada do projeto):

- `Model`

Esta é a camada que define os modelos e a estrutura/schema dos documentos que serão armazenados no banco de dados. Para esta camada, é interessante testar os campos definidos do modelo (campos do tipo `unique`, campos obrigatórios, campos que são retornados ao criar/atualizar um documento, relações com outros modelos, etc).

Estes testes ficam em `backend/src/models/__tests__` e utilizam a própria API do [Mongoose](https://mongoosejs.com/) para interagir com o banco de dados. 

- `Services`

Esta é a camada responsável por abstrair a API do Mongoose, permitindo um melhor tratamento de erros e uma possível refatoração/mudança futura da API utilizada. Neste caso, é interessante testar se os _services_ estão chamando as funções corretas da API (no caso a API do Mongoose) e com os parâmetros certos.

Estes testes ficam em `backend/src/services/__tests__` e utilizam a biblioteca [Sinon](https://sinonjs.org/) para fazer o _mock_ das funções da API do Mongoose.

- `Controllers`

E por fim, esta é camada que é exposta para comunicação externa. É nela que são definidos os `endpoints/rotas` para receberem as requisições _http_. Então nesse caso, é interessante testar os códigos de retorno (200, 201, 400, 401, 404, etc) para diferentes requisições (requisições sem autenticação, requisições com `body` incompleto, etc).

Estes testes ficam em `backend/src/controllers/__tests__` e utilizam a biblioteca [Supertest](https://github.com/visionmedia/supertest) para simular as requisições.

## Outros Testes

Existem, claro, outros tipos de testes que não são cobertos por funcionalidades que não estão inseridas diretamente nessas camadas como `middlewares`, `helpers` e funções que utilizam APIs externas. Porém, o `Jest` ainda reconhece estes testes. Basta colocá-los sempre numa pasta nomeada `__tests__`.

## Cultura de Testes

É sempre interessante e eficiente manter os testes atualizados, isto é, conforme se for adicionando novas funcionalidades, atualizar testes existentes e criar novos testes para cobrir essas funcionalidades. E também no caso de se descobrir bugs, atualizar/criar testes relacionados ao bug para que agora os testes consigam acusar este bug.

## Rodando a pipeline de testes

### Localmente

Para rodar a pipeline de testes da API, é necessário ter [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/install/) instalados.

Explicando sobre o fluxo, no fundo o que precisamos é ter uma instância da API para rodar o comando de testes `yarn test` e uma instância do banco de dados simular a interação da API com ele e para persistir os dados durante a execução dos testes. Portanto, existe um arquivo `docker-compose.test.yml` que nos possibilita subir essas 2 instâncias de uma maneira fácil.
Para executar então a pipeline de testes:

1. Crie uma pasta `test` dentro da pasta `.env` com os arquivos `app.env` e `db.env`

```
.env/
  test/
    db.env
    app.env
```

No arquivo `db.env` coloque:

```
MONGO_INITDB_ROOT_USERNAME=test
MONGO_INITDB_ROOT_PASSWORD=test
```

No arquivo `app.env` coloque:

```
MONGO_INITDB_ROOT_USERNAME=test
MONGO_INITDB_ROOT_PASSWORD=test
MONGO_DATABASE=test
MONGO_HOSTNAME=db_test

TOKEN_SECRET=<algum-token-gerado>
REFRESH_TOKEN_SECRET=<algum-refresh-token-gerado>

NODE_ENV=test
PORT=8000
```

2. Rode o comando:

```sh
docker-compose -f docker-compose.test.yml up --build backend
```

> É aconselhável não ter nenhum outro container do projeto rodando para não conflitar a comunicação entre os containers. Verifique isso com `docker container ls` antes de rodar o comando acima.

E pronto! :rocket: No console, você deve ser capaz de ver a saída da execução dos testes pelo Jest, e no final ver se algum teste falhou e por qual motivo.

### Github Actions

É interessante também ter alguma maneira de rodar os testes de forma automática, isto é, sempre que algum evento acontece e sem precisar rodar a pipeline localmente. Para isso, utilizamos então o [Github Actions](https://github.com/features/actions). Dessa maneira, conseguimos por exemplo rodar os testes toda vez que um _Pull Request_ pra `master` for aberto (que é o fluxo configurado no momento). É possível criar novos fluxos caso seja necessário. Basta alterar a configuração em `.github/workflows/ci.yaml`