## Visão Geral

A **Authentication API** foi construída seguindo os princípios de **Clean Architecture** (Arquitetura Limpa), também conhecida como Arquitetura Hexagonal ou Onion Architecture. Esta abordagem garante separação de responsabilidades, testabilidade e independência de frameworks.

---

## Diagrama de Camadas

```
┌─────────────────────────────────────────────────────────┐
│                      Auth.Api                           │
│              (Camada de Apresentação)                   │
│  Controllers, Middleware, Configuration, Program.cs     │
└────────────────────┬────────────────────────────────────┘
                     │ Depende de ↓
┌────────────────────▼────────────────────────────────────┐
│                  Auth.Application                       │
│              (Camada de Aplicação)                      │
│   Commands, Queries, Validators, DTOs, Behaviors        │
└────────────────────┬────────────────────────────────────┘
                     │ Depende de ↓
┌────────────────────▼────────────────────────────────────┐
│                   Auth.Domain                           │
│                (Camada de Domínio)                      │
│    Entities, Interfaces, Enums, Exceptions              │
│                   ⚠️ Sem dependências                    │
└──────────────────────────────────┬──────────────────────┘
                     ▲              │
                     │              │ Implementa
                     │              ▼
┌────────────────────┴────────────────────────────────────┐
│               Auth.Infrastructure                       │
│            (Camada de Infraestrutura)                   │
│  Repositories, Services, Persistence, Configuration     │
└─────────────────────────────────────────────────────────┘
```

---

## Camadas da Aplicação

### 1. Auth.Domain (Camada de Domínio) 🎯

**Responsabilidades:**
- Definir entidades de negócio
- Definir interfaces de repositórios
- Definir exceções de domínio
- Definir enums e value objects
- Conter regras de negócio puras

**Características:**
- ✅ **Sem dependências externas** - Não referencia nenhuma outra camada
- ✅ **Independente de frameworks** - Apenas C# puro
- ✅ **Centro da aplicação** - Outras camadas dependem dela
- ✅ **Estável** - Muda apenas quando regras de negócio mudam

**Estrutura:**
```
Auth.Domain/
├── Entities/
│   ├── User.cs                    # Entidade principal
│   └── Interface/
│       └── IBaseEntity.cs         # Contrato base
├── Commands/
│   └── Register/
│       └── RegisterUserCommand.cs # Command para registro
├── Interfaces/
│   ├── IUserRepository.cs         # Contrato de repositório
│   └── IBaseRepository.cs         # Repositório base
├── Enums/
│   └── UserRolesEnum.cs          # Roles de usuário
└── Exceptions/
    ├── UserAlreadyExistsException.cs
    └── InvalidUserDataException.cs
```

**Exemplo de Entidade:**
```csharp
public class User(string username, string email, string passwordHash) : IBaseEntity
{
    public string Username { get; set; } = username;
    public string Email { get; set; } = email;
    public string PasswordHash { get; set; } = passwordHash;
    public UserRolesEnum Role { get; set; } = UserRolesEnum.FreeUser;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    public bool IsEmailConfirmed { get; set; } = false;
}
```

---

### 2. Auth.Application (Camada de Aplicação) ⚙️

**Responsabilidades:**
- Implementar casos de uso (Use Cases)
- Orquestrar fluxo de dados
- Validar requisições
- Transformar dados entre camadas (DTOs)
- Implementar behaviors (cross-cutting concerns)

**Características:**
- ✅ **Depende apenas do Domain** - Conhece entidades e interfaces
- ✅ **Implementa CQRS** - Commands e Queries separados
- ✅ **Validações** - FluentValidation para cada comando
- ✅ **DTOs** - Objetos de transferência de dados

**Estrutura:**
```
Auth.Application/
├── Commands/
│   └── Register/
│       ├── RegisterUserCommandHandler.cs   # Handler do comando
│       └── RegisterUserCommandValidator.cs # Validação
├── Queries/                                # (Futuro)
│   └── GetUser/
├── Behaviors/
│   └── ValidationBehavior.cs              # Pipeline de validação
├── DTOs/
│   ├── RegisterRequestDTO.cs
│   ├── RegisterResponseDTO.cs
│   ├── LoginRequestDTO.cs
│   └── LoginResponseDTO.cs
├── Interfaces/
│   └── IEncryptionService.cs              # Contratos de serviços
└── Constants/
    └── ValidationMessages.cs              # Mensagens centralizadas
```

