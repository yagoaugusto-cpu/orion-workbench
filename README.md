# Orion Bootcamp - Setup de Ferramentas

Este projeto contém setups simplificados para estudos com ferramentas de automação e LLM.

## 🛠️ Ferramentas Incluídas

### n8n - Automação de Workflows
- **Pasta**: `n8n/`
- **Porta**: 5678
- **URL**: http://localhost:5678
- **Credenciais**: admin / admin123
- **Foco**: Automação e integração de workflows

### Flowise - Low-Code LLM Apps
- **Pasta**: `flowise/`
- **Porta**: 3000
- **URL**: http://localhost:3000
- **Credenciais**: admin / admin123
- **Foco**: Criação de aplicações com LLM usando interface visual

## 🚀 Setup Inicial

### Iniciar os serviços
```bash
# Para n8n
cd n8n && docker-compose up -d

# Para Flowise (em outro terminal)
cd flowise && docker-compose up -d
```

## 🌐 Rede Compartilhada

Ambos os serviços usam a rede `orion-network` (criada automaticamente pelo Docker Compose), permitindo:
- Comunicação entre containers
- Integração entre n8n e Flowise
- Facilidade de gerenciamento

## 📋 Comandos Úteis

### Verificar status dos containers
```bash
docker ps
```

### Ver logs
```bash
# n8n
docker logs n8n

# Flowise
docker logs flowise
```

### Parar serviços
```bash
# Parar n8n
cd n8n && docker-compose down

# Parar Flowise
cd flowise && docker-compose down
```

### Limpeza completa
```bash
# Parar e remover volumes
cd n8n && docker-compose down -v
cd flowise && docker-compose down -v
```

## 🔗 Integração entre Ferramentas

Com a rede compartilhada, você pode:
- Usar webhooks do n8n para acionar flows do Flowise
- Integrar respostas de LLM do Flowise em workflows do n8n
- Criar pipelines complexos combinando automação e IA

## 📚 Próximos Passos

1. Explore os templates disponíveis em cada ferramenta
2. Configure suas primeiras integrações
3. Experimente com webhooks e APIs
4. Crie workflows que combinem ambas as ferramentas
