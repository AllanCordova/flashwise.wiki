## Vídeo Explicativo

[Acesse o vídeo aqui!](https://www.youtube.com/watch?v=ctLoGqAjjYg)

## Informações da entrega
### Sobre
* Criação do modelo Material
* Relação do Material com Deck (1:N)
* Upload de arquivos/materiais (PDFs)
* Sistema de filtros para os decks
* CRUD completo de materiais
* Service Layer para gerenciar upload de arquivos
* Testes das classes

### PRs da Entrega
[Galeria de Arquivos 1:N](https://github.com/AllanCordova/flashwise/pull/39)  
  
### Dados dos usuários
Para os dados de usuários e decks foram criados populates. Neste populate é criado 2 usuários com diferentes quantidades de decks.  
Para popular o banco de dados execute os seguintes comandos:  
```
./run db:reset  
```
```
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

### Importante: Configuração de Upload
Se você clonou o projeto pela primeira vez, é necessário reconstruir as imagens Docker para aplicar as configurações de upload (limite de 20MB):

```
./run down
docker compose build --no-cache
./run up -d
```
  
### Testes
PHPUnit
```
./run test  
```

Codeception (Acceptance)
```
./run test:browser
```
  
PHPCS
```
./run phpcs  
```
  
PHPSTAN
```
./run phpstan  
```

### Mais informações
Para mais informações consulte o arquivo run do repositório, nele consta todos os comandos simplificados do projeto.