**Fluxo de um Command:**
```
1. Controller recebe RegisterRequestDTO
2. Controller cria RegisterUserCommand
3. MediatR envia Command para pipeline
4. ValidationBehavior valida Command
5. RegisterUserCommandHandler processa
6. Handler usa IUserRepository (Domain)
7. Handler retorna resultado
8. Controller mapeia para RegisterResponseDTO
```

**Exemplo de Handler:**
```csharp
public class RegisterUserCommandHandler : IRequestHandler<RegisterUserCommand, string>
{
    private readonly IUserRepository _userRepository;
    
    public async Task<string> Handle(RegisterUserCommand request, CancellationToken ct)
    {
        // Validação de negócio
        if (await _userRepository.GetByEmailAsync(request.Email) != null)
            throw new UserAlreadyExistsException($"Email já em uso");
        
        // Criação da entidade
        var passwordHash = BCrypt.Net.BCrypt.EnhancedHashPassword(request.Password);
        var user = new User(request.Username, request.Email, passwordHash);
        
        // Persistência
        var createdUser = await _userRepository.CreateAsync(user);
        
        return createdUser.Username;
    }
}
```

---

### 3. Auth.Infrastructure (Camada de Infraestrutura) 🔧

**Responsabilidades:**
- Implementar repositórios
- Gerenciar acesso ao banco de dados
- Implementar serviços de infraestrutura
- Configurar conexões externas
- Lidar com detalhes técnicos

**Características:**
- ✅ **Implementa interfaces do Domain** - Inversão de dependência
- ✅ **Detalhes técnicos isolados** - MongoDB, serviços externos
- ✅ **Substituível** - Pode trocar de banco sem afetar lógica
- ✅ **Configurações** - Settings e options pattern

**Estrutura:**
```
Auth.Infrastructure/
├── Persistence/
│   └── MongoDbContext.cs                 # Contexto do MongoDB
├── Repositories/
│   ├── BaseRepository.cs                 # Repositório base
│   └── UserRepository.cs                 # Implementação específica
├── Services/
│   └── EncryptionService.cs              # Serviços técnicos
└── Configuration/
    └── MongoDbSettings.cs                # Configurações
```

**Exemplo de Repositório:**
```csharp
public class UserRepository : BaseRepository<User>, IUserRepository
{
    public UserRepository(MongoDbContext<User> context) : base(context, "users") { }
    
    public async Task<User?> GetByEmailAsync(string email)
    {
        var filter = Builders<User>.Filter.Eq(u => u.Email, email);
        return await _collection.Find(filter).FirstOrDefaultAsync();
    }
    
    public async Task<User?> GetByUsernameAsync(string username)
    {
        var filter = Builders<User>.Filter.Eq(u => u.Username, username);
        return await _collection.Find(filter).FirstOrDefaultAsync();
    }
}
```

---

### 4. Auth.Api (Camada de Apresentação) 🌐

**Responsabilidades:**
- Expor endpoints REST
- Receber e validar requisições HTTP
- Mapear DTOs
- Tratar exceções globalmente
- Configurar injeção de dependências
- Gerar documentação (OpenAPI/Scalar)

**Características:**
- ✅ **Controllers enxutos** - Apenas orquestração
- ✅ **Middleware** - Cross-cutting concerns (exceções, logging)
- ✅ **Configuração centralizada** - Bootstrapper
- ✅ **Versionamento** - v1, v2, etc.

**Estrutura:**
```
Auth.Api/
├── Controllers/
│   └── v1/
│       └── AuthenticationController.cs
├── Configuration/
│   └── Bootstrapper.cs                   # DI e configuração
├── Middleware/
│   └── ExceptionHandlingMiddleware.cs    # Tratamento global
├── Program.cs                            # Entry point
├── appsettings.json                      # Configurações
└── Properties/
    └── launchSettings.json               # Perfis de execução
```

