# BoSolution - Sistema CRM Modular

## 📋 Visão Geral

O BoSolution é um sistema de CRM modular e escalável, projetado seguindo princípios de Clean Architecture e arquitetura baseada em microserviços. O sistema suporta uma hierarquia multi-nível de usuários e empresas, permitindo gestão centralizada e descentralizada de clientes e serviços.

## 🏗️ Arquitetura do Sistema

### Diagrama de Arquitetura

```mermaid
graph TB
    subgraph "Frontend Layer"
        WEB[BoSolution.CrmWeb<br/>React SPA]
        MOBILE[BoSolution.Mobile<br/>App Mobile]
    end

    subgraph "API Gateway Layer"
        GATEWAY[API Gateway<br/>Versionamento & Roteamento]
    end

    subgraph "Microservices Layer"
        CADASTRO[BoSolution.CadastroCentral.Api<br/>Gestão de Cadastros]
        AUTH[BoSolution.Auth<br/>Autenticação & Autorização]
        USER[BoSolution.UserManagement<br/>Gestão de Usuários]
        SALES[BoSolution.Sales<br/>Gestão de Vendas]
    end

    subgraph "Core Layer"
        SHARED[BoSolution.Shared<br/>Enums & Constantes]
        DOMAIN[BoSolution.Domain<br/>Entidades & Regras de Negócio]
        APP[BoSolution.Application<br/>CQRS & Handlers]
        INFRA[BoSolution.Infrastructure<br/>Dados & Serviços Externos]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL<br/>Banco Principal)]
        CACHE[(Redis<br/>Cache)]
        FILES[(Blob Storage<br/>Arquivos)]
    end

    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GATEWAY --> CADASTRO
    GATEWAY --> AUTH
    GATEWAY --> USER
    GATEWAY --> SALES
    
    CADASTRO --> APP
    AUTH --> APP
    USER --> APP
    SALES --> APP
    
    APP --> DOMAIN
    APP --> INFRA
    DOMAIN --> SHARED
    INFRA --> DB
    INFRA --> CACHE
    INFRA --> FILES
```

### Hierarquia de Usuários

```mermaid
graph TD
    SUITE[Suite - Administradores Centrais]
    PARTNER_COMPANY[PartnerCompany - Empresas Parceiras]
    END_COMPANY[EndCompany - Empresas Clientes]
    
    SUITE_USER[Suite Users<br/>Acesso Total]
    PARTNER_USER[Partner Users<br/>Gestão de EndCompanies]
    END_USER[End Users<br/>Consumo de Serviços]
    
    SUITE --> SUITE_USER
    SUITE --> PARTNER_COMPANY
    PARTNER_COMPANY --> PARTNER_USER
    PARTNER_COMPANY --> END_COMPANY
    END_COMPANY --> END_USER
    
    PARTNER_USER -.-> END_COMPANY
    PARTNER_USER -.-> END_USER
```

## 🚀 Tecnologias Utilizadas

### Backend
- **.NET 8**: Framework principal
- **ASP.NET Core**: APIs RESTful
- **Entity Framework Core**: ORM para acesso a dados
- **MediatR**: Implementação de CQRS
- **JWT Bearer**: Autenticação e autorização
- **Swagger/OpenAPI**: Documentação de APIs
- **PostgreSQL**: Banco de dados principal

### Frontend
- **React**: Interface web
- **TypeScript**: Tipagem estática
- **Vite**: Build tool

### DevOps & Infrastructure
- **Azure**: Cloud hosting
- **CI/CD**: Integração e entrega contínua

## 📁 Estrutura do Projeto

