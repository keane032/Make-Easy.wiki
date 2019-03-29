# Padrões de Desenvolvimento

## Criando uma _branche_ de acordo com a _issue_ que deseja referênciar:
Para criar uma _issue_ que referencie uma _branch_, use o comando abaixo.
```sh
# Acessa a dev
$ git checkout dev

# Puxa as atualizaçãoes
$ git pull origin dev

# Cria a branch de desenvolvimento
$ git checkout -b [##-issue] dev
```
## Padrão de mensagem de Commit
O _commit_ terá o seguinte padrão:

```sh
$ git commit -m "[#123] Mensagem clara e direta do que se trata o commit"
```
- Onde o `[#123]` é o _id_ da _issue_.