**Exemplo de Controller:**
```csharp
[Route("api/v1/[controller]")]
[ApiController]
public class AuthenticationController : ControllerBase
{
    private readonly IMediator _mediator;
    
    [HttpPost("register")]
    [ProducesResponseType(typeof(RegisterResponseDTO), 201)]
    [ProducesResponseType(400)]
    [ProducesResponseType(409)]
    public async Task<IActionResult> Register([FromBody] RegisterRequestDTO request)
    {
        var command = new RegisterUserCommand(
            request.Username, 
            request.Email, 
            request.Password, 
            request.ConfirmPassword
        );
        
        var userName = await _mediator.Send(command);
        var response = new RegisterResponseDTO { Message = "User registered successfully" };
        
        return CreatedAtAction(nameof(Register), new { userName }, response);
    }
}
```

---

## Padrões Arquiteturais Aplicados

### 1. CQRS (Command Query Responsibility Segregation)

**Separação de Responsabilidades:**
```
Commands (Escrita)          Queries (Leitura)
├── RegisterUserCommand     ├── GetUserQuery
├── UpdateUserCommand       ├── GetUserByIdQuery
└── DeleteUserCommand       └── ListUsersQuery
```

**Benefícios:**
- ✅ Otimização independente de leitura e escrita
- ✅ Escalabilidade diferenciada
- ✅ Modelos de dados específicos (DTOs diferentes)
- ✅ Auditoria e rastreamento facilitados

**Implementação via MediatR:**
```csharp
// Command
public record RegisterUserCommand(...) : IRequest<string>;

// Handler
public class RegisterUserCommandHandler : IRequestHandler<RegisterUserCommand, string>
{
    public async Task<string> Handle(RegisterUserCommand request, CancellationToken ct)
    {
        // Lógica de escrita
    }
}
```

---

### 2. Repository Pattern

**Abstração de Acesso a Dados:**

```csharp
// Interface no Domain (contrato)
public interface IUserRepository
{
    Task<User> CreateAsync(User user);
    Task<User?> GetByEmailAsync(string email);
    Task<User?> GetByUsernameAsync(string username);
}

// Implementação no Infrastructure (detalhe)
public class UserRepository : IUserRepository
{
    private readonly MongoDbContext<User> _context;
    // Implementação com MongoDB
}
```

**Benefícios:**
- ✅ Testabilidade (mocking fácil)
- ✅ Troca de tecnologia transparente
- ✅ Lógica de acesso centralizada
- ✅ Queries complexas encapsuladas

---

### 3. Pipeline Behavior (Decorator Pattern)

**Interceptação de Requisições:**

```
Request
   ↓
┌──────────────────────┐
│ ValidationBehavior   │ ← Valida automaticamente
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ LoggingBehavior      │ ← (Futuro) Loga requisições
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Handler              │ ← Processa a requisição
└──────────────────────┘
```

**Implementação:**
```csharp
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;
    
    public async Task<TResponse> Handle(
        TRequest request, 
        RequestHandlerDelegate<TResponse> next, 
        CancellationToken ct)
    {
        // Executa todos os validators
        var validationResults = await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(request, ct))
        );
        
        // Se houver erros, lança exceção
        var failures = validationResults
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();
            
        if (failures.Any())
            throw new ValidationException(failures);
        
        // Continua para o próximo behavior ou handler
        return await next();
    }
}
```

---

### 4. Dependency Injection (Inversão de Controle)

**Configuração Centralizada:**

```csharp
public static class Bootstrapper
{
    public static void RegisterServices(IServiceCollection services, IConfiguration config)
    {
        // MongoDB
        services.Configure<MongoDbSettings>(config.GetSection("MongoDbSettings"));
        services.AddSingleton(typeof(MongoDbContext<>));
        
        // Serviços
        services.AddScoped<IEncryptionService, EncryptionService>();
        
        // MediatR
        services.AddMediatR(cfg => {
            cfg.RegisterServicesFromAssembly(typeof(RegisterUserCommandHandler).Assembly);
            cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
        });
        
        // Validators
        services.AddValidatorsFromAssembly(typeof(RegisterUserCommandValidator).Assembly);
        
        // Repositories
        services.AddScoped<IUserRepository, UserRepository>();
    }
}
```

---

## Fluxo de Dados Completo

### Registro de Usuário (End-to-End)