```
BoSolution/
├── src/
│   ├── Core/                          # Camada central
│   │   ├── BoSolution.Shared/          # Biblioteca compartilhada
│   │   ├── BoSolution.Domain/          # Entidades e regras de negócio
│   │   ├── BoSolution.Application/     # Casos de uso (CQRS)
│   │   └── BoSolution.Infrastructure/  # Acesso a dados e serviços externos
│   │
│   ├── Services/                       # Microserviços
│   │   ├── BoSolution.CadastroCentral.Api/  # API de cadastros
│   │   └── BoSolution.Auth/            # Serviço de autenticação
│   │
│   └── Presentation/                   # Camada de apresentação
│       ├── BoSolution.CrmWeb/          # Frontend React
│       └── BoSolution.Mobile/          # App mobile (futuro)
│
├── tests/                              # Testes
├── docs/                               # Documentação
└── README.md
```

## 🏛️ Principais Entidades

### Entidades Centrais

#### 1. Usuario
```csharp
public class Usuario : BaseEntity
{
    public string Nome { get; private set; }
    public string Email { get; private set; }
    public TipoUsuario TipoUsuario { get; private set; }
    public Guid? EmpresaParceiraId { get; private set; }
    public Guid? EmpresaClienteId { get; private set; }
    // ... outras propriedades
}
```

#### 2. ClienteRaiz (Empresa Parceira)
```csharp
public class ClienteRaiz : ClienteBase
{
    public IReadOnlyCollection<SubCliente> SubClientes { get; }
    // ... métodos de gestão
}
```

#### 3. SubCliente (Empresa Cliente)
```csharp
public class SubCliente : ClienteBase
{
    public Guid ClienteRaizId { get; private set; }
    public ClienteRaiz ClienteRaiz { get; private set; }
    // ... propriedades específicas
}
```

#### 4. Modulo & PermissaoModulo
Sistema de permissões granulares por módulo:
```csharp
public class PermissaoModulo : BaseEntity
{
    public bool PodeLer { get; private set; }
    public bool PodeEscrever { get; private set; }
    public bool PodeExcluir { get; private set; }
    public bool PodeAdministrar { get; private set; }
    // ... outras propriedades
}
```

#### 5. RegistroLogin
Auditoria completa de acessos:
```csharp
public class RegistroLogin : BaseEntity
{
    public StatusLogin Status { get; private set; }
    public string EnderecoIP { get; private set; }
    public string UserAgent { get; private set; }
    // ... dados de rastreamento
}
```

## 🔐 Autenticação e Autorização

### JWT Token Structure
```json
{
  "sub": "user-id",
  "email": "user@example.com",
  "name": "Nome do Usuário",
  "UserType": "Suite|UsuarioParceiro|UsuarioFinal",
  "EmpresaParceiraId": "company-id",
  "EmpresaClienteId": "client-id"
}
```

### Políticas de Autorização
- **SuiteOnly**: Apenas administradores centrais
- **SuiteOrPartner**: Suite e usuários parceiros
- **ManagePartnerCompanies**: Gestão de empresas parceiras
- **ManageEndCompanies**: Gestão de empresas clientes

## 🌐 APIs Disponíveis

### CadastroCentral API (v1)

#### Endpoints de Clientes

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/v1/clientes` | Lista clientes com paginação |
| POST | `/api/v1/clientes` | Cria novo cliente raiz |
| GET | `/api/v1/clientes/{id}` | Busca cliente por ID |

#### Exemplo de Requisição
```bash
# Buscar clientes
curl -X GET "http://localhost:5260/api/v1/clientes?pagina=1&tamanhoPagina=10&filtro=empresa"

# Criar cliente
curl -X POST "http://localhost:5260/api/v1/clientes" \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "Empresa Exemplo LTDA",
    "cnpj": "12.345.678/0001-99",
    "email": "contato@empresa.com",
    "telefone": "(11) 99999-9999",
    "endereco": "Rua Exemplo, 123 - São Paulo/SP"
  }'
