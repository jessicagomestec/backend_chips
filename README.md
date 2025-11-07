# Backend - Gestão de Chips

## Configuração

1. **Instalar dependências:**
```bash
npm install
```

2. **Iniciar PostgreSQL com Docker:**
```bash
docker-compose up -d
```

3. **Executar migrações:**
```bash
npm run db:migrate
```

4. **Iniciar servidor:**
```bash
npm run dev
```

## API Endpoints

### Chips
- `GET /api/chips` - Listar chips
- `POST /api/chips` - Criar chip
- `PUT /api/chips/:id` - Atualizar chip
- `DELETE /api/chips/:id` - Deletar chip

### Recargas
- `GET /api/recargas` - Listar recargas
- `POST /api/recargas` - Criar recarga (com upload)
- `GET /api/recargas/estatisticas?periodo=mes|ano` - Estatísticas

## Estatísticas Disponíveis
- Total Gasto no Período
- Média Mensal
- Maior Recarga
- Total de Recargas