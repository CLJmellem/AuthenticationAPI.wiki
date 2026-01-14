## Visão Geral

A API é versionada e segue os padrões REST. Todas as respostas são em formato JSON.

**Base URL (Local):**
- HTTP: `http://localhost:5145`
- HTTPS: `https://localhost:7035`

**Prefixo de Versionamento:** `/api/v1`

---

## Autenticação

### Endpoints Disponíveis

| Método | Endpoint | Descrição | Status |
|--------|----------|-----------|--------|
| POST | `/api/v1/authentication/register` | Registrar novo usuário | ✅ v1 |
| POST | `/api/v1/authentication/login` | Fazer login | 🔄 Planejado |
| POST | `/api/v1/authentication/refresh` | Renovar token | 🔄 Planejado |
| POST | `/api/v1/authentication/logout` | Fazer logout | 🔄 Planejado |
| POST | `/api/v1/authentication/forgot-password` | Recuperar senha | 🔄 Planejado |
| POST | `/api/v1/authentication/reset-password` | Redefinir senha | 🔄 Planejado |
| POST | `/api/v1/authentication/confirm-email` | Confirmar email | 🔄 Planejado |

---

## POST /api/v1/authentication/register

Registra um novo usuário no sistema.

### Request

**Headers:**
```
Content-Type: application/json
```

**Body:**
```json
{
  "username": "string",
  "email": "string",
  "password": "string",
  "confirmPassword": "string"
}
```

### Parâmetros

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| username | string | Sim | Nome de usuário único (3-20 caracteres, apenas letras, números e underscore) |
| email | string | Sim | Email válido e único (máximo 100 caracteres) |
| password | string | Sim | Senha forte (mínimo 8 caracteres, 1 maiúscula, 1 minúscula, 1 número, 1 caractere especial) |
| confirmPassword | string | Sim | Confirmação da senha (deve ser igual a password) |

### Validações Detalhadas

#### Username
- ✅ Não pode ser vazio
- ✅ Mínimo de 3 caracteres
- ✅ Máximo de 20 caracteres
- ✅ Apenas letras (a-z, A-Z), números (0-9) e underscore (_)
- ✅ Deve ser único no sistema

**Exemplos Válidos:**
- `john_doe`
- `user123`
- `Jane_Smith`

**Exemplos Inválidos:**
- `jo` (muito curto)
- `this_username_is_way_too_long` (muito longo)
- `john-doe` (hífen não permitido)
- `john.doe` (ponto não permitido)

#### Email
- ✅ Não pode ser vazio
- ✅ Formato de email válido (RFC 5322)
- ✅ Máximo de 100 caracteres
- ✅ Deve ser único no sistema

**Exemplos Válidos:**
- `user@example.com`
- `john.doe@company.co.uk`
- `user+tag@domain.com`

**Exemplos Inválidos:**
- `invalidemail` (sem @)
- `@example.com` (sem parte local)
- `user@` (sem domínio)

