# Flowise - Low-Code LLM Apps

Este é um setup simplificado do Flowise usando Docker Compose para estudos e desenvolvimento de aplicações com LLM (Large Language Models).

## Como usar

### 1. Iniciar o Flowise
```bash
docker-compose up -d
```

### 2. Acessar a interface
- URL: http://localhost:3000
- Usuário: admin
- Senha: admin123

### 3. Parar o Flowise
```bash
docker-compose down
```

### 4. Parar e remover dados (cuidado!)
```bash
docker-compose down -v
```

## Configurações

- **Porta**: 3000 (padrão do Flowise)
- **Autenticação**: Básica ativada
- **Dados**: Persistidos no volume `flowise_data`
- **Rede**: Rede compartilhada `orion-network` (com n8n)
- **Logs**: Salvos em `/root/.flowise/logs`

## Recursos do Flowise

- Interface visual drag-and-drop para criar apps LLM
- Suporte a múltiplos provedores de LLM (OpenAI, Anthropic, etc.)
- Componentes pré-construídos para RAG, chatbots, e mais
- Integração com bases de dados e APIs
- Deploy fácil de aplicações

## Componentes principais

- **Chatflows**: Conversas interativas com LLMs
- **Agents**: Agentes autônomos com ferramentas
- **Vector Stores**: Armazenamento de embeddings
- **Document Loaders**: Carregamento de documentos
- **Text Splitters**: Divisão de texto para processamento

## Próximos passos

1. Explore os templates disponíveis
2. Configure sua primeira API key (OpenAI/Anthropic)
3. Crie um chatflow simples
4. Experimente com RAG (Retrieval Augmented Generation)
5. Construa um agente com ferramentas

## Exemplos de uso

- **Chatbot**: Interface de conversa com conhecimento específico
- **RAG System**: Sistema de perguntas e respostas sobre documentos
- **Agent**: Assistente que pode executar ações
- **Data Processing**: Processamento e análise de dados com LLM
