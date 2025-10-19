# Design Document

## Overview

O Discord AI Bot é uma aplicação Node.js que integra com a API do Discord e o Google Gemini para fornecer respostas inteligentes quando mencionado em servidores. A arquitetura é baseada em eventos, processando mensagens em tempo real e gerando respostas contextuais através de IA.

## Architecture

```mermaid
graph TB
    A[Discord Message] --> B[Bot Event Handler]
    B --> C{Bot Mentioned?}
    C -->|Yes| D[Extract Context]
    C -->|No| E[Ignore Message]
    D --> F[Load Custom Prompt]
    F --> G[Send to Gemini API]
    G --> H[Process AI Response]
    H --> I[Send Discord Reply]
    G -->|Error| J[Send Error Message]
```

### Core Components

1. **Discord Client**: Gerencia conexão e eventos do Discord
2. **Message Handler**: Processa mensagens e detecta menções
3. **AI Service**: Interface com a API do Gemini
4. **Config Manager**: Gerencia configurações e prompt personalizado
5. **Logger**: Sistema de logs para debugging e monitoramento

## Components and Interfaces

### Discord Client
```typescript
interface DiscordClient {
  connect(): Promise<void>
  onMessage(handler: MessageHandler): void
  sendMessage(channelId: string, content: string): Promise<void>
  setTyping(channelId: string): Promise<void>
}
```

### Message Handler
```typescript
interface MessageHandler {
  isBotMentioned(message: Message): boolean
  extractContext(message: Message): string
  processMessage(message: Message): Promise<void>
}
```

### AI Service
```typescript
interface AIService {
  generateResponse(context: string, customPrompt?: string): Promise<string>
  isHealthy(): Promise<boolean>
}
```

### Config Manager
```typescript
interface ConfigManager {
  loadConfig(): Config
  getCustomPrompt(): string
  reloadPrompt(): void
  validateConfig(config: Config): boolean
}
```

## Data Models

### Message Context
```typescript
interface MessageContext {
  content: string
  author: string
  channel: string
  timestamp: Date
  mentions: string[]
}
```

### Bot Configuration
```typescript
interface BotConfig {
  discord: {
    token: string
    clientId: string
  }
  gemini: {
    apiKey: string
    model: string
    maxTokens?: number
  }
  bot: {
    responseTimeout: number
    maxResponseLength: number
    promptFile: string
  }
}
```

### AI Response
```typescript
interface AIResponse {
  content: string
  tokens: number
  model: string
  timestamp: Date
}
```

## Error Handling

### Discord Connection Errors
- Implementar retry automático com backoff exponencial
- Log detalhado de falhas de conexão
- Graceful shutdown em caso de falhas críticas

### Gemini API Errors
- Timeout handling (10 segundos)
- Rate limiting com retry
- Fallback para mensagens de erro amigáveis
- Validação de resposta da API

### Message Processing Errors
- Try-catch em todos os handlers de mensagem
- Continuidade do bot mesmo com falhas individuais
- Log de erros sem exposição de dados sensíveis

## Testing Strategy

### Unit Tests
- Testes para cada componente isoladamente
- Mocks para APIs externas (Discord, Gemini)
- Validação de configurações
- Testes de formatação de mensagens

### Integration Tests
- Testes de fluxo completo com APIs mockadas
- Validação de eventos do Discord
- Testes de timeout e error handling

### Manual Testing
- Testes em servidor Discord de desenvolvimento
- Validação de diferentes tipos de menções
- Testes de performance com mensagens longas

## Security Considerations

### Token Management
- Tokens armazenados em variáveis de ambiente
- Nunca fazer log de tokens ou chaves API
- Validação de permissões do bot no Discord

### Content Filtering
- Validação básica de conteúdo antes de enviar para Gemini
- Limitação de tamanho de mensagens
- Rate limiting por usuário se necessário

## Deployment Architecture

### File Structure
```
discord-ai-bot/
├── src/
│   ├── bot/
│   │   ├── client.ts
│   │   └── handlers/
│   ├── services/
│   │   ├── ai.ts
│   │   └── config.ts
│   ├── types/
│   └── utils/
├── config/
│   ├── config.json
│   └── prompt.txt
├── package.json
└── README.md
```

### Environment Variables
- `DISCORD_TOKEN`: Token do bot Discord
- `GEMINI_API_KEY`: Chave da API do Gemini
- `NODE_ENV`: Ambiente de execução
- `LOG_LEVEL`: Nível de logging

## Performance Considerations

### Response Time
- Target: < 5 segundos para respostas típicas
- Timeout de 10 segundos para Gemini API
- Indicador de digitação durante processamento

### Memory Management
- Não armazenar histórico de mensagens
- Cleanup de objetos temporários
- Monitoramento de uso de memória

### Rate Limiting
- Respeitar limites da API do Discord
- Implementar queue para mensagens se necessário
- Rate limiting da API do Gemini