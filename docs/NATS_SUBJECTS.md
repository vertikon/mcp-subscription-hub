# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-subscription-hub.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-subscription-hub.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-subscription-hub.state.mcp.create` - Criação de novo MCP
- `mcp-subscription-hub.state.mcp.update` - Atualização de MCP existente
- `mcp-subscription-hub.state.mcp.delete` - Exclusão de MCP
- `mcp-subscription-hub.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-subscription-hub.state.events.>` - Todos os eventos de estado
- `mcp-subscription-hub.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-subscription-hub.state.events.template` - Eventos relacionados a templates
- `mcp-subscription-hub.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-subscription-hub.state.cache.invalidate` - Invalidação de cache
- `mcp-subscription-hub.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-subscription-hub.mcp.generate` - Geração de projeto MCP
- `mcp-subscription-hub.mcp.validate` - Validação de projeto MCP
- `mcp-subscription-hub.mcp.deploy` - Deploy de projeto MCP
- `mcp-subscription-hub.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-subscription-hub.mcp.handlers.>` - Todos os handlers MCP
- `mcp-subscription-hub.mcp.handlers.tools` - Handlers de tools
- `mcp-subscription-hub.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-subscription-hub.ai.chat` - Requisições de chat
- `mcp-subscription-hub.ai.rag` - Operações de RAG
- `mcp-subscription-hub.ai.memory` - Operações de memória
- `mcp-subscription-hub.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-subscription-hub.ai.models.>` - Operações com modelos
- `mcp-subscription-hub.ai.models.load` - Carregamento de modelo
- `mcp-subscription-hub.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-subscription-hub.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-subscription-hub.infrastructure.storage.>` - Operações de storage
- `mcp-subscription-hub.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-subscription-hub.services.orchestration.>` - Operações de orquestração
- `mcp-subscription-hub.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-subscription-hub.monitoring.metrics.>` - Publicação de métricas
- `mcp-subscription-hub.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-subscription-hub.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-subscription-hub.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-subscription-hub.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-subscription-hub.<componente>.<evento>` ou `mcp-subscription-hub.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-subscription-hub-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-subscription-hub.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-subscription-hub.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-subscription-hub.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-subscription-hub.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

