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
  - Essa parte agora ocorre no nosso servidor. Caso você tenha uma chave SSH em `~/.ssh/id_rsa.pub` e ela esteja configurada no servidor, entre com o seguinte comando:

```
ssh -i ~/.ssh/id_rsa.pub root@<IP-do-servidor>
```

  - Com acesso ao servidor, agora entre na pasta `ales-website` e a atualize as imagens Docker com o comando:

```
docker-compose -f docker-stack.yml pull
```

  - E por fim, basta atualizar os _services_ que estão rodando com as novas versões das imagens:

```
docker stack deploy -c docker-stack.yml stack_ales
```