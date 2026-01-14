## Visão Geral

A **Authentication API** foi desenvolvida utilizando tecnologias modernas e estabelecidas do ecossistema .NET, com foco em performance, segurança e manutenibilidade.

---

## Framework e Linguagem

### .NET 10
- **Versão:** 10.0
- **Lançamento:** Novembro 2024
- **Tipo:** Long-Term Support (LTS)
- **Características:**
  - Performance otimizada
  - Suporte nativo para cloud
  - Melhorias em AOT (Ahead-of-Time compilation)
  - Recursos avançados de C# 14

### C# 14.0
- **Primary Constructors** - Sintaxe simplificada para construtores
- **Collection Expressions** - Inicialização moderna de coleções
- **Enhanced Pattern Matching** - Melhorias em pattern matching
- **Nullable Reference Types** - Segurança contra null references

---

## Arquitetura e Padrões

### Clean Architecture
A aplicação segue os princípios de Clean Architecture propostos por Robert C. Martin:
- **Separação de Responsabilidades** - Cada camada tem um propósito específico
- **Independência de Frameworks** - Lógica de negócio desacoplada de detalhes técnicos
- **Testabilidade** - Facilita testes unitários e de integração
- **Inversão de Dependências** - Camadas internas não conhecem camadas externas

### CQRS Pattern (Command Query Responsibility Segregation)
Implementado via MediatR:
- **Commands** - Operações que modificam estado (Create, Update, Delete)
- **Queries** - Operações de leitura (Get, List, Search)
- **Handlers** - Processadores isolados para cada operação
- **Benefícios:**
  - Separação clara de responsabilidades
  - Facilita otimizações específicas
  - Melhor rastreabilidade de operações

### Repository Pattern
Abstração de acesso a dados:
- **Interfaces na camada Domain** - Contratos definidos no domínio
- **Implementação na camada Infrastructure** - Detalhes de persistência isolados
- **Benefícios:**
  - Facilita troca de tecnologia de persistência
  - Simplifica testes com mocks
  - Centraliza lógica de acesso a dados

### Pipeline Behavior Pattern
Implementado para validação automática:
- **ValidationBehavior** - Intercepta requisições antes dos handlers
- **Validação Automática** - Aplica FluentValidation automaticamente
- **Extensível** - Permite adicionar behaviors para logging, caching, etc.

---

## Bibliotecas e Pacotes

### API Layer (`Auth.Api`)

#### Microsoft.AspNetCore.OpenApi (10.0.1)
- **Propósito:** Geração automática de especificação OpenAPI/Swagger
- **Uso:** Documentação automática da API
- **Características:**
  - Suporte a OpenAPI 3.0
  - Integração nativa com ASP.NET Core
  - Metadados de endpoints automáticos

#### Scalar.AspNetCore (1.2.60)
- **Propósito:** Documentação interativa moderna da API
- **Uso:** Interface visual para testar endpoints
- **Características:**
  - UI moderna e responsiva
  - Suporte a Dark/Light mode
  - Testes de API integrados
  - Alternativa moderna ao Swagger UI

#### MediatR (12.4.1)
- **Propósito:** Implementação do padrão Mediator
- **Uso:** Orquestração de Commands e Queries
- **Características:**
  - Desacoplamento entre controllers e lógica de negócio
  - Pipeline de behaviors extensível
  - Suporte a notificações

---

### Application Layer (`Auth.Application`)

#### MediatR (12.4.1)
- **Handlers** - Processamento de Commands/Queries
- **Behaviors** - Pipeline de validação e outros cross-cutting concerns

#### FluentValidation (11.9.2)
- **Propósito:** Validação de objetos com API fluente
- **Uso:** Validação de Commands e DTOs
- **Características:**
  - Sintaxe expressiva e legível
  - Validações complexas e customizadas
  - Mensagens de erro personalizadas
  - Validações assíncronas
  - Validações dependentes

**Exemplo de uso:**
```csharp
RuleFor(x => x.Email)
    .NotEmpty().WithMessage("Email é obrigatório")
    .EmailAddress().WithMessage("Email inválido")
    .MaximumLength(100);
```

#### FluentValidation.DependencyInjectionExtensions (11.9.2)
- **Propósito:** Integração do FluentValidation com DI do ASP.NET Core
- **Uso:** Registro automático de validators
- **Características:**
  - Registro automático via assembly scanning
  - Integração com pipeline do MediatR

#### BCrypt.Net-Next (4.0.3)
- **Propósito:** Hashing seguro de senhas
- **Uso:** Criptografia de senhas de usuários
- **Características:**
  - Algoritmo BCrypt (Blowfish)
  - Salt automático
  - Enhanced hashing para maior segurança
  - Proteção contra ataques de força bruta

**Características de Segurança:**
- **Work Factor Configurável** - Controla iterações de hashing
- **Salt Automático** - Cada senha tem um salt único
- **Resistente a Rainbow Tables** - Salt torna pré-computação inviável
- **Enhanced Mode** - SHA-384 antes do BCrypt para senhas longas

---

### Infrastructure Layer (`Auth.Infrastructure`)

#### MongoDB.Driver (2.28.0)
- **Propósito:** Cliente oficial do MongoDB para .NET
- **Uso:** Persistência de dados NoSQL
- **Características:**
  - API assíncrona completa
  - Suporte a LINQ
  - Agregações complexas
  - Change Streams
  - Transactions