#### Password
- ✅ Não pode ser vazio
- ✅ Mínimo de 8 caracteres
- ✅ Pelo menos 1 letra maiúscula (A-Z)
- ✅ Pelo menos 1 letra minúscula (a-z)
- ✅ Pelo menos 1 número (0-9)
- ✅ Pelo menos 1 caractere especial (!@#$%^&*()_+-=[]{}|;:,.<>?)

**Exemplos Válidos:**
- `Senha@123`
- `MyP@ssw0rd`
- `Str0ng!Pass`

**Exemplos Inválidos:**
- `senha123` (sem maiúscula e sem especial)
- `SENHA@123` (sem minúscula)
- `Senha@` (muito curto)
- `SenhaForte` (sem número e sem especial)

#### ConfirmPassword
- ✅ Não pode ser vazio
- ✅ Deve ser exatamente igual ao campo `password`

### Responses

#### 201 Created - Sucesso

Usuário registrado com sucesso.

**Body:**
```json
{
  "message": "User registered successfully"
}
```

**Headers:**
```
Location: /api/v1/authentication/register/{username}
Content-Type: application/json
```

---

#### 400 Bad Request - Erro de Validação

Dados inválidos enviados na requisição.

**Body:**
```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": [
    "Username must have at least 3 characters.",
    "Password must contain at least one uppercase letter.",
    "Password must contain at least one special character."
  ]
}
```

**Mensagens de Erro Possíveis:**

**Username:**
- `Username is required.`
- `Username must have at least 3 characters.`
- `Username must have at most 20 characters.`
- `Username can only contain letters, numbers and underscore.`

**Email:**
- `Email is required.`
- `Invalid email format.`
- `Email must have at most 100 characters.`

**Password:**
- `Password is required.`
- `Password must have at least 8 characters.`
- `Password must contain at least one uppercase letter.`
- `Password must contain at least one lowercase letter.`
- `Password must contain at least one digit.`
- `Password must contain at least one special character.`

**ConfirmPassword:**
- `Confirm Password is required.`
- `Passwords do not match.`

---

#### 409 Conflict - Usuário Já Existe

Email ou username já cadastrado no sistema.

**Body (Email duplicado):**
```json
{
  "statusCode": 409,
  "message": "Email 'john.doe@example.com' already in use by another user."
}
```

**Body (Username duplicado):**
```json
{
  "statusCode": 409,
  "message": "Username 'john_doe' already in use by another user."
}
```

---

#### 500 Internal Server Error

Erro interno do servidor (não esperado).

**Body:**
```json
{
  "statusCode": 500,
  "message": "Internal server error"
}
```

**Nota:** Em produção, detalhes do erro não são expostos por segurança.

---

## Exemplos de Requisições

### cURL

#### Registro com Sucesso (HTTPS)

```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john.doe@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@123"
  }'
```

#### Registro com Sucesso (HTTP)

```bash
curl -X POST http://localhost:5145/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "jane_smith",
    "email": "jane.smith@example.com",
    "password": "MyP@ssw0rd",
    "confirmPassword": "MyP@ssw0rd"
  }'
```

#### Com Formatação (usando jq)

```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "test_user",
    "email": "test@example.com",
    "password": "Test@123",
    "confirmPassword": "Test@123"
  }' | jq
```

#### Verbose (ver headers)

```bash
curl -v -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "verbose_user",
    "email": "verbose@example.com",
    "password": "Verbose@123",
    "confirmPassword": "Verbose@123"
  }'
```

---

### Exemplos de Erros

#### Username Muito Curto

**Request:**
```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "ab",
    "email": "test@example.com",
    "password": "Test@123",
    "confirmPassword": "Test@123"
  }'
```

**Response (400):**
```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": [
    "Username must have at least 3 characters."
  ]
}
```

---

#### Senha Fraca (sem maiúscula)

**Request:**
```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "senha@123",
    "confirmPassword": "senha@123"
  }'
```

**Response (400):**
```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": [
    "Password must contain at least one uppercase letter."
  ]
}
```

---

#### Senha Fraca (sem caractere especial)

**Request:**
```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Senha123",
    "confirmPassword": "Senha123"
  }'
```

**Response (400):**
```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": [
    "Password must contain at least one special character."
  ]
}
```

---

#### Senhas Não Conferem

**Request:**
```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@456"
  }'
```

**Response (400):**
```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": [
    "Passwords do not match."
  ]
}
```

---

#### Email Duplicado

**Request:**
```bash
# Primeiro registro (sucesso)
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@123"
  }'

# Segundo registro com mesmo email (erro)
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe2",
    "email": "john@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@123"
  }'
```

**Response (409):**
```json
{
  "statusCode": 409,
  "message": "Email 'john@example.com' already in use by another user."
}
```

---

#### Username Duplicado

**Request:**
```bash
# Primeiro registro (sucesso)
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@123"
  }'

# Segundo registro com mesmo username (erro)
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john2@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@123"
  }'
```

**Response (409):**
```json
{
  "statusCode": 409,
  "message": "Username 'john_doe' already in use by another user."
}
```

---

#### Múltiplos Erros de Validação

**Request:**
```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "ab",
    "email": "invalidemail",
    "password": "weak",
    "confirmPassword": "different"
  }'
```

**Response (400):**
```json
{
  "statusCode": 400,
  "message": "Validation errors",
  "errors": [
    "Username must have at least 3 characters.",
    "Invalid email format.",
    "Password must have at least 8 characters.",
    "Password must contain at least one uppercase letter.",
    "Password must contain at least one special character.",
    "Passwords do not match."
  ]
}
```

---

### PowerShell (Windows)

```powershell
# Registro simples
curl.exe -X POST https://localhost:7035/api/v1/authentication/register `
  -H "Content-Type: application/json" `
  -d '{\"username\":\"john_doe\",\"email\":\"john@example.com\",\"password\":\"Senha@123\",\"confirmPassword\":\"Senha@123\"}'

# Ou usando Invoke-RestMethod
$body = @{
    username = "john_doe"
    email = "john@example.com"
    password = "Senha@123"
    confirmPassword = "Senha@123"
} | ConvertTo-Json

Invoke-RestMethod -Method Post `
  -Uri "https://localhost:7035/api/v1/authentication/register" `
  -Body $body `
  -ContentType "application/json"
```

---

### JavaScript (Fetch API)

```javascript
// Registro de usuário
async function registerUser() {
  const response = await fetch('https://localhost:7035/api/v1/authentication/register', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      username: 'john_doe',
      email: 'john@example.com',
      password: 'Senha@123',
      confirmPassword: 'Senha@123'
    })
  });
  
  const data = await response.json();
  
  if (response.ok) {
    console.log('Registro com sucesso:', data);
  } else {
    console.error('Erro no registro:', data);
  }
  
  return data;
}

