## Vídeo
### Explicativo
[Assista o vídeo aqui](https://youtu.be/l8pq7sO1ZJc)

## Informações da entrega
### Sobre
* Página para compartilhamento de Decks entre usuários
* Visualização dos decks compartilhados em página dedicada "Decks Compartilhados"
* Criado o modelo `DeckUserShared` (tabela pivot)
* Criado o modelo `CardUserProgress` (progresso individual por usuário)
* Criada a relação N:N entre `Deck` e `User`, através do `belongsToMany` com `deck_user_shared`
* Sistema de compartilhamento via links com tokens seguros (HMAC SHA-256)
* Cada usuário mantém seu próprio progresso de revisão independente
* Remoção automática de compartilhamentos quando Deck ou User são deletados (CASCADE)
* Services criados: `ShareTokenService`, `DeckAccessService`, `FileSystemService`
* Testes de Browser, Controller, Model e Service

### PRs da Entrega
[Implementação de Compartilhamento de Decks](https://github.com/AllanCordova/flashwise/pull/46)
  
### Dados dos usuários
Para os dados de usuário foi criado um populate, onde são criados usuários com decks pré-populados para teste.
Para popular o banco de dados execute os seguintes comandos:
```
./run db:reset
```
```
./run populate
```

### Dados de Login Admin
Email:
```
admin@flashwise.com
```
Senha:
```
admin123
```

### Dados de Login Usuário
Email:
```
user1@flashwise.com
```
Senha:
```
password123
```

### Testes
PHPUnit
```
./run test
```

Browser
```
./run test:browser
```

PHPCS
```
./run composer cs-fix-dry-run
```

PHPStan
```
./run composer phpstan
```

### Mais informações
Para mais informações consulte o arquivo `run` do repositório, nele constam todos os comandos simplificados do projeto.
