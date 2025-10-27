### Vídeo Explicativo
[Assista Aqui](https://www.youtube.com/watch?v=oYEuBBinjNY)

## Informações da entrega
### Sobre
* Criação de Decks e Cards
* Listagem de Decks
* Visualização de um Deck específico com estatísticas
* Atualização de Decks e Cards
* Exclusão de Decks e Cards
* Isolamento de dados por usuário (cada usuário gerencia apenas seus próprios recursos)

### PRs da Entrega
[CRUD de Decks e Cards com Isolamento de Dados por Usuário](https://github.com/AllanCordova/flashwise/pull/34)
  
### Dados dos usuários
Para os dados de usuários foi criado um populate que cria um administrador e cinco usuários normais.  
Para o administrador foi criado um deck de exemplo.

Para popular o banco de dados execute os seguintes comandos:
```bash
./run db:reset
```
```bash
./run db:populate
```

### Dados de Login Administrador
EMAIL:
```
admin@flashwise.com
```
SENHA:
```
admin123
```

### Dados de Login Usuários Normais
EMAIL:
```
user1@flashwise.com
user2@flashwise.com
user3@flashwise.com
user4@flashwise.com
user5@flashwise.com
```
SENHA:
```
password123
```

### Testes
PHPUnit
```bash
./run test
```

PHPCS
```bash
./run composer cs-fix-dry-run
```

PHPStan
```bash
./run phpstan
```