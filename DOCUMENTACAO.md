# Documentação do Projeto Controle de Horas Extras
*Versão lançada em 17/12/2026*

Este projeto é um sistema simples para registro e visualização de horas extras, com autenticação básica e persistência de dados.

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

## Tecnologias Utilizadas

- **Node.js** (v20+): Plataforma JavaScript server-side
- **Express.js**: Framework web para Node.js
- **Docker**: Contêinerização da aplicação
- **Docker Compose**: Orquestração de serviços

## Configuração e Execução

### Pré-requisitos

- Docker e Docker Compose instalados
- Node.js (opcional, apenas para desenvolvimento local)

### Execução com Docker

```bash
# Construir e iniciar o container
docker-compose up -d

# Parar o container
docker-compose down
```

O serviço ficará disponível em `http://localhost:3080`.

### Execução Local (Desenvolvimento)

```bash
# Instalar dependências
npm install

# Iniciar o servidor
npm start
```

O servidor será iniciado na porta 3000 (ou na porta especificada na variável de ambiente `PORT`).

## Variáveis de Ambiente

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `PORT` | Porta em que o servidor será executado | `3000` |
| `AUTH_USER` | Usuário para autenticação básica | `visitante` |
| `AUTH_PASS` | Senha para autenticação básica | `teste2026` |

## Estrutura do Servidor (server.js)

### Rotas Públicas

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/` | Retorna a página inicial (index.html) |
| `GET` | `/api/horas` | Lista todos os registros de horas extras (ordenados por data decrescente) |

### Rotas Protegidas (requer autenticação básica)

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/admin` | Retorna a página de administração (admin.html) |
| `GET` | `/admin.html` | Redireciona para `/admin` |
| `POST` | `/api/horas` | Adiciona um novo registro de horas extras |
| `PUT` | `/api/horas/:id` | Edita um registro existente |
| `DELETE` | `/api/horas/:id` | Remove um registro |

### Estrutura dos Dados

Os dados são armazenados em `data/dados.json` no seguinte formato:

```json
[
  {
    "id": "123456789",
    "data": "2024-01-15",
    "minutos": 120,
    "observacao": "Horas extras por projeto X",
    "lancado": true
  }
]
```

### Autenticação

O sistema utiliza autenticação básica (HTTP Basic Auth) para proteger as rotas de administração. As credenciais são configuradas via variáveis de ambiente (`AUTH_USER` e `AUTH_PASS`).

## Docker

### Dockerfile

- Base: `node:20-alpine` (imagem leve do Node.js)
- Instala as dependências em modo de produção
- Copia os arquivos do servidor e da interface
- Expõe a porta 3000
- Executa o comando `npm start`

### docker-compose.yml

- Define o serviço `horas-extras`
- Mapeia a porta 3080 para 3000
- Configura as variáveis de ambiente para autenticação
- Montagem de volume para persistência dos dados (`./data:/app/data`)
- Reinicia automaticamente a menos que seja parado manualmente

## Persistência de Dados

Os dados são armazenados em `data/dados.json` dentro do container. O volume montado garante que os dados persistam mesmo após a reconstrução do container.

## Interface

### Página Pública (index.html)

- Exibe todos os registros de horas extras
- Não requer autenticação
- Atualiza automaticamente os dados da API

### Página de Administração (admin.html)

- Permite adicionar, editar e remover registros
- Requer autenticação básica
- Interface para gerenciamento completo dos dados

## API

### GET /api/horas

Retorna todos os registros de horas extras, ordenados por data (decrescente).

**Resposta:**
```json
[
  {
    "id": "123456789",
    "data": "2024-01-15",
    "minutos": 120,
    "observacao": "Horas extras por projeto X",
    "lancado": true
  }
]
```

### POST /api/horas

Adiciona um novo registro de horas extras.

**Corpo da requisição:**
```json
{
  "data": "2024-01-15",
  "minutos": 120,
  "observacao": "Horas extras por projeto X",
  "lancado": true
}
```

**Resposta (sucesso):**
```json
{
  "id": "123456789",
  "data": "2024-01-15",
  "minutos": 120,
  "observacao": "Horas extras por projeto X",
  "lancado": true
}
```

### PUT /api/horas/:id

Edita um registro existente.

**Corpo da requisição:**
```json
{
  "data": "2024-01-15",
  "minutos": 150,
  "observacao": "Atualização das horas extras",
  "lancado": false
}
```

### DELETE /api/horas/:id

Remove um registro.

**Resposta (sucesso):**
```json
{
  "sucesso": true
}
```

## Considerações de Segurança

- A autenticação básica envia credenciais em texto plano (Base64). Para produção, considere usar HTTPS e autenticação mais robusta.
- Os dados são armazenados localmente em JSON. Para produção, considere usar um banco de dados mais seguro.
- As credenciais padrão são expostas no docker-compose.yml. Em produção, use segredos do Docker ou variáveis de ambiente externas.

## Desenvolvimento

### Estrutura do Código

- **server.js**: Contém toda a lógica do servidor Express
- **Funções auxiliares**: `lerDados()` e `salvarDados()` para manipulação do arquivo JSON
- **Middleware**: `exigirAuth()` para autenticação básica
- **Rotas**: Separadas em públicas e protegidas

### Boas Práticas

- Validação de dados nas rotas POST e PUT
- Tratamento de erros básico
- Persistência de dados com verificação de existência do diretório
- Ordenação dos dados antes de retornar na API

## Possíveis Melhorias

1. Adicionar validação mais robusta dos dados
2. Implementar paginação na API
3. Adicionar autenticação mais segura (JWT, OAuth)
4. Implementar backup automático dos dados
5. Adicionar testes unitários e de integração
6. Melhorar a interface com mais recursos (filtros, gráficos)
7. Adicionar suporte a múltiplos usuários com diferentes níveis de acesso

## Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.
