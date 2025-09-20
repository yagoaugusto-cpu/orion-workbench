# n8n - Automação de Workflows

Este é um setup simplificado do n8n usando Docker Compose para estudos e desenvolvimento.

## Como usar

### 1. Iniciar o n8n
```bash
docker-compose up -d
```

### 2. Acessar a interface
- URL: http://localhost:5678
- Usuário: admin
- Senha: admin123

### 3. Parar o n8n
```bash
docker-compose down
```

### 4. Parar e remover dados (cuidado!)
```bash
docker-compose down -v
```

## Configurações

- **Porta**: 5678 (padrão do n8n)
- **Autenticação**: Básica ativada
- **Dados**: Persistidos no volume `n8n_data`
- **Rede**: Rede compartilhada `orion-network` (com Flowise)

## Recursos do n8n

- Automação de workflows visuais
- Integração com mais de 200 serviços
- Execução de código personalizado
- Webhooks para integrações
- Agendamento de tarefas

## Próximos passos

1. Explore os templates disponíveis
2. Conecte suas primeiras integrações
3. Crie workflows simples
4. Experimente com webhooks
