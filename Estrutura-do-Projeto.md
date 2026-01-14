Este documento descreve a organização de pastas e arquivos do projeto Authentication API.

---

## Estrutura Geral

```
AuthenticationAPI/
├── src/                              # Código fonte
│   ├── Auth.Api/                     # Camada de Apresentação
│   ├── Auth.Application/             # Camada de Aplicação
│   ├── Auth.Domain/                  # Camada de Domínio
│   ├── Auth.Infrastructure/          # Camada de Infraestrutura
│   └── Auth.Test/                    # Testes
├── docs/                             # Documentação
│   └── wiki/                         # Wiki completa
├── .gitignore                        # Arquivos ignorados pelo Git
├── README.md                         # Documentação principal
├── LICENSE                           # Licença MIT
└── AuthenticationAPI.sln             # Solution do Visual Studio
```

---

## Camada: Auth.Api

**Responsabilidade:** Expor endpoints REST e configurar a aplicação.

```
Auth.Api/
├── Controllers/
│   └── v1/
│       └── AuthenticationController.cs     # Controller de autenticação (v1)
├── Configuration/
│   └── Bootstrapper.cs                     # Configuração de DI e serviços
├── Middleware/
│   └── ExceptionHandlingMiddleware.cs      # Middleware de exceções global
├── Properties/
│   └── launchSettings.json                 # Perfis de execução
├── Program.cs                              # Entry point da aplicação
├── appsettings.json                        # Configurações gerais
├── appsettings.Development.json            # Configurações de desenvolvimento
└── Auth.Api.csproj                         # Arquivo de projeto
```

### Arquivos Principais

#### `Program.cs`
Entry point da aplicação. Configura:
- Services (DI)
- Middleware pipeline
- Endpoints
- OpenAPI/Scalar

#### `Bootstrapper.cs`
Centraliza toda configuração de injeção de dependências:
- MongoDB
- MediatR
- FluentValidation
- Repositories
- Services

#### `ExceptionHandlingMiddleware.cs`
Captura e trata exceções globalmente:
- `ValidationException` → 400
- `UserAlreadyExistsException` → 409
- `InvalidUserDataException` → 400
- Outras → 500

---

## Camada: Auth.Application

**Responsabilidade:** Lógica de aplicação, casos de uso (Commands/Queries).

```
Auth.Application/
├── Commands/
│   └── Register/
│       ├── RegisterUserCommandHandler.cs   # Handler do comando de registro
│       └── RegisterUserCommandValidator.cs # Validações do comando
├── Queries/                                # (Futuro) Queries de leitura
├── Behaviors/
│   └── ValidationBehavior.cs              # Pipeline behavior de validação
├── DTOs/
│   ├── RegisterRequestDTO.cs              # Request do registro
│   ├── RegisterResponseDTO.cs             # Response do registro
│   ├── LoginRequestDTO.cs                 # Request do login
│   └── LoginResponseDTO.cs                # Response do login
├── Interfaces/
│   └── IEncryptionService.cs              # Interface de criptografia
├── Constants/
│   └── ValidationMessages.cs              # Mensagens de validação centralizadas
└── Auth.Application.csproj                # Arquivo de projeto
```

### Padrões de Nomenclatura

#### Commands
- **Formato:** `{Ação}{Entidade}Command.cs`
- **Exemplos:** 
  - `RegisterUserCommand.cs`
  - `UpdateUserCommand.cs`
  - `DeleteUserCommand.cs`

#### Handlers
- **Formato:** `{Ação}{Entidade}CommandHandler.cs`
- **Exemplos:**
  - `RegisterUserCommandHandler.cs`
  - `UpdateUserCommandHandler.cs`

#### Validators
- **Formato:** `{Ação}{Entidade}CommandValidator.cs`
- **Exemplos:**
  - `RegisterUserCommandValidator.cs`
  - `UpdateUserCommandValidator.cs`

#### DTOs
- **Formato:** `{Contexto}{Request|Response}DTO.cs`
- **Exemplos:**
  - `RegisterRequestDTO.cs`
  - `RegisterResponseDTO.cs`
  - `LoginRequestDTO.cs`

---

## Camada: Auth.Domain

**Responsabilidade:** Núcleo do negócio, entidades e contratos.

