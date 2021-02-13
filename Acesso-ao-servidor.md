Pode-se acessar o servidor (atualmente um `droplet` da [Digital Ocean](https://www.digitalocean.com/products/droplets/)) por 2 maneiras:

### Via SSH

Para acessar o `droplet` via SSH, você deve gerar uma chave SSH localmente e "cadastrar" essa chave no `droplet`.

Pra gerar uma chave SSH localmente, basta seguir esse [tutorial](https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-openssh/) (válido pra Windows, MacOS e Linux).

> Caso você já tenha chave SSH, pode pular pro próximo passo

Agora pra "cadastrar" a sua chave no `droplet`, basta seguir esse [tutorial](https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/to-existing-droplet/). Por enquanto, o único usuário cadastrado é o `root` e o IP do servidor é `142.93.202.171`.

> Pra completar o processo de "cadastro", será necessário entrar com a senha da conta da Digital Ocean. Pergunte para um membro como acessá-la.

### Via UI da Digital Ocean

Caso você não tenha acesso via SSH ao `droplet`, você pode tentar acessá-lo pelo próprio site da [Digital Ocean](https://www.digitalocean.com/).

> Peça a um membro as credenciais para fazer o login

Feito o login, agora basta selecionar o `droplet` que está rodando e depois selecionar a opção `Access` no menu lateral.
Após isso, clique em `Launch Recovery Console` e uma nova janela com um console com acesso ao `droplet` deve ser aberto (e é isso! :tada: )