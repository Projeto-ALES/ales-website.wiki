> Atualmente o repositório está configurado pra fazer o deploy de forma automática após um _Pull Request_ pra `master` ser aprovado. As instruções a seguir servem pra fazer um deploy manual, caso seja necessário em algum momento.

O processo de deploy do site pro nosso servidor consiste basicamente de duas etapas: **(1)** `build` + `push` das imagens Docker para o nosso `DockerHub` e **(2)** `pull` da imagens + `update` dos services no servidor.

1. `Build + Push`
  - Na raiz do projeto, faça o build das imagens Docker com o comando:

```sh
docker-compose -f docker-compose.prod.yml build
```

> Este comando builda as imagens `projetoales/ales_backend` e `projetoales/ales_frontend` nas suas versões de produção

> Se você está no Windows, rode este comando com [Git Bash](https://gitforwindows.org/), pois assim o estilo de formatação dos arquivos é mantido.
  
  - Feito o `build`, agora suba essas imagens pro DockerHub do ALES com o comando: 

```
docker-compose -f docker-compose.prod.yml push
```

> Tenha certeza que você está logado na conta do DockerHub do ALES

2. `Pull + Update`
  - Essa parte agora ocorre no nosso servidor. Caso você não tenha acesso (ou não sabe se possui), dá um conferida [aqui](https://github.com/Projeto-ALES/ales-website/wiki/Acesso-ao-servidor).


  - Com acesso ao servidor, agora entre na pasta `ales-website` e a atualize as imagens Docker com o comando:

```
docker-compose -f docker-stack.yml pull
```

  - E por fim, basta atualizar os _services_ que estão rodando com as novas versões das imagens:

```
docker stack deploy -c docker-stack.yml stack_ales
```