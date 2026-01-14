Este guia fornece instruções detalhadas para configurar e executar a Authentication API em sua máquina local.

---

## Pré-requisitos

### 1. .NET 10 SDK

A aplicação requer .NET 10 SDK ou superior.

**Download:**
- [Download .NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)

**Verificar instalação:**
```bash
dotnet --version
# Deve retornar: 10.0.x
```

**Verificar runtime:**
```bash
dotnet --list-runtimes
# Deve incluir: Microsoft.AspNetCore.App 10.0.x
```

---

### 2. MongoDB

A aplicação utiliza MongoDB como banco de dados.

#### Opção A: MongoDB Local

**Windows:**
1. Download: https://www.mongodb.com/try/download/community
2. Execute o instalador
3. MongoDB será instalado em `C:\Program Files\MongoDB\`
4. Inicie o serviço:
```bash
net start MongoDB
```

**Linux (Ubuntu/Debian):**
```bash
# Importar chave pública
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -

# Adicionar repositório
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list

# Instalar
sudo apt-get update
sudo apt-get install -y mongodb-org

# Iniciar serviço
sudo systemctl start mongod
sudo systemctl enable mongod
```

**macOS (Homebrew):**
```bash
# Instalar
brew tap mongodb/brew
brew install mongodb-community@6.0

# Iniciar serviço
brew services start mongodb-community@6.0
```

**Verificar instalação:**
```bash
mongosh --version
# ou
mongo --version
```

**Conectar ao MongoDB:**
```bash
mongosh
# ou
mongo
```

---

#### Opção B: MongoDB via Docker (Recomendado)

```bash
# Baixar e executar MongoDB
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -v mongodb_data:/data/db \
  mongo:latest

# Verificar se está rodando
docker ps

# Parar container
docker stop mongodb

# Iniciar container
docker start mongodb

# Ver logs
docker logs mongodb
```

**Com autenticação (recomendado para produção):**
```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=senha123 \
  -v mongodb_data:/data/db \
  mongo:latest
```

---

#### Opção C: MongoDB Atlas (Cloud)

1. Acesse https://www.mongodb.com/cloud/atlas/register
2. Crie uma conta gratuita
3. Crie um cluster (Free Tier M0)
4. Configure Network Access (adicione seu IP)
5. Crie Database User
6. Obtenha a connection string:
```
mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

---

### 3. IDE (Opcional, mas Recomendado)

**Visual Studio 2022:**
- Versão mínima: 17.12 ou superior
- Download: https://visualstudio.microsoft.com/downloads/
- Workload necessário: "ASP.NET and web development"

**Visual Studio Code:**
- Download: https://code.visualstudio.com/
- Extensões recomendadas:
  - C# Dev Kit
  - C# Extensions
  - REST Client
  - MongoDB for VS Code

**JetBrains Rider:**
- Download: https://www.jetbrains.com/rider/
- Excelente suporte para .NET e MongoDB

---

## Instalação Passo a Passo

### Passo 1: Clone o Repositório

```bash
# Via HTTPS
git clone https://github.com/CLJmellem/AuthenticationAPI.git

# Ou via SSH
git clone git@github.com:CLJmellem/AuthenticationAPI.git

# Entre no diretório
cd AuthenticationAPI
```

---

### Passo 2: Configure o MongoDB

#### MongoDB Local (padrão)

O arquivo `appsettings.json` já está configurado para MongoDB local:

```json
{
  "MongoDbSettings": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "FinanceProject"
  }
}
```

Nenhuma alteração necessária se estiver usando MongoDB local sem autenticação.

---

#### MongoDB com Autenticação

Edite `src/Auth.Api/appsettings.json`:

```json
{
  "MongoDbSettings": {
    "ConnectionString": "mongodb://admin:senha123@localhost:27017",
    "DatabaseName": "FinanceProject"
  }
}
```

---

#### MongoDB Atlas (Cloud)

Edite `src/Auth.Api/appsettings.json`:

```json
{
  "MongoDbSettings": {
    "ConnectionString": "mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority",
    "DatabaseName": "FinanceProject"
  }
}
```

**⚠️ IMPORTANTE:** Não commite credenciais reais no Git!

---

### Passo 3: Configuração Segura (Produção)

Para ambientes de produção, use **variáveis de ambiente** ou **User Secrets**.

#### Opção A: User Secrets (Desenvolvimento)

```bash
cd src/Auth.Api

# Inicializar secrets
dotnet user-secrets init

# Adicionar connection string
dotnet user-secrets set "MongoDbSettings:ConnectionString" "mongodb://localhost:27017"
dotnet user-secrets set "MongoDbSettings:DatabaseName" "FinanceProject"

# Listar secrets
dotnet user-secrets list
```

#### Opção B: Variáveis de Ambiente

**Linux/macOS:**
```bash
export MongoDbSettings__ConnectionString="mongodb://localhost:27017"
export MongoDbSettings__DatabaseName="FinanceProject"
```

**Windows (CMD):**
```cmd
set MongoDbSettings__ConnectionString=mongodb://localhost:27017
set MongoDbSettings__DatabaseName=FinanceProject
```

**Windows (PowerShell):**
```powershell
$env:MongoDbSettings__ConnectionString="mongodb://localhost:27017"
$env:MongoDbSettings__DatabaseName="FinanceProject"
```

---

### Passo 4: Restaure as Dependências

```bash
cd src
dotnet restore
```

**Saída esperada:**
```
Determining projects to restore...
Restored Auth.Domain.csproj (in X ms).
Restored Auth.Application.csproj (in X ms).
Restored Auth.Infrastructure.csproj (in X ms).
Restored Auth.Api.csproj (in X ms).
Restored Auth.Test.csproj (in X ms).
```

