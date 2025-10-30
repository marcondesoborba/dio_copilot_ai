# BoSolution - Diagrama de Arquitetura

## Estrutura de Projeto Implementada

```
BoSolution/
├── .git/                               # Controle de versão Git
├── .gitignore                          # Arquivos ignorados pelo Git
│
├── BoSolution.sln                      # Arquivo de solução principal
│
├── src/                                # Código fonte principal
│   ├── Core/                           # Camada central da arquitetura
│   │   ├── BoSolution.Shared/          # 📦 Biblioteca compartilhada
│   │   │   ├── Constants/              # Constantes globais
│   │   │   │   └── ApiVersions.cs      # Versionamento de APIs
│   │   │   ├── Extensions/             # Métodos de extensão
│   │   │   └── Enums.cs               # Enumerações do sistema
│   │   │
│   │   ├── BoSolution.Domain/          # 🏛️ Entidades e regras de negócio
│   │   │   ├── Common/                 # Classes base comuns
│   │   │   │   └── BaseEntity.cs       # Entidade base para todas
│   │   │   └── Entities/               # Entidades do domínio
│   │   │       ├── Usuario.cs          # Usuário multi-nível
│   │   │       ├── Cliente.cs          # ClienteRaiz e SubCliente
│   │   │       ├── Modulo.cs           # Módulos e permissões
│   │   │       └── RegistroLogin.cs    # Auditoria de login
│   │   │
│   │   ├── BoSolution.Application/     # 🎯 Camada de aplicação (CQRS)
│   │   │   └── Features/               # Funcionalidades organizadas
│   │   │       └── Clientes/           # Gestão de clientes
│   │   │           ├── Commands/       # Comandos (Write)
│   │   │           │   └── CriarClienteRaizCommand.cs
│   │   │           └── Queries/        # Consultas (Read)
│   │   │               └── BuscarClientesRaizQuery.cs
│   │   │
│   │   └── BoSolution.Infrastructure/  # 🔧 Acesso a dados e serviços
│   │       └── Class1.cs               # (A ser implementado)
│   │
│   └── Services/                       # 🌐 Microserviços
│       ├── BoSolution.CadastroCentral.Api/ # API de cadastros centrais
│       │   ├── Controllers/            # Controladores da API
│       │   │   └── V1/                 # Versão 1 da API
│       │   │       └── ClientesController.cs # Endpoints de clientes
│       │   ├── Program.cs              # Configuração da aplicação
│       │   ├── appsettings.json        # Configurações
│       │   └── BoSolution.CadastroCentral.Api.csproj
│       │
│       └── BoSolution.Auth/            # 🔐 Serviço de autenticação
│           ├── Models/                 # Modelos de autenticação
│           │   └── AuthModels.cs       # DTOs e records
│           ├── Services/               # Serviços de autenticação
│           │   └── AuthenticationService.cs # JWT e login
│           └── BoSolution.Auth.csproj
│
├── BoSolution.CrmWeb/                  # 🖥️ Frontend React (existente)
│   ├── src/                            # Código fonte React
│   ├── package.json                    # Dependências Node.js
│   ├── vite.config.ts                  # Configuração Vite
│   └── tsconfig.json                   # Configuração TypeScript
│
├── tests/                              # 🧪 Testes (placeholder)
├── docs/                               # 📚 Documentação
│   ├── naming-conventions.md           # Convenções de nomenclatura
│   └── migration-examples.md           # Exemplos de migração
│
├── Copilot/                           # 🤖 Recursos do Copilot
│   └── desenvCopilot.txt              # Desenvolvimento assistido
│
├── README.md                          # Documentação original
└── README_NEW.md                      # Nova documentação detalhada
```

## Fluxo de Dependências

```mermaid
graph TD
    subgraph "External Dependencies"
        REACT[React Frontend]
        CLIENT[Client Applications]
    end

    subgraph "API Layer"
        CADASTRO_API[CadastroCentral.Api]
        AUTH_API[Auth Service]
    end

    subgraph "Application Layer"
        APPLICATION[BoSolution.Application]
    end

    subgraph "Core Layer"
        DOMAIN[BoSolution.Domain]
        SHARED[BoSolution.Shared]
    end

    subgraph "Infrastructure Layer"
        INFRASTRUCTURE[BoSolution.Infrastructure]
    end

    subgraph "Data Layer"
        DATABASE[(Database)]
        CACHE[(Cache)]
    end

    REACT --> CADASTRO_API
    CLIENT --> AUTH_API
    
    CADASTRO_API --> APPLICATION
    AUTH_API --> APPLICATION
    
    APPLICATION --> DOMAIN
    APPLICATION --> INFRASTRUCTURE
    
    DOMAIN --> SHARED
    
    INFRASTRUCTURE --> DATABASE
    INFRASTRUCTURE --> CACHE
```

## Arquitetura Clean Architecture