```

### Health Check
```bash
curl -X GET "http://localhost:5260/health"
```

## 🚀 Como Executar

### Pré-requisitos
- .NET 8 SDK
- Node.js 18+
- PostgreSQL 13+
- Visual Studio Code ou Visual Studio

### Executando a API

1. **Clone o repositório**
```bash
git clone [repository-url]
cd BoSolution
```

2. **Restaure as dependências**
```bash
dotnet restore
```

3. **Execute a API**
```bash
cd src/Services/BoSolution.CadastroCentral.Api
dotnet run
```

4. **Acesse a documentação**
- Swagger UI: http://localhost:5260/swagger
- Health Check: http://localhost:5260/health

### Executando o Frontend

```bash
cd BoSolution.CrmWeb
npm install
npm run dev
```

## 🔧 Configuração

### appsettings.json (exemplo)
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=bosolution;Username=user;Password=pass"
  },
  "JwtSettings": {
    "SecretKey": "sua-chave-secreta-aqui",
    "Issuer": "BoSolution",
    "Audience": "BoSolution.Users",
    "ExpirationHours": 24
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

## 📊 Patterns e Princípios Implementados

### Architectural Patterns
- **Clean Architecture**: Separação clara de responsabilidades
- **CQRS**: Separação de comandos e consultas
- **Mediator Pattern**: Desacoplamento entre camadas
- **Repository Pattern**: Abstração de acesso a dados

### SOLID Principles
- **S**ingle Responsibility
- **O**pen/Closed
- **L**iskov Substitution
- **I**nterface Segregation
- **D**ependency Inversion

## 🧩 Extensibilidade e Novos Módulos

### Adicionando um Novo Módulo

1. **Crie um novo projeto de API**
```bash
dotnet new webapi -n BoSolution.NovoModulo.Api
```

2. **Adicione referências necessárias**
```bash
dotnet add reference ../../Core/BoSolution.Application
```

3. **Implemente controladores versionados**
```csharp
[ApiController]
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/novomodulo")]
public class NovoModuloController : ControllerBase
{
    // Implementação
}
```

4. **Configure autenticação e autorização**
```csharp
[Authorize(Policy = "SuiteOrPartner")]
public async Task<IActionResult> Action() { ... }
```

### Guidelines para Desenvolvimento

1. **Sempre use versionamento** nas APIs públicas
2. **Implemente logging** adequado em todos os endpoints
3. **Valide dados** tanto no frontend quanto no backend
4. **Use DTOs** para comunicação entre camadas
5. **Mantenha documentação** atualizada no Swagger
6. **Implemente testes** unitários e de integração

## 🔍 Monitoramento e Logging

### Health Checks Implementados
- **API Status**: Verifica se a API está respondendo
- **Database Connection**: Valida conectividade com o banco
- **Dependencies**: Monitora serviços externos

### Logging Structure
```csharp
_logger.LogInformation("Cliente criado com sucesso: {ClienteId}", resultado.Id);
_logger.LogError("Erro ao buscar clientes: {Erro}", resultado.MensagemErro);
```

## 🚦 Roadmap e Próximos Passos

### Fase 1 - Concluída ✅
- [x] Estrutura modular do projeto
- [x] Entidades centrais implementadas
- [x] API CadastroCentral com endpoints versionados
- [x] Esqueleto de autenticação JWT
- [x] Documentação básica

### Fase 2 - Em Desenvolvimento 🚧
- [ ] Implementação completa do Entity Framework
- [ ] Integração com PostgreSQL
- [ ] Testes unitários e de integração
- [ ] Pipeline CI/CD

### Fase 3 - Planejado 📋
- [ ] Módulo de gestão de usuários
- [ ] Módulo de vendas
- [ ] Módulo de relatórios
- [ ] Notificações em tempo real
- [ ] App mobile

### Fase 4 - Futuro 🔮
- [ ] Integração com serviços de terceiros
- [ ] Machine Learning para previsões
- [ ] API Gateway completo
- [ ] Monitoring e observabilidade avançada

## 📞 Suporte e Contribuição

### Como Contribuir
1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Contato
- **Email**: dev@bosolution.com
- **Documentação**: [Link para docs detalhadas]
- **Issues**: [GitHub Issues]

---

**BoSolution** - Sistema CRM Modular e Escalável
© 2024 BoSolution Team. Todos os direitos reservados.