```
1. HTTP POST /api/v1/authentication/register
   Body: { "username": "john", "email": "john@example.com", ... }
   
2. AuthenticationController.Register()
   ├─ Recebe RegisterRequestDTO
   └─ Cria RegisterUserCommand
   
3. IMediator.Send(command)
   ├─ Pipeline Behavior inicia
   │  ├─ ValidationBehavior
   │  │  ├─ Executa RegisterUserCommandValidator
   │  │  ├─ Valida: username, email, password
   │  │  └─ Se inválido: throw ValidationException
   │  └─ Próximo behavior (se houver)
   │
   └─ RegisterUserCommandHandler.Handle()
      ├─ Verifica se email já existe (IUserRepository)
      ├─ Verifica se username já existe (IUserRepository)
      ├─ Hash da senha (BCrypt)
      ├─ Cria entidade User (Domain)
      ├─ Persiste no banco (UserRepository → MongoDB)
      └─ Retorna username
      
4. Controller recebe resultado
   ├─ Cria RegisterResponseDTO
   └─ Retorna HTTP 201 Created
   
5. Middleware (se exceção ocorrer)
   └─ ExceptionHandlingMiddleware.HandleExceptionAsync()
      ├─ Captura exceção
      ├─ Mapeia para código HTTP apropriado
      ├─ Cria ErrorResponse
      └─ Retorna JSON de erro
```

---

## Princípios SOLID Aplicados

### S - Single Responsibility Principle
✅ Cada classe tem uma única responsabilidade
- `UserRepository` - Apenas acesso a dados de usuário
- `RegisterUserCommandHandler` - Apenas lógica de registro
- `ValidationBehavior` - Apenas validação

### O - Open/Closed Principle
✅ Aberto para extensão, fechado para modificação
- Novos behaviors podem ser adicionados sem modificar existentes
- Novos validators sem alterar ValidationBehavior

### L - Liskov Substitution Principle
✅ Implementações podem substituir interfaces
- Qualquer `IUserRepository` pode substituir `UserRepository`
- Facilita testes com mocks

### I - Interface Segregation Principle
✅ Interfaces específicas e coesas
- `IUserRepository` - Apenas operações de usuário
- `IEncryptionService` - Apenas criptografia

### D - Dependency Inversion Principle
✅ Dependências apontam para abstrações
- Application depende de `IUserRepository` (interface do Domain)
- Infrastructure implementa a interface
- Inversão total de dependência

---

## Vantagens da Arquitetura

### ✅ Testabilidade
- Lógica de negócio isolada
- Fácil criação de mocks
- Testes unitários puros (sem DB)

### ✅ Manutenibilidade
- Código organizado e previsível
- Fácil localização de bugs
- Mudanças isoladas

### ✅ Escalabilidade
- Camadas podem escalar independentemente
- CQRS permite otimizações específicas
- Adicionar features não impacta código existente

### ✅ Independência de Frameworks
- Lógica de negócio não depende de frameworks
- Troca de tecnologia facilitada
- Menos acoplamento

### ✅ Separação de Responsabilidades
- Cada camada tem papel definido
- Facilita trabalho em equipe
- Onboarding de desenvolvedores mais rápido

---

## Desvantagens e Trade-offs

### ⚠️ Complexidade Inicial
- Mais arquivos e estrutura
- Curva de aprendizado
- Overhead para projetos pequenos

### ⚠️ Boilerplate
- Mais código para features simples
- DTOs, Commands, Handlers, etc.
- Pode parecer over-engineering

### ⚠️ Performance
- Camadas adicionais = overhead mínimo
- Validação automática em todas requisições
- Mitigado por async/await e caching

---

## Próximos Passos Arquiteturais

### 🔄 Em Desenvolvimento
- [ ] Query side do CQRS
- [ ] Event Sourcing (opcional)
- [ ] Cache Layer (Redis)

### 🔄 Planejado
- [ ] Message Queue (RabbitMQ/Azure Service Bus)
- [ ] GRPC Endpoints (além de REST)
- [ ] GraphQL (opcional)

---

## Referências

- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture - Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [CQRS - Greg Young](https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf)
- [DDD - Eric Evans](https://www.domainlanguage.com/ddd/)

---

**Última atualização:** Janeiro 2024  
**Versão do Documento:** 1.0