```
Auth.Domain/
├── Entities/
│   ├── User.cs                            # Entidade de usuário
│   └── Interface/
│       └── IBaseEntity.cs                 # Interface base para entidades
├── Commands/
│   └── Register/
│       └── RegisterUserCommand.cs         # Command de registro (Domain)
├── Queries/                               # (Futuro) Queries
├── Interfaces/
│   ├── IUserRepository.cs                 # Interface de repositório de usuário
│   └── IBaseRepository.cs                 # Interface base de repositório
├── Enums/
│   └── UserRolesEnum.cs                   # Enum de roles de usuário
├── Exceptions/
│   ├── UserAlreadyExistsException.cs      # Exceção de usuário existente
│   └── InvalidUserDataException.cs        # Exceção de dados inválidos
└── Auth.Domain.csproj                     # Arquivo de projeto
```

### Características Importantes

#### ⚠️ Sem Dependências
A camada Domain **NÃO deve referenciar** nenhuma outra camada ou framework externo.

#### Entidades
- Contêm lógica de negócio
- Validações básicas
- Atributos MongoDB (BsonElement, BsonRequired)

#### Interfaces
- Definem contratos de repositórios
- Implementadas na camada Infrastructure

#### Exceções
- Exceções de negócio específicas
- Herdadas de `Exception`

---

## Camada: Auth.Infrastructure

**Responsabilidade:** Implementação de detalhes técnicos (persistência, serviços).

```
Auth.Infrastructure/
├── Persistence/
│   └── MongoDbContext.cs                  # Contexto do MongoDB
├── Repositories/
│   ├── BaseRepository.cs                  # Implementação base de repositório
│   └── UserRepository.cs                  # Implementação de repositório de usuário
├── Services/
│   └── EncryptionService.cs               # Serviço de criptografia
├── Configuration/
│   └── MongoDbSettings.cs                 # Settings do MongoDB
└── Auth.Infrastructure.csproj             # Arquivo de projeto
```

### Responsabilidades de Cada Componente

#### `MongoDbContext<T>`
- Gerencia conexão com MongoDB
- Fornece `IMongoCollection<T>`
- Genérico para reutilização

#### `BaseRepository<T>`
- Implementação genérica de CRUD
- `CreateAsync`, `GetByIdAsync`, `UpdateAsync`, `DeleteAsync`
- Reutilizável para múltiplas entidades

#### `UserRepository`
- Especialização do `BaseRepository<User>`
- Métodos específicos: `GetByEmailAsync`, `GetByUsernameAsync`

#### `EncryptionService`
- Implementa `IEncryptionService`
- Usa AES para criptografia simétrica
- ⚠️ Chave hardcoded apenas para exemplo

---

## Camada: Auth.Test

**Responsabilidade:** Testes unitários e de integração.

```
Auth.Test/
├── Unit/                                  # Testes unitários
│   ├── Commands/
│   ├── Validators/
│   └── Repositories/
├── Integration/                           # Testes de integração
│   └── Controllers/
├── Fixtures/                              # Dados de teste
└── Auth.Test.csproj                       # Arquivo de projeto
```

**Nota:** Estrutura planejada, ainda não implementada.

---

## Documentação

```
docs/
└── wiki/
    ├── HOME.md                            # Índice da wiki
    ├── INSTALLATION.md                    # Guia de instalação
    ├── ARCHITECTURE.md                    # Arquitetura detalhada
    ├── TECHNOLOGIES.md                    # Stack tecnológico
    ├── API_ENDPOINTS.md                   # Referência de endpoints
    ├── PROJECT_STRUCTURE.md               # Este arquivo
    └── (outros arquivos de documentação)
```

---

## Convenções de Nomenclatura

### Arquivos C#

| Tipo | Convenção | Exemplo |
|------|-----------|---------|
| Classes | PascalCase | `UserRepository.cs` |
| Interfaces | I + PascalCase | `IUserRepository.cs` |
| Commands | {Verbo}Command | `RegisterUserCommand.cs` |
| Handlers | {Verbo}Handler | `RegisterUserCommandHandler.cs` |
| Validators | {Verbo}Validator | `RegisterUserCommandValidator.cs` |
| DTOs | {Nome}DTO | `RegisterRequestDTO.cs` |
| Exceptions | {Nome}Exception | `UserAlreadyExistsException.cs` |
| Enums | {Nome}Enum | `UserRolesEnum.cs` |
| Constants | PascalCase | `ValidationMessages.cs` |

