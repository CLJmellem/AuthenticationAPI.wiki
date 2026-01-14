Este documento detalha as práticas de segurança implementadas e planejadas na Authentication API.

---

## Visão Geral

A segurança é uma prioridade fundamental na Authentication API. Implementamos múltiplas camadas de proteção seguindo as melhores práticas da indústria e recomendações da OWASP.

---

## ✅ Práticas Implementadas (v1)

### 1. Hashing de Senhas com BCrypt

#### Implementação

Utilizamos **BCrypt.Net-Next** para hash seguro de senhas:

```csharp
var passwordHash = BCrypt.Net.BCrypt.EnhancedHashPassword(password);
```

#### Características de Segurança

**Salt Automático:**
- Cada senha recebe um salt único aleatório
- Salt é armazenado junto com o hash
- Protege contra rainbow tables

**Work Factor Configurável:**
- Padrão: 11 rounds (~100ms)
- Quanto maior, mais seguro mas mais lento
- Recomendado: 10-12 para aplicações web

**Enhanced Hashing:**
- SHA-384 antes do BCrypt para senhas > 72 bytes
- Melhor segurança para senhas longas

#### Exemplo de Hash

```
Input:  Senha@123
Output: $2a$11$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
        └┬┘ └┬┘ └────────────┬────────────┘└──────────────┬──────────────┘
         │   │              │                              │
    Algoritmo  Work Factor  Salt (22 chars)              Hash (31 chars)
```

---

### 2. Validação de Entrada Rigorosa

#### FluentValidation

Todas as entradas são validadas antes do processamento:

**Username:**
- Mínimo 3, máximo 20 caracteres
- Apenas letras, números e underscore
- Regex: `^[a-zA-Z0-9_]+$`

**Email:**
- Formato válido (RFC 5322)
- Máximo 100 caracteres
- Validação de domínio

**Password:**
- Mínimo 8 caracteres
- Pelo menos 1 maiúscula
- Pelo menos 1 minúscula
- Pelo menos 1 número
- Pelo menos 1 caractere especial

#### Sanitização

```csharp
// Validação automática via ValidationBehavior
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    // Executa validações antes do handler
    // Bloqueia requisições inválidas
}
```

---

### 3. HTTPS por Padrão

#### Configuração

```csharp
app.UseHttpsRedirection(); // Redireciona HTTP → HTTPS
```