```mermaid
graph TB
    subgraph "External"
        UI[UI Layer]
        DB[Database]
        EXT[External Services]
    end

    subgraph "Infrastructure"
        INFRA[Infrastructure Layer<br/>- Data Access<br/>- External Services<br/>- Cross-cutting Concerns]
    end

    subgraph "Application"
        APP[Application Layer<br/>- Use Cases<br/>- CQRS Handlers<br/>- Business Logic Orchestration]
    end

    subgraph "Domain"
        DOMAIN[Domain Layer<br/>- Entities<br/>- Business Rules<br/>- Domain Services]
    end

    subgraph "Shared"
        SHARED[Shared Kernel<br/>- Common Types<br/>- Constants<br/>- Extensions]
    end

    UI --> INFRA
    INFRA --> APP
    APP --> DOMAIN
    DOMAIN --> SHARED
    INFRA --> DB
    INFRA --> EXT
```

## Padrões Implementados

### 1. CQRS (Command Query Responsibility Segregation)
```
Commands (Write Operations)
├── CriarClienteRaizCommand
├── AtualizarClienteCommand
└── ExcluirClienteCommand

Queries (Read Operations)
├── BuscarClientesRaizQuery
├── BuscarClientePorIdQuery
└── BuscarClientesPorFiltroQuery
```

### 2. Mediator Pattern
```
Controller -> IMediator -> Handler -> Domain/Infrastructure
```

### 3. Repository Pattern (Futuro)
```
Application Layer -> IRepository Interface -> Repository Implementation
```

### 4. API Versioning
```
/api/v1/clientes  -> Version 1.0
/api/v2/clientes  -> Version 2.0 (futuro)
```

## Entidades e Relacionamentos

```mermaid
erDiagram
    Usuario {
        Guid Id PK
        string Nome
        string Email
        TipoUsuario TipoUsuario
        Guid EmpresaParceiraId FK
        Guid EmpresaClienteId FK
        DateTime CriadoEm
        DateTime AtualizadoEm
        bool Ativo
    }

    ClienteRaiz {
        Guid Id PK
        string Nome
        string CNPJ
        string Email
        string Telefone
        string Endereco
        TipoEmpresa TipoEmpresa
        DateTime CriadoEm
        bool Ativo
    }

    SubCliente {
        Guid Id PK
        string Nome
        string CNPJ
        string Email
        string Telefone
        string Endereco
        Guid ClienteRaizId FK
        DateTime CriadoEm
        bool Ativo
    }

    Modulo {
        Guid Id PK
        string Nome
        string Descricao
        string Codigo
        string Versao
        bool Obrigatorio
        DateTime CriadoEm
        bool Ativo
    }

    PermissaoModulo {
        Guid Id PK
        Guid ModuloId FK
        Guid UsuarioId FK
        string NomePermissao
        bool PodeLer
        bool PodeEscrever
        bool PodeExcluir
        bool PodeAdministrar
        DateTime DataConcessao
        DateTime DataExpiracao
    }

    RegistroLogin {
        Guid Id PK
        Guid UsuarioId FK
        string EmailTentativa
        StatusLogin Status
        string EnderecoIP
        string UserAgent
        DateTime DataTentativa
        string MotivoFalha
        string TokenSessao
    }

    ClienteRaiz ||--o{ SubCliente : "gerencia"
    Usuario ||--o{ PermissaoModulo : "possui"
    Modulo ||--o{ PermissaoModulo : "define"
    Usuario ||--o{ RegistroLogin : "registra"
```

## Tecnologias por Camada

### 🖥️ Presentation Layer
- **React 18**: Interface de usuário
- **TypeScript**: Tipagem estática
- **Vite**: Build tool e dev server

### 🌐 API Layer
- **ASP.NET Core 8**: Framework web
- **Swagger/OpenAPI**: Documentação de API
- **JWT Bearer**: Autenticação

### 🎯 Application Layer
- **MediatR**: Implementação do padrão Mediator
- **FluentValidation**: Validação de dados (futuro)

### 🏛️ Domain Layer
- **.NET 8**: Runtime e biblioteca base
- **C# 12**: Linguagem com records e features modernas

### 🔧 Infrastructure Layer
- **Entity Framework Core**: ORM (futuro)
- **PostgreSQL**: Banco de dados (futuro)
- **Redis**: Cache (futuro)

### 📦 Cross-cutting
- **Microsoft.Extensions.Logging**: Logging
- **Microsoft.Extensions.DependencyInjection**: IoC Container

## Próximos Passos na Arquitetura

### Fase 2: Infrastructure
1. **Entity Framework Setup**
   - DbContext configuration
   - Migrations
   - Repository implementations

2. **Database Integration**
   - PostgreSQL connection
   - Seed data
   - Connection resilience

### Fase 3: Advanced Features
1. **Message Bus**
   - Event-driven communication
   - Domain events
   - Integration events

2. **Caching Strategy**
   - Redis integration
   - Distributed caching
   - Cache invalidation

### Fase 4: DevOps
1. **Application Deployment**
   - Azure deployment configuration
   - Environment configs

2. **Observability**
   - Health checks
   - Metrics collection
   - Distributed tracing

Este diagrama representa o estado atual da implementação modular do BoSolution, mostrando uma arquitetura limpa e escalável pronta para expansão futura.