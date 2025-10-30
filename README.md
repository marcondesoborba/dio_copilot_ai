# BoSolution

Sistema de gestão empresarial completo com arquitetura moderna e deployment automatizado.

## 📖 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Desenvolvimento Local](#desenvolvimento-local)
- [CI/CD e Deploy](#cicd-e-deploy)
- [Configuração do PostgreSQL](#configuração-do-postgresql)
- [Ambientes](#ambientes)
- [Contribuição](#contribuição)

## 🎯 Visão Geral

BoSolution é uma suíte completa de gestão empresarial que oferece:

- **API RESTful** (.NET 8) com Clean Architecture
- **Frontend React** moderno e responsivo
- **Banco PostgreSQL** para persistência de dados
- **CI/CD automatizado** com GitHub Actions
- **Deploy no Azure** para múltiplos ambientes

## 🏗️ Arquitetura

### Componentes Principais

- **BoSolution.Api** - API backend (.NET 8)
- **BoSolution.CrmWeb** - Frontend React
- **PostgreSQL** - Banco de dados principal

### Stack Tecnológica

- **Backend**: .NET 8, ASP.NET Core, Entity Framework Core
- **Frontend**: React 19, TypeScript, Vite
- **Banco**: PostgreSQL 16
- **CI/CD**: GitHub Actions
- **Cloud**: Azure (App Service, Static Web Apps, Container Instances)

## 💻 Desenvolvimento Local

### Pré-requisitos para Desenvolvimento

- .NET 8.0 SDK
- Node.js 20+
- PostgreSQL 16+ (instalação local)
- Visual Studio 2022 ou VS Code

### 1. Configuração do Ambiente

```bash
# Instale dependências do backend
dotnet restore

# Instale dependências do frontend
cd BoSolution.CrmWeb
npm install
cd ..

# Copie e configure variáveis de ambiente
cp environment-configs/development.env.example .env
# Edite o arquivo .env conforme necessário
```

### 2. Desenvolvimento

```bash
# Execute a API em modo desenvolvimento
cd src/Services/BoSolution.Api
dotnet run

# Em outro terminal, execute o frontend em modo desenvolvimento
cd BoSolution.CrmWeb
npm run dev
```

Após iniciar os serviços, as aplicações estarão disponíveis:

- **Frontend React**: http://localhost:3000 (ou conforme configurado pelo Vite)
- **API Backend**: https://localhost:7000
- **API Docs (Swagger)**: https://localhost:7000/swagger

### 3. Executar Testes

```bash
# Testes do backend
dotnet test

# Testes do frontend
cd BoSolution.CrmWeb
npm run test
```

## 🔄 CI/CD e Deploy

### Pipeline Automatizado

O projeto inclui um pipeline completo de CI/CD que é executado automaticamente:

#### Em Pull Requests
- ✅ Testes unitários (backend e frontend)
- ✅ Lint e build dos projetos
- ✅ Verificações de qualidade

#### Em Push para `develop`
- ✅ Todos os checks de PR
- ✅ Deploy automático para ambiente de desenvolvimento
- ✅ Scan de segurança

#### Em Push para `main`
- ✅ Todos os checks anteriores
- ✅ Deploy automático para produção
- ✅ Notificações de deploy

### Configuração do Azure

Para configurar o deploy no Azure, adicione as seguintes secrets no GitHub:

```bash
# Secrets necessários no GitHub
AZURE_CREDENTIALS           # Service Principal do Azure
AZURE_RESOURCE_GROUP         # Nome do Resource Group
AZURE_APP_SERVICE_NAME       # Nome do App Service
AZURE_STATIC_WEB_APPS_API_TOKEN_DEV   # Token do Static Web App (dev)
AZURE_STATIC_WEB_APPS_API_TOKEN_PROD  # Token do Static Web App (prod)
DEV_CONNECTION_STRING        # String de conexão do banco (dev)
PROD_CONNECTION_STRING       # String de conexão do banco (prod)
JWT_SECRET                   # Chave secreta do JWT
```

### Ambientes Disponíveis

| Ambiente | Branch | URL | Deploy |
|----------|--------|-----|--------|
| Desenvolvimento | `develop` | https://bosolution-dev.azurewebsites.net | Automático |
| Produção | `main` | https://bosolution.azurewebsites.net | Automático |

## 🐘 Configuração do PostgreSQL

### Instalação Local (Recomendado)

Para desenvolvimento local, instale o PostgreSQL diretamente:

1. **Instalar PostgreSQL 16**
   - **Windows**: Baixe do [site oficial](https://www.postgresql.org/download/windows/)
   - **macOS**: `brew install postgresql@16`
   - **Linux**: `sudo apt-get install postgresql-16`

2. **Configurar o banco**
   ```bash
   # Conectar ao PostgreSQL
   psql -U postgres
   
   # Criar banco de dados
   CREATE DATABASE BoSolutionDb;
   
   # Sair do psql
   \q
   ```

3. **Configurar connection string**
   
   Edite `src/Services/BoSolution.Api/appsettings.Development.json`:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Host=localhost;Port=5432;Database=BoSolutionDb;Username=postgres;Password=sua_senha"
     }
   }
   ```

### Aplicando Migrations

```bash
cd src/Services/BoSolution.Api

# Aplica as migrations ao banco de dados
dotnet ef database update

# Para criar uma nova migration (quando necessário)
dotnet ef migrations add NomeDaMigracao
```

## 🌍 Ambientes

### Variáveis de Ambiente

Consulte os arquivos de exemplo em `environment-configs/`:

- `development.env.example` - Desenvolvimento local
- `production.env.example` - Produção
- `azure.env.example` - Configurações do Azure

### Configuração por Ambiente

#### Desenvolvimento
Configure as variáveis de ambiente localmente conforme os arquivos de exemplo em `environment-configs/`.

#### Produção
As configurações de produção são gerenciadas através do pipeline CI/CD e variáveis de ambiente do Azure.

## 🔧 Scripts Úteis

### Desenvolvimento

```bash
# Restaurar dependências
dotnet restore

# Build da solução
dotnet build

# Executar testes
dotnet test

# Executar API
cd src/Services/BoSolution.Api && dotnet run

# Executar frontend
cd BoSolution.CrmWeb && npm run dev
```

## 🚨 Troubleshooting

### Problemas Comuns

1. **Porta em uso**
   ```bash
   # Verificar portas em uso
   netstat -an | grep :7000
   # Parar processos conflitantes
   killall dotnet
   ```

2. **Erro de conexão com banco**
   - Verifique se o PostgreSQL está rodando: `sudo systemctl status postgresql`
   - Reinicie o serviço: `sudo systemctl restart postgresql`
   - Verifique a connection string em `appsettings.Development.json`

3. **Problemas de permissão**
   - Verifique as permissões do usuário PostgreSQL
   - Reconfigure o banco se necessário

### Logs e Monitoramento

```bash
# Logs da API
cd src/Services/BoSolution.Api
dotnet run --verbosity detailed

# Health checks
curl https://localhost:7000/health
curl http://localhost:3000  # Frontend (Vite dev server)
```

## 📚 Documentação Adicional

- [Documentação da API](src/Services/BoSolution.Api/README.md)
- [Documentação do Frontend](BoSolution.CrmWeb/README.md)
- [Arquitetura do Sistema](docs/architecture-diagram.md)
- [Convenções de Nomenclatura](docs/naming-conventions.md)
- [Templates de Teste](docs/TEST_TEMPLATES.md)

## 🤝 Contribuição

1. Faça fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Padrões de Commit

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação
- `refactor:` Refatoração
- `test:` Testes
- `chore:` Tarefas de manutenção

## 📄 Licença

Este projeto é propriedade da BoSolution e segue as políticas internas da organização.

---

**BoSolution Team** - *Transformando a gestão empresarial através da tecnologia*

### 6. Testes de Integração

Para executar testes de integração com PostgreSQL:

```bash
# Certifique-se de que o PostgreSQL está rodando localmente
sudo systemctl start postgresql  # Linux
# ou brew services start postgresql@16  # macOS

# Execute os testes a partir da raiz do projeto
dotnet test

# Para testes específicos de integração
dotnet test --filter "Category=Integration"
```

### 7. Backup e Restore (Desenvolvimento)

```bash
# Backup do banco de desenvolvimento (PostgreSQL local)
pg_dump -U postgres -h localhost BoSolutionDb > backup.sql

# Restore do backup
psql -U postgres -h localhost BoSolutionDb < backup.sql
```

### 8. Resolução de Problemas

#### PostgreSQL não conecta
- Verifique se o PostgreSQL está rodando: `sudo systemctl status postgresql`
- Verifique se está ouvindo na porta: `netstat -an | grep 5432`
- Verifique os logs: `sudo journalctl -u postgresql`

#### Erro de Migration
- Certifique-se de que o PostgreSQL está rodando
- Verifique a connection string
- Execute: `dotnet ef database drop --force` e depois `dotnet ef database update`

#### Porta ocupada
- Se a porta 5432 estiver ocupada por outro serviço, você pode:
  - Parar o serviço conflitante
  - Ou configurar PostgreSQL para usar outra porta editando `postgresql.conf`
- Atualize a connection string correspondentemente.

---

## 🔐 Autenticação JWT

A API implementa autenticação JWT (JSON Web Token) para proteger os endpoints e controlar o acesso aos recursos.

### Endpoints de Autenticação

#### Registro de Usuário
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "nome": "João Silva",
  "email": "joao.silva@exemplo.com",
  "senha": "MinhaSenh@123",
  "confirmarSenha": "MinhaSenh@123",
  "tipoUsuario": 3
}
```

**Tipos de Usuário:**
- `1` = Suite (Administradores centrais)
- `2` = UsuarioParceiro (Usuários de empresas parceiras)
- `3` = UsuarioFinal (Usuários finais de empresas clientes)

#### Login
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "admin@bosolution.com",
  "senha": "123456",
  "lembrarMe": false
}
```

**Resposta:**
```json
{
  "sucesso": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "expiracao": "2025-08-12T00:44:57.3787201Z",
  "refreshToken": "/Cns9mMh1Uen7U5DiWgaqQ=="
}
```

#### Logout
```http
POST /api/v1/auth/logout
Authorization: Bearer {seu_token_jwt}
```

### Usuários de Teste

Para facilitar os testes, existem usuários pré-cadastrados:

| Email | Senha | Tipo | Descrição |
|-------|-------|------|-----------|
| admin@bosolution.com | 123456 | Suite | Administrador central |
| parceiro@teste.com | 123456 | UsuarioParceiro | Usuário de empresa parceira |
| usuario@teste.com | 123456 | UsuarioFinal | Usuário final |

### Fluxo de Autenticação

1. **Registro/Login**: Obtenha um token JWT através dos endpoints de autenticação
2. **Autorização**: Inclua o token no header `Authorization: Bearer {token}` em todas as requisições
3. **Acesso Protegido**: Todos os endpoints `/api/v1/clientes/*` requerem autenticação
4. **Expiração**: Tokens expiram em 8 horas (24 horas se "lembrarMe" = true)

### Exemplo de Uso Completo

```bash
# 1. Fazer login
TOKEN=$(curl -X POST http://localhost:5260/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@bosolution.com", "senha": "123456"}' \
  | jq -r '.token')

# 2. Acessar endpoint protegido
curl -X GET http://localhost:5260/api/v1/clientes \
  -H "Authorization: Bearer $TOKEN"
```

### Swagger UI

Acesse `http://localhost:5260/swagger` para:
- Testar todos os endpoints interativamente
- Configurar autenticação JWT clicando em "Authorize"
- Ver documentação completa com exemplos

### Estrutura para Expansão Futura

A implementação atual já suporta:
- **Claims personalizadas**: UserType, EmpresaParceiraId, EmpresaClienteId
- **Roles**: Facilmente expansível através do enum TipoUsuario
- **Refresh tokens**: Estrutura pronta (implementação mock)
- **Multi-tenancy**: Suporte a empresas parceiras e clientes via claims

### Segurança

⚠️ **Importante**: Esta é uma implementação para desenvolvimento/demonstração:
- Use senhas seguras e hashing adequado (BCrypt) em produção
- Configure JWT Secret Key segura em variáveis de ambiente
- Implemente refresh token persistence e revogação
- Adicione rate limiting e validações adicionais

---

## 🔐 Sistema de Usuários e Permissões (NOVO)

A API agora implementa um sistema completo de usuários e permissões com hierarquia de acesso e controle granular de recursos.

### Hierarquia de Usuários

**UserSystem (Suite)** → **UserOperator (UsuarioParceiro)** → **UserClient (UsuarioFinal)**

#### 1. UserSystem (Suite)
- Administradores centrais da plataforma
- Podem criar outros UserSystem e UserOperator
- Acesso total ao sistema
- Todas as permissões por padrão

#### 2. UserOperator (UsuarioParceiro)  
- Usuários de empresas parceiras
- Podem criar UserClient
- Gerenciam clientes finais dentro do seu escopo
- Permissões específicas por categoria

#### 3. UserClient (UsuarioFinal)
- Usuários finais de empresas clientes
- Não podem criar outros usuários
- Acesso limitado aos recursos da sua empresa
- Permissões restritas e específicas

### Endpoints de Usuários

#### Listar Usuários
```bash
GET /api/v1/usuarios?tipoUsuario=2&ativo=true&pagina=1&tamanhoPagina=20
Authorization: Bearer {token}
```

#### Criar UserSystem (apenas Suite pode criar)
```bash
POST /api/v1/usuarios/system
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Admin Sistema",
  "email": "admin@sistema.com", 
  "senha": "MinhaSenh@123"
}
```

#### Criar UserOperator (apenas Suite pode criar)
```bash
POST /api/v1/usuarios/operator
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Operador Parceiro",
  "email": "operador@parceiro.com",
  "senha": "MinhaSenh@123", 
  "empresaParceiraId": "550e8400-e29b-41d4-a716-446655440000",
  "departamento": "TI"
}
```

#### Criar UserClient (Suite e Operator podem criar)
```bash
POST /api/v1/usuarios/client
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Cliente Final",
  "email": "cliente@empresa.com",
  "senha": "MinhaSenh@123",
  "empresaClienteId": "550e8400-e29b-41d4-a716-446655440001", 
  "codigoCliente": "CLI001"
}
```

### Sistema de Permissões

#### Categorias de Permissões:
- **Usuários**: CRUD de usuários
- **Clientes**: CRUD de clientes
- **Permissões**: Gestão de permissões
- **Relatórios**: Acesso a relatórios
- **Configurações**: Configurações do sistema

#### Listar Permissões Disponíveis
```bash
GET /api/v1/permissoes?categoria=Usuários&ativo=true
Authorization: Bearer {token}
```

#### Atribuir Permissão a Usuário
```bash
POST /api/v1/permissoes/atribuir
Authorization: Bearer {token}
Content-Type: application/json

{
  "usuarioId": "550e8400-e29b-41d4-a716-446655440000",
  "permissaoId": "550e8400-e29b-41d4-a716-446655440001",
  "dataExpiracao": "2024-12-31T23:59:59Z",
  "observacoes": "Acesso temporário para projeto específico"
}
```

#### Remover Permissão de Usuário
```bash
DELETE /api/v1/permissoes/remover/{usuarioId}/{permissaoId}
Authorization: Bearer {token}
```

#### Listar Permissões de um Usuário
```bash
GET /api/v1/permissoes/usuario/{usuarioId}
Authorization: Bearer {token}
```

### Códigos de Permissão

| Código | Descrição | Categoria |
|--------|-----------|-----------|
| USUARIOS_ADMIN | Administrar usuários completamente | Usuários |
| USUARIOS_READ | Visualizar lista de usuários | Usuários |
| USUARIOS_CREATE | Criar novos usuários | Usuários |
| USUARIOS_UPDATE | Atualizar usuários existentes | Usuários |
| USUARIOS_DELETE | Excluir usuários | Usuários |
| CLIENTES_ADMIN | Administrar clientes completamente | Clientes |
| PERMISSOES_ADMIN | Administrar permissões | Permissões |
| RELATORIOS_READ | Visualizar relatórios | Relatórios |

### Exemplo de Fluxo Completo

```bash
# 1. Login como Suite (admin)
TOKEN=$(curl -X POST http://localhost:5260/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@bosolution.com", "senha": "123456"}' \
  | jq -r '.token')

# 2. Criar um operador
OPERATOR_RESULT=$(curl -X POST http://localhost:5260/api/v1/usuarios/operator \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "João Operador",
    "email": "joao@parceiro.com",
    "senha": "MinhaSenh@123",
    "empresaParceiraId": "550e8400-e29b-41d4-a716-446655440000",
    "departamento": "Operações"
  }')

OPERATOR_ID=$(echo $OPERATOR_RESULT | jq -r '.id')

# 3. Listar permissões disponíveis
curl -X GET "http://localhost:5260/api/v1/permissoes" \
  -H "Authorization: Bearer $TOKEN"

# 4. Atribuir permissão de leitura de clientes ao operador
PERMISSION_ID="497ded8c-0b02-47df-86c7-bb61e65cf502" # CLIENTES_READ
curl -X POST http://localhost:5260/api/v1/permissoes/atribuir \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"usuarioId\": \"$OPERATOR_ID\",
    \"permissaoId\": \"$PERMISSION_ID\",
    \"observacoes\": \"Acesso padrão para operador\"
  }"

# 5. Verificar permissões do operador
curl -X GET "http://localhost:5260/api/v1/permissoes/usuario/$OPERATOR_ID" \
  -H "Authorization: Bearer $TOKEN"
```

### Proteção de Endpoints

Todos os endpoints são protegidos por:

1. **Autenticação JWT**: Token válido obrigatório
2. **Autorização por Tipo**: Verificação do tipo de usuário
3. **Autorização por Permissão**: Verificação de permissões específicas

```csharp
// Exemplo de proteção por tipo de usuário
[AutorizarTipoUsuario(TipoUsuario.Suite)]
public async Task<IActionResult> CriarUsuarioSystem([FromBody] CriarUsuarioDto request)

// Exemplo de proteção por permissão específica  
[AutorizarPermissao(Permissoes.USUARIOS_READ)]
public async Task<IActionResult> ListarUsuarios(...)
```

---

---

## 📚 UserManagement Module API Examples (NEW)

O módulo **UserManagement** implementa operações CRUD completas e funcionalidades avançadas para gestão de usuários seguindo padrões CQRS, Clean Architecture e autenticação JWT.

### Hierarquia de Usuários

**UserSystem (Suite)** → **UserOperator (UsuarioParceiro)** → **UserClient (UsuarioFinal)**

#### 1. UserSystem (Suite)
- Administradores centrais da plataforma
- Podem criar UserOperator e outros UserSystem
- Acesso total ao sistema

#### 2. UserOperator (UsuarioParceiro)  
- Usuários de empresas parceiras
- Podem criar UserClient
- Gerenciam clientes finais dentro do seu escopo

#### 3. UserClient (UsuarioFinal)
- Usuários finais de empresas clientes
- Acesso limitado aos recursos da sua empresa

### Endpoints Principais

#### **Listar Usuários com Filtros**
```bash
GET /api/v1/users?tipoUsuario=2&ativo=true&pagina=1&tamanhoPagina=20
Authorization: Bearer {token}
```

**Resposta:**
```json
{
  "dados": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "nome": "João Operador",
      "email": "joao@parceiro.com",
      "tipoUsuario": 2,
      "ativo": true,
      "departamento": "TI",
      "ultimoLogin": "2024-12-07T10:30:00Z"
    }
  ],
  "totalRegistros": 15,
  "paginaAtual": 1,
  "tamanhoPagina": 20,
  "totalPaginas": 1,
  "temProximaPagina": false,
  "temPaginaAnterior": false
}
```

#### **Buscar Usuário por ID**
```bash
GET /api/v1/users/{id}
Authorization: Bearer {token}
```

**Resposta:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "nome": "João Operador",
  "email": "joao@parceiro.com",
  "tipoUsuario": 2,
  "empresaParceiraId": "550e8400-e29b-41d4-a716-446655440000",
  "departamento": "TI",
  "ultimoLogin": "2024-12-07T10:30:00Z",
  "contaBloqueada": false,
  "ativo": true,
  "criadoEm": "2024-11-01T09:00:00Z",
  "atualizadoEm": "2024-12-01T14:20:00Z",
  "criadoPorUsuarioId": "987fcdeb-51a2-43d1-b789-123456789abc",
  "emailVerificado": true,
  "telefoneVerificado": false,
  "temMFAAtivo": false
}
```

#### **Estatísticas de Usuários**
```bash
GET /api/v1/users/statistics
Authorization: Bearer {token}
```

**Resposta:**
```json
{
  "totalUsuarios": 156,
  "usuariosAtivos": 142,
  "usuariosInativos": 14,
  "totalSuite": 5,
  "totalOperadores": 23,
  "totalClientes": 128,
  "ultimaAtualizacao": "2024-12-07T15:45:00Z"
}
```

### Criação de Usuários

#### **Criar UserSystem (Suite)**
```bash
POST /api/v1/users/system
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Administrador Sistema",
  "email": "admin@sistema.com",
  "senha": "MinhaSenh@123"
}
```

**Restrições:**
- Apenas usuários Suite podem criar outros usuários Suite
- Email deve ser único no sistema
- Senha deve ter pelo menos 6 caracteres e atender critérios de complexidade

#### **Criar UserOperator (UsuarioParceiro)**
```bash
POST /api/v1/users/operator
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "João Operador",
  "email": "joao@parceiro.com",
  "senha": "MinhaSenh@123",
  "empresaParceiraId": "550e8400-e29b-41d4-a716-446655440000",
  "departamento": "TI"
}
```

**Restrições:**
- Apenas usuários Suite podem criar usuários Operator
- `empresaParceiraId` é obrigatório

#### **Criar UserClient (UsuarioFinal)**
```bash
POST /api/v1/users/client
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "Maria Cliente",
  "email": "maria@empresa.com",
  "senha": "MinhaSenh@123",
  "empresaClienteId": "550e8400-e29b-41d4-a716-446655440001",
  "codigoCliente": "CLI001"
}
```

**Restrições:**
- Usuários Suite e Operator podem criar usuários Client
- `empresaClienteId` é obrigatório

### Operações de Atualização

#### **Atualizar Usuário**
```bash
PUT /api/v1/users/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "nome": "João Silva Operador",
  "email": "joao.silva@parceiro.com",
  "departamento": "Operações"
}
```

#### **Alterar Status do Usuário**
```bash
PATCH /api/v1/users/{id}/status?ativo=false
Authorization: Bearer {token}
```

#### **Alterar Senha**
```bash
POST /api/v1/users/{id}/change-password
Authorization: Bearer {token}
Content-Type: application/json

{
  "senhaAtual": "SenhaAtual123",
  "novaSenha": "NovaSenha@456",
  "confirmarNovaSenha": "NovaSenha@456"
}
```

### Gerenciamento de Permissões

#### **Listar Permissões do Usuário**
```bash
GET /api/v1/users/{id}/permissions
Authorization: Bearer {token}
```

**Resposta:**
```json
{
  "permissoes": [
    {
      "id": "perm-123",
      "codigo": "USUARIOS_READ",
      "nome": "Leitura de Usuários",
      "descricao": "Permite visualizar dados de usuários",
      "tipoPermissao": 1,
      "categoriaRecurso": 1,
      "ativo": true,
      "dataExpiracao": null
    }
  ],
  "sucesso": true
}
```

#### **Gerenciar Permissões (Adicionar/Remover)**
```bash
POST /api/v1/users/{id}/permissions
Authorization: Bearer {token}
Content-Type: application/json

{
  "permissoesIds": [
    "perm-123",
    "perm-456"
  ],
  "adicionar": true,
  "dataExpiracao": "2025-12-31T23:59:59Z",
  "observacoes": "Acesso temporário para projeto específico"
}
```

### Consultas Especializadas

#### **Buscar Usuários por Tipo**
```bash
GET /api/v1/users/by-type/2?pagina=1&tamanhoPagina=10&apenasAtivos=true
Authorization: Bearer {token}
```

#### **Listar Usuários Criados pelo Usuário Atual**
```bash
GET /api/v1/users/my-created-users
Authorization: Bearer {token}
```

#### **Obter Detalhes Completos do Usuário**
```bash
GET /api/v1/users/{id}/details
Authorization: Bearer {token}
```

### Exclusão de Usuários

#### **Excluir Usuário (Soft Delete)**
```bash
DELETE /api/v1/users/{id}
Authorization: Bearer {token}
```

**Nota:** Realiza exclusão lógica (soft delete) desativando o usuário sem remoção física dos dados.

### Fluxo Completo de Exemplo

```bash
# 1. Login como Suite (admin)
TOKEN=$(curl -X POST http://localhost:5260/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@bosolution.com", "senha": "123456"}' \
  | jq -r '.token')

# 2. Obter estatísticas de usuários
curl -X GET "http://localhost:5260/api/v1/users/statistics" \
  -H "Authorization: Bearer $TOKEN"

# 3. Criar um operador
OPERATOR_RESULT=$(curl -X POST http://localhost:5260/api/v1/users/operator \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "João Operador",
    "email": "joao@parceiro.com",
    "senha": "MinhaSenh@123",
    "empresaParceiraId": "550e8400-e29b-41d4-a716-446655440000",
    "departamento": "Operações"
  }')

OPERATOR_ID=$(echo $OPERATOR_RESULT | jq -r '.id')

# 4. Listar permissões do operador
curl -X GET "http://localhost:5260/api/v1/users/$OPERATOR_ID/permissions" \
  -H "Authorization: Bearer $TOKEN"

# 5. Buscar usuários do tipo Operator
curl -X GET "http://localhost:5260/api/v1/users/by-type/2?apenasAtivos=true" \
  -H "Authorization: Bearer $TOKEN"

# 6. Atualizar dados do operador
curl -X PUT "http://localhost:5260/api/v1/users/$OPERATOR_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "João Silva Operador",
    "email": "joao.silva@parceiro.com",
    "departamento": "TI"
  }'
```

### Códigos de Status HTTP

| Código | Descrição |
|--------|-----------|
| 200    | Operação realizada com sucesso |
| 201    | Usuário criado com sucesso |
| 400    | Dados inválidos ou erro de validação |
| 401    | Token JWT inválido ou expirado |
| 403    | Sem permissão para executar a operação |
| 404    | Usuário não encontrado |
| 500    | Erro interno do servidor |

### Validações e Regras de Negócio

#### **Validações de Dados:**
- **Nome**: Obrigatório, máximo 100 caracteres
- **Email**: Obrigatório, formato válido, único no sistema
- **Senha**: Mínimo 6 caracteres, critérios de complexidade
- **EmpresaParceiraId**: Obrigatório para UserOperator
- **EmpresaClienteId**: Obrigatório para UserClient

#### **Regras de Hierarquia:**
- UserSystem pode criar UserOperator e outros UserSystem
- UserOperator pode criar apenas UserClient
- UserClient não pode criar outros usuários

#### **Permissões por Operação:**
- **Leitura**: `USUARIOS_READ`
- **Criação**: Baseada no tipo de usuário (autorização específica)
- **Atualização**: `USUARIOS_UPDATE`
- **Exclusão**: `USUARIOS_DELETE`
- **Gerenciar Permissões**: `PERMISSOES_ADMIN`

---

## Estrutura da Solução
    -> A solução implementa uma hierarquia multi-nível com três tipos de usuários principais:
        -> Suite (CoreSystem): Administradores centrais da plataforma que gerenciam todo o ecossistema
        -> PartnerUser: Usuários de PartnerCompanies que prestam serviços e gerenciam EndCompanies
        -> EndUser: Usuários finais de EndCompanies que consomem os serviços fornecidos pelos PartnerUsers
        
        A hierarquia funciona da seguinte forma:
        Suite → PartnerCompany (com PartnerUsers) → EndCompany (com EndUsers)
        
        ** Nova Estrutura Hierárquica:
            - Suite :
                -- Administradores centrais que gerenciam toda a solução
                -- Criam e gerenciam PartnerCompanies e EndCompanies
                -- Têm acesso total ao sistema e relatórios globais
            - PartnerUser :
                -- Usuários que trabalham para PartnerCompanies
                -- Gerenciam EndCompanies e EndUsers dentro do seu escopo
                -- Prestam serviços de manutenção, equipamentos e outras soluções
            - EndUser :
                -- Usuários finais que trabalham para EndCompanies
                -- Consomem serviços fornecidos pelos PartnerUsers
                -- Acessam recursos limitados relacionados à sua empresa
            - PartnerCompany :
                -- Clientes diretos da Suite que prestam serviços
                -- Gerenciam múltiplas EndCompanies como sub-clientes
            - EndCompany :
                -- Sub-clientes das PartnerCompanies
                -- Beneficiários finais dos serviços na cadeia

        ** Recuperação de senha:
        -> A solução deve permitir que os usuários recuperem suas senhas através de um processo de recuperação de senha.
        -> O processo de recuperação de senha deve ser seguro e fácil de usar, garantindo que apenas o usuário legítimo possa recuperar sua senha.
        -> O processo de recuperação de senha deve incluir a verificação da identidade do usuário, como envio de um código de verificação por e-mail ou SMS.
        -> Após a verificação da identidade, o usuário deve ser capaz de redefinir sua senha de forma simples e rápida.
        -> A opção de MFA (Multi-Factor Authentication) deve ser oferecida como uma camada adicional de segurança para a recuperação de senha, garantindo que o usuário tenha acesso ao seu e-mail ou telefone registrado.
        -> A solução deve registrar todas as tentativas de recuperação de senha, incluindo sucesso e falhas, para fins de auditoria e segurança.
        -> A solução deve permitir que os usuários atualizem suas informações de contato, como e-mail e número de telefone, para garantir que possam receber códigos de verificação durante o processo de recuperação de senha.
        -> A solução deve fornecer uma interface amigável para os usuários iniciarem o processo de recuperação de senha, com instruções claras e concisas.
        
    -> A solução será composta por uma API RESTful, uma aplicação web e um aplicativo móvel.
    -> A solução será dividida em camadas para melhor organização e manutenção do código.
    -> A solução seguirá os princípios de Clean Architecture.
    -> A solução utilizará o padrão CQRS (Command Query Responsibility Segregation) para separar as operações de leitura e escrita.
    -> A solução utilizará o padrão Mediator para desacoplar as interações entre os componentes.
    -> A solução utilizará o padrão SOLID para garantir a qualidade do código e facilitar a manutenção.
    -> A solução será desenvolvida utilizando a linguagem de programação C# e o framework .NET Core, Entity Framework.
    -> A solução utilizará o padrão de injeção de dependência para gerenciar as dependências entre os componentes.
    - A solução utilizará o padrão de repositório para abstrair o acesso a dados.
    -> A solução será testada utilizando testes unitários e testes de integração.
    -> A solução utilizará o padrão de eventos para comunicação entre os componentes.
    -> A solução será documentada utilizando Swagger para a API RESTful.
    -> A solução será hospedada em um ambiente de nuvem para garantir escalabilidade e disponibilidade. (azure)
    -> A solução será hospedada em um ambiente de nuvem para garantir escalabilidade e disponibilidade. (azure)
    -> A solução utilizará o padrão de microserviços para organizar os componentes da aplicação.
    -> A solução será monitorada utilizando ferramentas de monitoramento e logging para garantir a disponibilidade e performance.
    -> A solução será configurada para suportar múltiplos ambientes (desenvolvimento, homologação, produção) com configurações específicas para cada ambiente.
    -> A solução será testada em ambientes de integração contínua (CI) e entrega contínua (CD) para garantir a qualidade e agilidade nas entregas.
    -> A solução será implantada utilizando ferramentas de automação de infraestrutura (Infrastructure as Code - IaC) para garantir a consistência e reprodutibilidade das implantações.
    -> A solução será gerenciada utilizando ferramentas de gerenciamento de configuração (Configuration Management) para garantir a consistência e reprodutibilidade das configurações.
    -> A solução será desenvolvida seguindo as melhores práticas de segurança, incluindo autenticação e autorização, criptografia de dados sensíveis e proteção contra ataques comuns (como SQL Injection, XSS, CSRF).
    -> A solução será testada em ambientes de pré-produção para garantir a qualidade e segurança antes da implantação em produção.
    -> A solução será documentada utilizando ferramentas de documentação automática para garantir a consistência e atualização da documentação.
    -> A solução será desenvolvida seguindo as melhores práticas de desenvolvimento ágil, incluindo iterações curtas, feedback contínuo e colaboração entre equipes.
    -> A solução será desenvolvida seguindo as melhores práticas de DevOps, incluindo automação de testes, integração contínua e entrega contínua.
    -> A solução será desenvolvida seguindo as melhores práticas de arquitetura de software, incluindo separação de preocupações, modularidade e reutilização de código.
    -> A solução será desenvolvida seguindo as melhores práticas de design de software, incluindo design orientado a objetos, design baseado em componentes e design baseado em serviços.
    -> A solução será desenvolvida seguindo as melhores práticas de programação, incluindo código limpo, testes automatizados e revisão de código.

** Projetos envolvidos:
- BoSolution.Api :
    -- API RESTful para acesso aos recursos da solução.
- BoSolution.Application :
    -- Camada de aplicação que orquestra as regras de negócio.
- BoSolution.Domain :
    -- Camada de domínio que contém as entidades e regras de negócio.
        entidades (ATUALIZADAS PARA NOVA HIERARQUIA):
        - User :
            -- Entidade base que representa um usuário do sistema.
            -- Propriedades: Id, Name, Email, PasswordHash, UserType (Suite, PartnerUser, EndUser), IsActive.
            -- SuiteUser: Administradores com acesso total ao sistema
            -- PartnerUser: Usuários de PartnerCompanies com PartnerCompanyId, Department
            -- EndUser: Usuários finais com PartnerUserId, EndCompanyId, ClientCode
        - Company :
            -- Entidade que representa uma empresa no sistema.
            -- PartnerCompany: Empresas parceiras que prestam serviços (PartnerUserIds)
            -- EndCompany: Empresas clientes finais (ParentPartnerCompanyId)
            -- Propriedades: Id, Name, CNPJ, Email, Phone, Address, CompanyType, IsActive.
        - Interaction :
            -- Entidade que representa uma interação entre um usuário e um cliente.
            -- Propriedades: Id, UserId, ClientId, InteractionType, InteractionDate, Notes.
        - Sale :
            -- Entidade que representa uma venda realizada por um usuário.
            -- Propriedades: Id, UserId, ClientId, SaleDate, TotalAmount, Status.
        - Report :
            -- Entidade que representa um relatório comercial.
            -- Propriedades: Id, UserId, ReportType, StartDate, EndDate, Data.
        - Notification :
            -- Entidade que representa uma notificação para os usuários.
            -- Propriedades: Id, UserId, NotificationType, Message, IsRead, CreatedAt.
        - Equipment :
            -- Entidade que representa um equipamento utilizado na solução.
            -- Propriedades: Id, Name, Description, SerialNumber, IsActive.
        - Plant :
            -- Entidade que representa uma planta onde os serviços são realizados.
            -- Propriedades: Id, Name, Location, Description, IsActive.
        - Sector :
            -- Entidade que representa um setor dentro de uma planta.
            -- Propriedades: Id, Name, Description, PlantId, IsActive.
        - Insumo :
            -- Entidade que representa um insumo utilizado na solução.
            -- Propriedades: Id, Name, Description, Quantity, IsActive.
        - Maintenance :
            -- Entidade que representa uma manutenção realizada em um equipamento.
            -- Propriedades: Id, EquipmentId, MaintenanceType, ScheduledDate, ActualDate, Status, Notes.
        
- BoSolution.Infrastructure :
    -- Camada de infraestrutura que implementa o acesso a dados e serviços externos.
    Banco de dados:
    - BoSolution.Database :
        -- Banco de dados utilizado para persistência das informações da solução.
        ** Banco de dados relacional: PostgreSQL.
    - Frameworks e bibliotecas:
        -- Utilização de frameworks: Entity Framework.
- BoSolution.Mobile :
    -- Aplicativo móvel para acesso aos recursos da solução.

- BoSolution.CrmWeb :
    -- Tecnologia: React no front-end.
    -- Interface web para gestão de usuários, clientes, interações, vendas e relatórios comerciais.
        1 - Destinada a gestão dos usuários do sistema.
            ** Módulos envolvidos:
            - UserManagement :
                -- Gestão de usuários e permissões de acesso.
            - ClientManagement :
                -- Gestão de clientes e interações. 
            - SalesManagement :
                -- Gestão de vendas e relatórios comerciais.
            - ReportManagement :
                -- Gestão de relatórios comerciais e análises.
        2 - Tela inicial para acesso aos recursos da solução.
            - Dashboard :
                -- Painel de controle com informações resumidas e acesso rápido aos recursos.
            - Notifications :
                -- Notificações e alertas para os usuários.
            - Settings :
                -- Configurações da aplicação e preferências do usuário.
            - ModulesClient :
                -- Módulos específicos para os clientes.
            - ModulesOperator (Acesso restrito aos usuários do tipo UserSystem e UserOperator se este for permitido) :
                -- Módulos específicos para os operadores.
            - Help :
                -- Ajuda e suporte para os usuários.
            
- BoSolution.Shared :
    -- Biblioteca compartilhada com utilitários e constantes.
- BoSolution.Tests.Integration :
    -- Testes de integração para validar a comunicação entre os componentes.
- BoSolution.Tests.Unit :
    -- Testes unitários para validar as regras de negócio.
- BoSolution.WebSuite :
    -- Interface web principal da solução.
    -- Tecnologia: React no front-end.
    -> A suíte é um ecossistema poderoso, com duas camadas de clientes. Na primeira, seu cliente oferece serviços de manutenção preventiva, corretiva e preditiva, além de vender e alugar equipamentos. O cliente do seu cliente tem autonomia para agendar, monitorar manutenções e até solicitar novos serviços pelo portal. Além disso, seu cliente conta com ferramentas avançadas para otimizar manutenção e monitoramento, usando previsões precisas para datas mais adequadas, com base na vida útil dos equipamentos e insumos. Essa suíte é uma solução completa, garantindo eficiência, transparência e controle tanto para os prestadores de serviço quanto para os clientes finais
    -- A suíte é uma solução completa, que integra todos os módulos necessários para a gestão eficiente de usuários, clientes, interações, vendas e relatórios comerciais.
    -- O cliente receberá notificaçãos sobre as interações, vendas e relatórios comerciais através de notificações push no aplicativo móvel e notificações por e-mail.
    -- A suite gerenciará as plantas, setores, equipamentos e insumos, usamos ou necessários para a gestão eficiente dos serviços prestados.

## 🛠️ Módulo Settings - Configurações do Usuário

O módulo Settings fornece uma API completa para gerenciamento de configurações pessoais dos usuários, incluindo preferências, informações de contato, configurações de segurança e privacidade.

### Funcionalidades Implementadas

#### 🎨 Configurações de Preferências
- **Idioma**: Suporte para pt-BR, en-US, es-ES
- **Tema**: Light, Dark, Auto
- **Fuso Horário**: Configuração de timezone
- **Formatos**: Data (dd/MM/yyyy, MM/dd/yyyy, yyyy-MM-dd) e Hora (24h, 12h)
- **Moeda**: BRL, USD, EUR
- **Paginação**: Número de itens por página (1-100)

#### 📧 Informações de Contato  
- **Emails**: Principal (obrigatório) e secundário (opcional)
- **Telefones**: Principal e secundário com validação
- **Endereço**: Logradouro, cidade, estado, CEP, país
- **Verificação**: Status de verificação de email e telefone

#### 🔒 Configurações de Segurança
- **Autenticação de Dois Fatores (2FA)**: Email, SMS, Google Authenticator
- **Códigos de Backup**: Para recuperação de conta
- **Timeout de Sessão**: Configurável (0-43200 minutos)
- **IPs Confiáveis**: Lista de endereços IP permitidos
- **Notificações de Login**: Alertas de acessos suspeitos

#### 🔔 Configurações de Notificação
- **Email**: Notificações por email ativas/inativas
- **Push**: Notificações push para dispositivos móveis
- **SMS**: Notificações por mensagem de texto
- **Categorias**: Login, segurança, manutenção, marketing, relatórios

#### 🛡️ Configurações de Privacidade
- **Visibilidade do Perfil**: Controle de exposição pública
- **Compartilhamento**: Email e telefone visíveis para outros usuários
- **Retenção de Dados**: Configuração de tempo de retenção
- **Consentimentos**: Tracking, analytics e cookies

### Endpoints da API

#### Configurações Gerais
```http
# Obter todas as configurações do usuário
GET /api/v1/settings
Authorization: Bearer {token}

# Atualizar preferências (idioma, tema, etc.)
PUT /api/v1/settings/preferences
Content-Type: application/json
Authorization: Bearer {token}

{
  "language": "pt-BR",
  "theme": "dark",
  "timeZone": "America/Sao_Paulo",
  "dateFormat": "dd/MM/yyyy",
  "timeFormat": "24h",
  "currency": "BRL",
  "itemsPerPage": 50
}
```

#### Informações de Contato
```http
# Obter informações de contato
GET /api/v1/settings/contact
Authorization: Bearer {token}

# Atualizar informações de contato
PUT /api/v1/settings/contact
Content-Type: application/json
Authorization: Bearer {token}

{
  "primaryEmail": "usuario@exemplo.com",
  "secondaryEmail": "backup@exemplo.com",
  "primaryPhone": "+55 11 99999-9999",
  "address": "Rua Exemplo, 123",
  "city": "São Paulo",
  "state": "SP",
  "postalCode": "01234-567",
  "country": "Brasil"
}
```

#### Configurações de Segurança
```http
# Obter configurações de segurança
GET /api/v1/settings/security
Authorization: Bearer {token}

# Atualizar configurações de segurança
PUT /api/v1/settings/security
Content-Type: application/json
Authorization: Bearer {token}

{
  "twoFactorEnabled": true,
  "twoFactorMethods": ["email", "authenticator"],
  "sessionTimeout": 480,
  "logoutOnPasswordChange": true,
  "loginNotifications": true,
  "trustedIps": ["192.168.1.100", "10.0.0.50"]
}

# Alterar senha
POST /api/v1/settings/security/change-password
Content-Type: application/json
Authorization: Bearer {token}

{
  "currentPassword": "senhaAtual123",
  "newPassword": "novaSenha456",
  "confirmPassword": "novaSenha456"
}
```

#### Autenticação de Dois Fatores
```http
# Configurar 2FA
POST /api/v1/settings/security/setup-2fa
Content-Type: application/json
Authorization: Bearer {token}

{
  "method": "authenticator",
  "phoneNumber": "+55 11 99999-9999", // para SMS
  "code": "123456" // código de verificação
}

# Resposta para authenticator:
{
  "success": true,
  "message": "2FA configurado com sucesso",
  "data": {
    "secret": "MOCK2FA3BCDEF4GHI5JKL6MNO7PQR8STU",
    "qrCodeUrl": "https://chart.googleapis.com/chart?...",
    "backupCodes": ["123456789", "987654321", ...]
  }
}
```

#### Notificações e Privacidade
```http
# Atualizar configurações de notificação
PUT /api/v1/settings/notifications
Content-Type: application/json
Authorization: Bearer {token}

{
  "emailNotifications": true,
  "pushNotifications": false,
  "smsNotifications": false,
  "loginNotifications": true,
  "securityAlerts": true,
  "marketingEmails": false
}

# Atualizar configurações de privacidade
PUT /api/v1/settings/privacy
Content-Type: application/json
Authorization: Bearer {token}

{
  "profileVisible": true,
  "showEmail": false,
  "showPhone": false,
  "allowDataExport": true,
  "trackingConsent": false,
  "dataRetention": "1year"
}
```

#### Exportação de Dados e Opções
```http
# Exportar dados do usuário (LGPD/GDPR compliance)
GET /api/v1/settings/export?format=json
Authorization: Bearer {token}

# Obter opções disponíveis (idiomas, temas, etc.)
GET /api/v1/settings/options
# Endpoint público - não requer autenticação
```

### Autorização e Segurança

#### Princípio de Acesso
- **Usuários podem editar apenas suas próprias configurações**
- **Cada endpoint valida o token JWT e extrai o userId**
- **Não é possível acessar configurações de outros usuários**

#### Claims JWT Necessárias
```json
{
  "sub": "user-id-here",
  "user_id": "user-id-here",
  "nameid": "user-id-here"
}
```

#### Exemplo de Autorização
```csharp
private Guid GetCurrentUserId()
{
    var userIdClaim = User.FindFirst(ClaimTypes.NameIdentifier)?.Value 
                     ?? User.FindFirst("sub")?.Value 
                     ?? User.FindFirst("user_id")?.Value;
    
    return Guid.Parse(userIdClaim);
}
```

### Testes Unitários

O módulo Settings inclui testes unitários abrangentes:

```bash
# Executar apenas testes do módulo Settings
dotnet test --filter "Settings"

# Executar testes específicos
dotnet test --filter "UpdateUserPreferencesCommandTests"
dotnet test --filter "GetUserSettingsQueryTests"
```

#### Estrutura de Testes
```
tests/BoSolution.Tests.Unit/Application/Features/Settings/
├── Commands/
│   ├── UpdateUserPreferencesCommandTests.cs
│   ├── UpdateContactInfoCommandTests.cs
│   ├── UpdateSecuritySettingsCommandTests.cs
│   └── ChangePasswordCommandTests.cs
└── Queries/
    ├── GetUserSettingsQueryTests.cs
    ├── GetUserContactInfoQueryTests.cs
    └── GetUserSecuritySettingsQueryTests.cs
```

### Swagger Documentation

Acesse `http://localhost:5260/swagger` e procure pela seção **Settings** para:
- **Testar todos os endpoints interativamente**
- **Ver exemplos de request/response**  
- **Configurar autenticação JWT**
- **Validar esquemas de dados**

### Arquitetura Implementada

#### Domain Layer
- **UserSettings**: Entidade para preferências do usuário
- **UserContactInfo**: Entidade para informações de contato
- **UserSecuritySettings**: Entidade para configurações de segurança

#### Application Layer (CQRS)
- **Commands**: UpdateUserPreferences, UpdateContactInfo, UpdateSecuritySettings, ChangePassword, SetupTwoFactor
- **Queries**: GetUserSettings, GetUserContactInfo, GetUserSecuritySettings, ExportUserData
- **DTOs**: Validação completa com Data Annotations

#### API Layer
- **SettingsController**: Controlador versionado v1 com documentação Swagger completa
- **Autorização**: Validação automática do usuário logado
- **Validação**: ModelState e validações customizadas

### Próximos Passos para Produção

#### Implementações Pendentes (TODOs no código)
1. **Repository Integration**: Conectar com banco de dados real
2. **Cache Layer**: Implementar cache para configurações
3. **Email/SMS Service**: Envio real de códigos de verificação
4. **2FA Service**: Integração com Google Authenticator real
5. **Audit Logging**: Log de alterações para auditoria
6. **Data Export**: Geração de PDF/Excel para exportação

#### Exemplo de Implementação de Repository
```csharp
// TODO: Implementar no handler
var userSettings = await _userSettingsRepository.GetByUserIdAsync(userId);
if (userSettings == null)
{
    userSettings = new UserSettings(userId);
    await _userSettingsRepository.AddAsync(userSettings);
}

userSettings.UpdateLanguage(request.Preferences.Language);
userSettings.UpdateTheme(request.Preferences.Theme);
await _userSettingsRepository.UpdateAsync(userSettings);
```

### Compliance e Padrões

#### LGPD/GDPR
- **Exportação de dados**: Endpoint `/export` para atender direitos dos usuários
- **Configurações de privacidade**: Controle granular de dados pessoais
- **Retenção de dados**: Configurável por usuário

#### Segurança
- **Criptografia**: Dados sensíveis (2FA secrets, backup codes) devem ser criptografados
- **Rate Limiting**: Implementar para endpoints críticos (change-password, setup-2fa)
- **Audit Trail**: Log completo de alterações de configurações