### Namespaces

| Camada | Namespace Base |
|--------|----------------|
| Api | `Auth.Api` |
| Application | `Auth.Application` |
| Domain | `Auth.Domain` |
| Infrastructure | `Auth.Infrastructure` |
| Test | `Auth.Test` |

**Exemplo completo:**
```csharp
namespace Auth.Application.Commands.Register;

public class RegisterUserCommandHandler : IRequestHandler<RegisterUserCommand, string>
{
    // ...
}
```

---

## Dependências Entre Camadas

### Regras de Dependência

```
┌─────────────────────────────────────┐
│            Auth.Api                 │ ← Pode depender de todas
├─────────────────────────────────────┤
│        Auth.Application             │ ← Depende de Domain
├─────────────────────────────────────┤
│       Auth.Infrastructure           │ ← Depende de Domain + Application
├─────────────────────────────────────┤
│           Auth.Domain               │ ← NÃO DEPENDE DE NADA
└─────────────────────────────────────┘
```

### ✅ Dependências Permitidas

| Projeto | Pode Referenciar |
|---------|------------------|
| Auth.Api | Application, Infrastructure, Domain |
| Auth.Application | Domain |
| Auth.Infrastructure | Domain, Application |
| Auth.Domain | *Nenhum* |
| Auth.Test | Todos |

### ❌ Dependências Proibidas

- Domain → Application
- Domain → Infrastructure
- Domain → Api
- Application → Infrastructure
- Application → Api

---

## Arquivos de Configuração

### `appsettings.json`
Configurações padrão para todos os ambientes.

```json
{
  "Logging": { ... },
  "AllowedHosts": "*",
  "MongoDbSettings": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "FinanceProject"
  }
}
```

### `appsettings.Development.json`
Sobrescreve configurações para ambiente de desenvolvimento.

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug"
    }
  },
  "MongoDbSettings": {
    "DatabaseName": "FinanceProject_Dev"
  }
}
```

### `launchSettings.json`
Perfis de execução para desenvolvimento.

```json
{
  "profiles": {
    "http": { ... },
    "https": { ... },
    "scalar": { ... }
  }
}
```

---

## Gitignore

Principais exclusões:
- `bin/`, `obj/` - Arquivos de compilação
- `*.user` - Configurações do usuário
- `appsettings.Development.json` - Configurações locais (opcional)
- `.vs/` - Pasta do Visual Studio
- `*.db` - Bancos de dados locais

---

## Adicionar Nova Feature

### Exemplo: Adicionar "Update User"

#### 1. Domain
```
Auth.Domain/Commands/UpdateUser/
└── UpdateUserCommand.cs
```

#### 2. Application
```
Auth.Application/Commands/UpdateUser/
├── UpdateUserCommandHandler.cs
└── UpdateUserCommandValidator.cs

Auth.Application/DTOs/
├── UpdateUserRequestDTO.cs
└── UpdateUserResponseDTO.cs
```

#### 3. Api
```
Auth.Api/Controllers/v1/AuthenticationController.cs
└── [HttpPut("update")] UpdateUser(...)
```

#### 4. Infrastructure
```
Auth.Infrastructure/Repositories/UserRepository.cs
└── UpdateAsync(User user) (já existe no BaseRepository)
```

---

## Boas Práticas

### ✅ Faça
- Mantenha classes pequenas e focadas
- Um arquivo por classe
- Use namespaces correspondentes à estrutura de pastas
- Documente métodos públicos com XML comments
- Separe concerns entre camadas

### ❌ Não Faça
- Misturar lógica de negócio com detalhes de infraestrutura
- Criar dependências circulares
- Colocar múltiplas classes em um arquivo
- Adicionar dependências desnecessárias ao Domain

---

## Estrutura Resumida

```
src/
├── Auth.Api/              # REST endpoints
├── Auth.Application/      # Use cases (Commands/Queries)
├── Auth.Domain/           # Entidades e contratos
├── Auth.Infrastructure/   # Persistência e serviços
└── Auth.Test/             # Testes

docs/
└── wiki/                  # Documentação completa

README.md                  # Documentação principal
```

---

**Última atualização:** Janeiro 2024  
**Versão do Documento:** 1.0