---

### Passo 5: Compile o Projeto

```bash
dotnet build
```

**Verificar erros:**
```bash
# Se houver erros, verifique:
# 1. Versão do .NET SDK
# 2. Pacotes NuGet restaurados
# 3. Sintaxe do código
```

---

### Passo 6: Execute a Aplicação

```bash
cd Auth.Api
dotnet run
```

**Saída esperada:**
```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:7035
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5145
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

---

### Passo 7: Teste a API

#### Opção A: Scalar (Recomendado)

Abra no navegador:
```
https://localhost:7035/scalar/v1
```

#### Opção B: cURL

```bash
curl -X POST https://localhost:7035/api/v1/authentication/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "test_user",
    "email": "test@example.com",
    "password": "Test@123",
    "confirmPassword": "Test@123"
  }'
```

**Resposta esperada (201 Created):**
```json
{
  "message": "User registered successfully"
}
```

#### Opção C: Verificar MongoDB

```bash
mongosh

use FinanceProject

db.users.find().pretty()
```

**Saída esperada:**
```json
{
  "_id": ObjectId("..."),
  "username": "test_user",
  "email": "test@example.com",
  "passwordHash": "$2a$11$...",
  "role": 0,
  "createdAt": ISODate("2024-01-15T10:30:00Z"),
  "updatedAt": null,
  "isEmailConfirmed": false
}
```

---

## Executando com Perfis

O projeto possui múltiplos perfis de execução definidos em `launchSettings.json`:

### HTTP (sem SSL)
```bash
dotnet run --launch-profile http
# Acesse: http://localhost:5145
```

### HTTPS (com SSL)
```bash
dotnet run --launch-profile https
# Acesse: https://localhost:7035
```

### Scalar (com navegador)
```bash
dotnet run --launch-profile scalar
# Abre automaticamente: https://localhost:7035/scalar/v1
```

---

## Configuração Adicional

### Ambiente de Desenvolvimento

Crie `appsettings.Development.json` em `src/Auth.Api/`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "MongoDbSettings": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "FinanceProject_Dev"
  }
}
```

---

### Certificado SSL (Desenvolvimento)

Se houver problemas com certificado SSL:

```bash
# Confiar no certificado de desenvolvimento
dotnet dev-certs https --trust

# Limpar e recriar certificado
dotnet dev-certs https --clean
dotnet dev-certs https --trust
```

---

## Executando Testes

```bash
cd src/Auth.Test
dotnet test

# Com detalhes
dotnet test --verbosity detailed

# Com cobertura de código
dotnet test /p:CollectCoverage=true
```

---

## Solução de Problemas

### Erro: "MongoDB não está respondendo"

```bash
# Verificar se MongoDB está rodando
# Windows:
sc query MongoDB

# Linux/macOS:
sudo systemctl status mongod

# Docker:
docker ps | grep mongodb
```

**Solução:**
```bash
# Windows:
net start MongoDB

# Linux/macOS:
sudo systemctl start mongod

# Docker:
docker start mongodb
```

---

### Erro: "Port already in use"

```
Error: Failed to bind to address https://127.0.0.1:7035: address already in use.
```

**Solução 1: Matar processo na porta**
```bash
# Windows:
netstat -ano | findstr :7035
taskkill /PID <PID> /F

# Linux/macOS:
lsof -ti:7035 | xargs kill -9
```

**Solução 2: Alterar porta**

Edite `launchSettings.json`:
```json
"applicationUrl": "https://localhost:7036;http://localhost:5146"
```

---

### Erro: "Unable to resolve service for type 'IUserRepository'"

**Causa:** Injeção de dependência não configurada.

**Solução:** Verificar `Bootstrapper.cs`:
```csharp
services.AddScoped<IUserRepository, UserRepository>();
```

---

### Erro: "ValidationException not handled"

**Causa:** FluentValidation não está registrado.

**Solução:** Verificar em `Bootstrapper.cs`:
```csharp
services.AddValidatorsFromAssembly(typeof(RegisterUserCommandValidator).Assembly);
```

---

### Erro de Compilação: "SDK not found"

```bash
# Listar SDKs instalados
dotnet --list-sdks

# Se .NET 10 não estiver listado, baixe:
# https://dotnet.microsoft.com/download/dotnet/10.0
```

---

## Docker Compose (Completo)

Para executar toda a stack com Docker:

Crie `docker-compose.yml` na raiz do projeto:

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: auth-mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: senha123

  api:
    build:
      context: .
      dockerfile: src/Auth.Api/Dockerfile
    container_name: auth-api
    ports:
      - "5145:8080"
    depends_on:
      - mongodb
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - MongoDbSettings__ConnectionString=mongodb://admin:senha123@mongodb:27017
      - MongoDbSettings__DatabaseName=FinanceProject

volumes:
  mongodb_data:
```

**Executar:**
```bash
docker-compose up -d

# Ver logs
docker-compose logs -f

# Parar
docker-compose down
```

---

## Próximos Passos

Após a instalação:

1. ✅ Teste o endpoint de registro
2. ✅ Explore a documentação Scalar
3. ✅ Leia a [Arquitetura](./ARCHITECTURE.md)
4. ✅ Veja [Exemplos de API](./API_ENDPOINTS.md)
5. ✅ Configure seu ambiente de desenvolvimento

---

## Suporte

**Problemas com instalação?**
- Abra uma issue: https://github.com/CLJmellem/AuthenticationAPI/issues
- Consulte a Wiki completa: [docs/wiki/HOME.md](./HOME.md)

---

**Última atualização:** Janeiro 2024  
**Versão do Documento:** 1.0