registerUser();
```

---

### Python (requests)

```python
import requests
import json

# Registro de usuário
url = "https://localhost:7035/api/v1/authentication/register"

payload = {
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Senha@123",
    "confirmPassword": "Senha@123"
}

headers = {
    "Content-Type": "application/json"
}

response = requests.post(url, json=payload, headers=headers, verify=False)

if response.status_code == 201:
    print("Registro com sucesso:", response.json())
else:
    print(f"Erro {response.status_code}:", response.json())
```

---

### Postman

**1. Criar Nova Requisição:**
- Método: `POST`
- URL: `https://localhost:7035/api/v1/authentication/register`

**2. Headers:**
```
Content-Type: application/json
```

**3. Body (raw, JSON):**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "Senha@123",
  "confirmPassword": "Senha@123"
}
```

**4. Testes (Tests tab):**
```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Response has message", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('message');
    pm.expect(jsonData.message).to.eql('User registered successfully');
});
```

---

## Códigos de Status HTTP

| Código | Nome | Quando Ocorre |
|--------|------|---------------|
| 201 | Created | Usuário registrado com sucesso |
| 400 | Bad Request | Dados inválidos (validação falhou) |
| 409 | Conflict | Email ou username já existe |
| 500 | Internal Server Error | Erro inesperado no servidor |

---

## Rate Limiting (Planejado)

Em versões futuras, será implementado rate limiting:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1640000000
```

- **Limite:** 100 requisições por hora por IP
- **Resposta quando exceder:** 429 Too Many Requests

---

## Notas de Segurança

### ✅ Implementado
- HTTPS por padrão
- Validação rigorosa de entrada
- Hash seguro de senhas (BCrypt)
- Não expõe stack traces em produção

### 🔄 Planejado
- Rate limiting para prevenir brute force
- CAPTCHA para registro automatizado
- Confirmação de email obrigatória
- Auditoria de tentativas de registro

---

## Próximos Endpoints (Roadmap)

### v1.1 - Login
```
POST /api/v1/authentication/login
```
Autenticação com JWT

### v1.2 - Token Refresh
```
POST /api/v1/authentication/refresh
```
Renovação de access token

### v1.3 - Recuperação de Senha
```
POST /api/v1/authentication/forgot-password
POST /api/v1/authentication/reset-password
```

### v2.0 - Recursos Avançados
```
POST /api/v1/authentication/2fa/enable
POST /api/v1/authentication/2fa/verify
GET  /api/v1/authentication/sessions
```

---

## Documentação Interativa

### Scalar (Recomendado)
```
https://localhost:7035/scalar/v1
```
Interface moderna com testes integrados

### OpenAPI Spec
```
https://localhost:7035/openapi/v1.json
```
Especificação em formato JSON para importar em ferramentas

---

**Última atualização:** Janeiro 2024  
**Versão da API:** v1.0
