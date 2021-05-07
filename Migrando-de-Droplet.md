Se o momento de trocar de conta do ALES na Digital Ocean chegou, isto é, se os créditos expiraram, então esse é o guia que vc deve seguir :100: 

## Configuração da conta

O primeiro passo é criar uma nova conta na [Digital Ocean](https://www.digitalocean.com). Isso é necessário pois não é possível adicionar mais de 1 cupom numa mesma conta :(

Criada a conta, agora vc deve pegar o cupom de $100 da Digital Ocean se cadastrando no [Github Student Developer Pack](https://education.github.com/pack).

> Obs: Esse cadastro tem que ser feito com um email institucional.

Feito o cadastro, agora é só entrar no link recebido por email https://education.github.com/pack/offers logado com a sua conta do Github e copiar o código disponível no card da Digital Ocean.

Por fim, basta acessar sua conta na Digital Ocean e entrar em `Billing -> Apply Promo Code` e colar o código. Pronto :rocket: temos $100 de crédito (que deve durar ~10 meses)


## Configuração do Droplet

[Droplet](https://www.digitalocean.com/products/droplets/) é o nome que a Digital Ocean dá aos servidores deles. Precisamos de 1 Droplet pra rodar os serviços do site do ALES. Para isso, clique em `Droplets` no menu lateral e depois em `Create Droplet`. Agora selecione as seguintes configurações:

- `Choose an image -> Marketplace -> Docker 19.03.12 on Ubuntu 20.04` (ou versões mais recentes)
- `Choose a plan -> Basic (shared CPU) -> Regular Intel with SSD` (escolha a opção mais barata, que em geral é $5/mês)
- `Choose a datacenter region -> NYC (1 ou 3)` (é a mais próxima das opções disponíveis)
- `Authentication -> é recomendado usar SSH Keys`, porém com usuário e senha fica mais fácil de configurar a pipeline de deploy. Escolha a opção com senha que depois é possível configurar mais chaves SSH para acessar o servidor (que é o ideal nesse caso). [Nessa página](https://github.com/Projeto-ALES/ales-website/wiki/Acesso-ao-servidor) tem o passo a passo pra gerar uma chave SSH e como acessar depois o Droplet pelo seu PC.

> Deixe em branco todas as opções que não foram especificadas aqui em cima

Se tiver tudo certo, clique em `Create Droplet`. Agora vc pode visualizar as informações, configurar e acessar o Droplet.

## Subindo os serviços

Ufa! Agora vem a parte divertida :tada: Acesse o servidor (idealmente via SSH) e siga os passos:

1. Clone o repositório do projeto (no fundo só precisamos do arquivo `docker-compose.prod.yml` mas é mais fácil dar clone no projeto todo)
2. Entre na pasta com `cd ales-website` e crie uma pasta `secrets` com `mkdir secrets`. Essa pasta vai ter basicamente os mesmos arquivos da pasta `secrets` do servidor antigo. Você pode criar 1 por 1 com `echo "secret" > nome-do-arquivo.secret`, em que `secret` é a credencial/senha especificada no arquivo. No arquivo `docker-compose.prod.yml` tem especificado todos os secrets que devem ser criados.
3. Configure as credenciais do Docker Hub no servidor com `docker login projetoales`, pressione Enter e entre com a senha da conta do Docker Hub logo em seguida
4. Baixe as imagens especificadas no `docker-compose.prod.yml` com `docker-compose -f docker-compose.prod.yml pull`
5. E finalmente rode o comando `docker stack deploy -c docker-stack.yml stack_ales` e reze pra tudo rodar sem erros :crossed_fingers:

Pra verificar, vc pode tanto listar os serviços e seus respectivos status com `docker stack services ales_stack` quanto abrir no navegador o endereço IP do Droplet.

## Migração dos Dados

//TODO

## Configuração da CloudFlare

Com a aplicação rodando sem problemas, agora podemos configurar o certificado pra garantir que o domínio tenha `https` na URL. Pra isso usamos o [CloudFlare](https://www.cloudflare.com/), que fornece isso pra gente de graça.

Faça o login no CloudFlare com a conta do ALES e acesse a seção DNS. Lá teremos 2 registros configurados: `projetosales.org` e `www`. Perceba que na aba `Conteúdo` está o IP do Droplet antigo. Basta então atualizar esses 2 registros com o IP do novo Droplet. E pronto!

> O redirecionamento deve demorar alguns minutos pra ser atualizado

## Configuração do Domínio

Com o CloudFlare configurado, agora precisamos redirecionar o domínio `projetoales.org` pros servidores da CloudFlare, que redireciona pro Droplet (já configurado na seção anterior).

Para configurar o domínio, faça login na [Locaweb](https://www.locaweb.com.br/) clicando em `Central do Cliente`. Feito isso, clique em Registro de Domínio (em Meus Produtos). Agora clique em `Administrar` (no domínio do ALES na lista de domínios) e vc deve ser redirecionado pra página com os Servidores de DNS (Master, Slave 1...). A única coisa que precisa fazer é atualizar esses servidores com os Nameservers da Cloudflare. Esses Nameservers são mostrados lá na CloudFlare após a configuração dos registros (seção anterior).

Pronto :grinning: após alguns minutos o domínio deve ser redirecionado pro IP novo

> Agora vc também pode excluir o Droplet da conta antiga

## Configuração da Pipeline de Deploy

Agora que temos uma conta nova da Digital Ocean e também um Droplet com IP novo, é necessário atualizar esses dados para que a pipeline de deploy consiga rodar. Para isso, vá nas configurações do repositório aqui no Github e escolha a opção Secrets (`Settings -> Secrets`). Agora basta atualizar os seguintes secrets com os respectivos valores:
- `DROPLET_HOST` - IP do novo Droplet
- `DROPLET_USERNAME` - usuário configurado pro Droplet
- `DROPLET_PASSWORD` - senha configurada pro Droplet