**Características:**
- TLS 1.2+ obrigatório
- Certificado de desenvolvimento confiável
- Produção: certificado válido (Let's Encrypt, etc.)

#### Headers de Segurança

```
Strict-Transport-Security: max-age=31536000
```

---

### 4. Tratamento de Exceções Seguro

#### Middleware de Exceções

```csharp
// Não expõe stack traces em produção
if (app.Environment.IsDevelopment())
{
    // Detalhes completos apenas em dev
}
else
{
    // Mensagens genéricas em produção
    errorResponse.Message = "Internal server error";
}
```

#### Respostas de Erro Padronizadas

```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": ["Username is required"]
}
```

**Não expõe:**
- Stack traces
- Detalhes de infraestrutura
- Informações de versões
- Queries SQL/MongoDB

---

### 5. Proteção Contra Ataques Comuns

#### SQL/NoSQL Injection

**Proteção:**
- MongoDB driver usa BSON (Binary JSON)
- Queries parametrizadas automaticamente
- Sem concatenação de strings

**Exemplo Seguro:**
```csharp
var filter = Builders<User>.Filter.Eq(u => u.Email, email);
// NÃO: "{ email: '" + email + "' }" ❌
```

#### XSS (Cross-Site Scripting)

**Proteção:**
- API REST JSON (não HTML)
- Validação de entrada rigorosa
- Caracteres especiais em username bloqueados

#### CSRF (Cross-Site Request Forgery)

**Proteção Atual:**
- JWT (planejado) não vulnerável a CSRF
- SameSite cookies (futuro)

#### Mass Assignment

**Proteção:**
- DTOs específicos para cada operação
- Nunca expor entidades diretamente

```csharp
// ✅ Seguro - apenas campos permitidos
public class RegisterRequestDTO
{
    public string Username { get; set; }
    public string Email { get; set; }
    public string Password { get; set; }
    // Role NÃO está aqui (usuário não pode definir)
}

// ❌ Inseguro - expor entidade diretamente
[HttpPost]
public IActionResult Register([FromBody] User user) // NUNCA FAÇA ISSO
```

---

### 6. Logs de Segurança

#### Eventos Logados

```csharp
_logger.LogWarning(exception, "User already exists");
_logger.LogWarning(exception, "Invalid user data");
_logger.LogError(exception, "Internal server error");
```

**Não logamos:**
- Senhas em plain text
- Tokens JWT (quando implementado)
- Dados sensíveis de usuários

---

## 🔄 Práticas em Implementação

### 1. Autenticação JWT

#### Planejamento

```csharp
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600,
  "refreshToken": "..."
}
```

**Configurações:**
- Algoritmo: HS256 (HMAC SHA-256)
- Expiração: 1 hora (access token)
- Refresh token: 7 dias
- Secret: Variável de ambiente

#### Segurança JWT

- ✅ Tokens assinados (verificação de integridade)
- ✅ Expiração automática
- ✅ Claims customizados (userId, role)
- ✅ Refresh token para renovação

---

### 2. Rate Limiting

#### Configuração Planejada

```csharp
services.AddRateLimiter(options =>
{
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            factory: partition => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            }));
});
```

**Limites:**
- 100 requisições por minuto por IP
- 429 Too Many Requests quando exceder

**Proteção contra:**
- Brute force attacks
- DoS (Denial of Service)
- Scraping

---

### 3. CORS (Cross-Origin Resource Sharing)

#### Configuração Planejada

```csharp
services.AddCors(options =>
{
    options.AddPolicy("Production", builder =>
    {
        builder
            .WithOrigins("https://example.com")
            .AllowAnyMethod()
            .AllowAnyHeader()
            .AllowCredentials();
    });
});
```

**Ambientes:**
- Development: Permissivo (localhost)
- Production: Restritivo (domínios específicos)

---

### 4. Confirmação de Email

#### Fluxo de Segurança

```
1. Usuário registra
2. Token único gerado (GUID + timestamp)
3. Email enviado com link de confirmação
4. Link expira em 24 horas
5. Usuário confirma email
6. Conta ativada
```

**Token de Confirmação:**
```csharp
var token = Convert.ToBase64String(RandomNumberGenerator.GetBytes(32));
var expiresAt = DateTime.UtcNow.AddHours(24);
```

---

### 5. Recuperação de Senha

#### Fluxo Seguro

```
1. Usuário solicita reset
2. Token único gerado
3. Email enviado com link (expira em 1 hora)
4. Usuário clica no link
5. Nova senha definida
6. Token invalidado
```

**Proteção:**
- Token de uso único
- Expiração curta (1 hora)
- Validação de email antes do reset
- Não expõe se email existe (anti-enumeration)

---

## 🔒 Recomendações de Produção

### 1. Secrets Management

#### ❌ Não Faça

```json
// appsettings.json
{
  "ConnectionString": "mongodb://admin:senha123@localhost:27017"
}
```

#### ✅ Use Variáveis de Ambiente

```bash
export MongoDbSettings__ConnectionString="mongodb://..."
```

#### ✅ Use Azure Key Vault

```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri(keyVaultUrl),
    new DefaultAzureCredential()
);
```

---

### 2. Configurações de Produção

#### MongoDB

```json
{
  "MongoDbSettings": {
    "ConnectionString": "mongodb+srv://user:pass@cluster.mongodb.net/?retryWrites=true&w=majority&ssl=true",
    "DatabaseName": "FinanceProject_Prod"
  }
}
```

**Checklist:**
- ✅ SSL/TLS ativado
- ✅ Autenticação obrigatória
- ✅ IP Whitelist configurado
- ✅ Backup automático
- ✅ Replicação habilitada

---

### 3. Headers de Segurança

#### Implementação Recomendada

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    context.Response.Headers.Add("X-XSS-Protection", "1; mode=block");
    context.Response.Headers.Add("Referrer-Policy", "no-referrer");
    context.Response.Headers.Add("Content-Security-Policy", "default-src 'self'");
    await next();
});
```

---

### 4. Logging e Monitoramento

#### Eventos Críticos

- ❌ Tentativas de login falhadas (> 5 em 5 min)
- ❌ Registros duplicados (possível ataque)
- ❌ Exceções inesperadas
- ✅ Logins bem-sucedidos
- ✅ Mudanças de senha

#### Ferramentas Recomendadas

- **Serilog** - Logging estruturado
- **Application Insights** - Monitoramento Azure
- **Seq** - Visualização de logs
- **ELK Stack** - Elasticsearch, Logstash, Kibana

---

## 🛡️ Checklist de Segurança

### Desenvolvimento

- [x] Senhas com BCrypt
- [x] Validação de entrada
- [x] HTTPS obrigatório
- [x] Exceções tratadas
- [ ] JWT implementado
- [ ] Refresh tokens
- [ ] Rate limiting
- [ ] CORS configurado

### Produção

- [ ] Secrets no Key Vault
- [ ] MongoDB com SSL/TLS
- [ ] IP Whitelist
- [ ] Headers de segurança
- [ ] Logging habilitado
- [ ] Monitoramento ativo
- [ ] Backups automáticos
- [ ] Certificado SSL válido

---

## 📚 Referências

### OWASP

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

### Padrões

- [NIST Password Guidelines](https://pages.nist.gov/800-63-3/)
- [OAuth 2.0 Best Practices](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics)
- [JWT Best Practices](https://datatracker.ietf.org/doc/html/rfc8725)

### Ferramentas

- [Sucuri Security Scanner](https://sitecheck.sucuri.net/)
- [SSL Labs](https://www.ssllabs.com/ssltest/)
- [Security Headers](https://securityheaders.com/)

---

## 🚨 Reportar Vulnerabilidades

Se você descobrir uma vulnerabilidade de segurança, por favor:

1. **NÃO** abra uma issue pública
2. Envie email para: [security@example.com]
3. Inclua detalhes completos da vulnerabilidade
4. Aguarde resposta em até 48 horas

---

**Última atualização:** Janeiro 2024  
**Versão do Documento:** 1.0