**Por que MongoDB?**
- **Flexibilidade de Schema** - Ideal para evolução rápida do modelo
- **Performance** - Leitura/escrita rápidas
- **Escalabilidade Horizontal** - Sharding nativo
- **Document Model** - Mapeia naturalmente para objetos C#

#### BCrypt.Net-Next (4.0.3)
- Usado também na camada Infrastructure para implementação do EncryptionService

#### Microsoft.Extensions.Options.ConfigurationExtensions (8.0.0)
- **Propósito:** Padrão Options para configurações fortemente tipadas
- **Uso:** Configuração do MongoDB e outros serviços
- **Características:**
  - Type-safe configuration
  - Validação de configurações
  - Recarregamento automático
  - Integração com appsettings.json

**Exemplo:**
```csharp
services.Configure<MongoDbSettings>(
    configuration.GetSection(MongoDbSettings.SectionName)
);
```

---

## Banco de Dados

### MongoDB
- **Versão Recomendada:** 6.0 ou superior
- **Tipo:** NoSQL Document Database
- **Motor:** WiredTiger (padrão)

#### Características Utilizadas

**Collections:**
- `users` - Armazenamento de usuários

**Índices:**
- `email` - Unique index para garantir unicidade
- `username` - Unique index para garantir unicidade
- `createdAt` - Para queries ordenadas por data

**Recursos:**
- **BSON** - Formato binário otimizado para JSON
- **Atomic Operations** - Operações atômicas em documentos
- **Schema Validation** - Validação opcional de schema

#### Estrutura de Documento User

```json
{
  "_id": ObjectId("..."),
  "username": "joaosilva",
  "email": "joao.silva@example.com",
  "passwordHash": "$2a$11$...",
  "role": 0,
  "createdAt": ISODate("2024-01-15T10:30:00Z"),
  "updatedAt": null,
  "isEmailConfirmed": false
}
```

---

## Ferramentas de Desenvolvimento

### IDEs Suportadas
- **Visual Studio 2022** (17.12+) - Recomendado
- **Visual Studio Code** - Com extensões C# DevKit
- **JetBrains Rider** - Excelente alternativa

### Ferramentas de Teste
- **xUnit** - Framework de testes (planejado)
- **Moq** - Biblioteca de mocking (planejado)
- **FluentAssertions** - Assertions legíveis (planejado)

### Ferramentas de Qualidade
- **EditorConfig** - Padrões de código
- **Analyzers** - Análise estática de código
- **SonarLint** - Qualidade de código (recomendado)

---

## DevOps e Infraestrutura

### Containerização
- **Docker** - Para MongoDB e aplicação
- **Docker Compose** - Orquestração local

### CI/CD (Planejado)
- **GitHub Actions** - Pipeline de CI/CD
- **Azure DevOps** - Alternativa

### Cloud (Planejado)
- **MongoDB Atlas** - MongoDB gerenciado
- **Azure App Service** - Hosting da API
- **Azure Key Vault** - Gerenciamento de secrets

---

## Versionamento e Compatibilidade

### Versões Mínimas Requeridas
- **.NET SDK:** 10.0 ou superior
- **MongoDB:** 5.0 ou superior (6.0+ recomendado)
- **C# Language Version:** 14.0

### Compatibilidade de Plataforma
- **Windows:** 10/11, Server 2016+
- **Linux:** Ubuntu 20.04+, Debian 11+, RHEL 8+
- **macOS:** 12.0+ (Monterey)

---

## Dependências Transitivas Importantes

### ASP.NET Core 10.0
- `Microsoft.AspNetCore.Http`
- `Microsoft.Extensions.DependencyInjection`
- `Microsoft.Extensions.Logging`
- `System.Text.Json`

### MongoDB.Driver
- `DnsClient` - Resolução de DNS SRV records
- `MongoDB.Bson` - Serialização BSON
- `MongoDB.Libmongocrypt` - Criptografia client-side (opcional)

---

## Considerações de Performance

### Otimizações Aplicadas
- **Async/Await** - Operações I/O assíncronas
- **Connection Pooling** - MongoDB driver gerencia pool de conexões
- **Minimal API** - Overhead reduzido de controllers
- **Source Generators** - Compilação otimizada

### Benchmarks Esperados
- **Registro de Usuário:** < 200ms (com MongoDB local)
- **Validação:** < 10ms
- **Hashing BCrypt:** ~100ms (work factor 11)

---

## Segurança

### Práticas Implementadas
- ✅ **Hashing Seguro** - BCrypt com salt automático
- ✅ **Validação Robusta** - FluentValidation em múltiplas camadas
- ✅ **HTTPS** - TLS 1.2+ por padrão
- ✅ **Input Sanitization** - Validação de entrada
- ✅ **Error Handling** - Não expõe stack traces em produção

### Práticas Planejadas
- 🔄 **JWT Authentication** - Tokens seguros
- 🔄 **Rate Limiting** - Proteção contra brute force
- 🔄 **CORS** - Configuração adequada
- 🔄 **Security Headers** - HSTS, CSP, etc.

---

## Referências

### Documentação Oficial
- [.NET 10 Documentation](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-10)
- [MongoDB .NET Driver](https://mongodb.github.io/mongo-csharp-driver/)
- [MediatR Documentation](https://github.com/jbogard/MediatR)
- [FluentValidation Documentation](https://docs.fluentvalidation.net/)

### Artigos e Recursos
- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [CQRS Pattern - Martin Fowler](https://martinfowler.com/bliki/CQRS.html)
- [BCrypt Best Practices](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

**Última atualização:** Janeiro 2024  
**Versão do Documento:** 1.0
