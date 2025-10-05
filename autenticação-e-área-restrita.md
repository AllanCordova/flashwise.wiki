# Wiki de Autenticação e Área Restrita do FlashWise

## Vídeo Explicativo

[https://www.youtube.com/watch?v=M7QPgExGpmk](https://www.youtube.com/watch?v=M7QPgExGpmk)

## Informações da entrega

### Sobre

* Criação da página de login e uma página específica a cada usuário.
* Mensagens de Feedback ao usuário.
* Autenticação do usuário (login).
* Áreas restritas da aplicação.
* Testes das funcionalidades implementadas.

### PRs da Entrega

[Rotas Autenticadas Admin e Usuário](https://github.com/AllanCordova/flashwise/pull/14)  

## Dados dos usuários

Para os dados de usuários foi criado um populate, neste populate é criado um usuário administrador e cinco usuários comuns. Para popular o banco de dados execute os seguintes comandos:

```bash
./run db:reset
```

```bash
./run db:populate
```

### Dados de Login Admin
EMAIL:  
```
admin@flashwise.com
```
SENHA
```
admin123
```
  
### Dados de Login Usuário
EMAIL:  
```
user1@flashwise.com  
```
SENHA
```
password123  
```

### Testes
PHPUnit
```
./run test  
```
  
PHPCS
```
./run phpcs  
```
  
PHPSTAN
```
./run phpstan  
```

### Mais Informações
Para uma explicação mais detalhada sobre os usuários admin e padrão clique [aqui](https://github.com/AllanCordova/flashwise/wiki/auth)