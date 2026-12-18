# Controle-horas

Sistema simples para registro e visualização de horas extras, com autenticação básica e persistência de dados.

## Funcionalidades

- Registro de horas extras
- Visualização pública das horas extras
- Gerenciamento completo (adicionar, editar, remover) via interface protegida
- Flag "lancado" para marcar registros como processados

## Tecnologias Utilizadas

- Node.js (v20+)
- Express.js
- Docker e Docker Compose

## Como Executar

### Usando Docker (recomendado)

```bash
# Construir e iniciar o container
docker-compose up -d

# Parar o container
docker-compose down
```

O serviço ficará disponível em `http://localhost:3080`.

### Execução Local

```bash
# Instalar dependências
npm install

# Iniciar o servidor
npm start
```

## Variáveis de Ambiente

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `PORT` | Porta em que o servidor será executado | `3000` |
| `AUTH_USER` | Usuário para autenticação básica | `visitante` |
| `AUTH_PASS` | Senha para autenticação básica | `teste2026` |

## Estrutura do Projeto

```
/
├── docker-compose.yml    # Configuração do Docker Compose
├── Dockerfile            # Configuração do container Docker
├── package.json          # Dependências do Node.js
├── server.js             # Servidor Express principal
├── README.md             # Documentação básica
├── data/
│   └── dados.json        # Arquivo de persistência dos dados
└── public/
    ├── admin.html        # Interface de administração (protegida)
    └── index.html        # Interface de visualização (pública)
```

## Documentação Completa

Para mais informações sobre o projeto, consulte [DOCUMENTACAO.md](DOCUMENTACAO.md).