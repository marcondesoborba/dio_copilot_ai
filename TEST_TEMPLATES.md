# Templates de Testes - BoSolution

Este documento contém modelos abrangentes de testes (unitários e de integração) para as funcionalidades implementadas no projeto BoSolution, incluindo exemplos de casos de teste para cada módulo/endpoints disponíveis e instruções claras de como executar os testes.

## Índice

1. [Visão Geral da Estratégia de Testes](#visão-geral-da-estratégia-de-testes)
2. [Configuração do Ambiente de Testes](#configuração-do-ambiente-de-testes)
3. [Testes Backend (.NET)](#testes-backend-net)
4. [Testes Frontend (React)](#testes-frontend-react)
5. [Testes de Integração](#testes-de-integração)
6. [Testes de API](#testes-de-api)
7. [Como Executar os Testes](#como-executar-os-testes)
8. [Estrutura para Futuros Testes](#estrutura-para-futuros-testes)

---

## Visão Geral da Estratégia de Testes

O projeto BoSolution utiliza uma abordagem de testes em múltiplas camadas:

- **Testes Unitários**: Testam componentes individuais de forma isolada
- **Testes de Integração**: Testam a interação entre diferentes módulos
- **Testes de API**: Validam endpoints REST e suas respostas
- **Testes E2E**: Simulam fluxos completos de usuário (futuro)

### Pirâmide de Testes

```
    E2E Tests (Poucos)
   ↗                ↖
Integration Tests    
↗                      ↖
     Unit Tests (Muitos)
```

---

## Configuração do Ambiente de Testes

### Backend (.NET)

1. **Criar projeto de testes**:
```bash
cd src/Core
dotnet new xunit -n BoSolution.Tests
dotnet add BoSolution.Tests reference BoSolution.Domain/BoSolution.Domain.csproj
dotnet add BoSolution.Tests reference BoSolution.Application/BoSolution.Application.csproj
dotnet sln add BoSolution.Tests/BoSolution.Tests.csproj
```

2. **Adicionar pacotes necessários**:
```xml
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.8.0" />
<PackageReference Include="xunit" Version="2.4.2" />
<PackageReference Include="xunit.runner.visualstudio" Version="2.4.5" />
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.0.0" />
<PackageReference Include="Moq" Version="4.20.69" />
<PackageReference Include="FluentAssertions" Version="6.12.0" />
<PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="8.0.0" />
```

### Frontend (React)

1. **Instalar dependências de teste**:
```bash
cd BoSolution.CrmWeb
npm install --save-dev @testing-library/react @testing-library/jest-dom @testing-library/user-event vitest jsdom
```

2. **Configurar Vitest** (`vite.config.ts`):
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
})
```

---

## Testes Backend (.NET)

### Estrutura de Diretórios

```
BoSolution.Tests/
├── Unit/
│   ├── Domain/
│   │   ├── Entities/
│   │   └── ValueObjects/
│   ├── Application/
│   │   ├── Commands/
│   │   └── Queries/
│   └── Services/
├── Integration/
│   ├── Api/
│   ├── Database/
│   └── External/
└── Fixtures/
    ├── TestData/
    └── Mocks/
```

### Templates de Testes Unitários

#### 1. Teste de Entidade do Domínio

```csharp
using BoSolution.Domain.Entities;
using BoSolution.Domain.ValueObjects;
using FluentAssertions;
using Xunit;

namespace BoSolution.Tests.Unit.Domain.Entities
{
    public class UsuarioTests
    {
        [Fact]
        public void CriarUsuario_DeveDefinirPropriedadesCorretamente()
        {
            // Arrange
            var nome = "João Silva";
            var email = "joao@exemplo.com";
            var tipoUsuario = TipoUsuario.PartnerUser;

            // Act
            var usuario = new Usuario(nome, email, tipoUsuario);

            // Assert
            usuario.Nome.Should().Be(nome);
            usuario.Email.Should().Be(email);
            usuario.TipoUsuario.Should().Be(tipoUsuario);
            usuario.Ativo.Should().BeTrue();
            usuario.DataCriacao.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(1));
        }

        [Theory]
        [InlineData("")]
        [InlineData(null)]
        [InlineData("   ")]
        public void CriarUsuario_ComNomeInvalido_DeveLancarExcecao(string nomeInvalido)
        {
            // Arrange
            var email = "joao@exemplo.com";
            var tipoUsuario = TipoUsuario.EndUser;

            // Act & Assert
            var excecao = Assert.Throws<ArgumentException>(
                () => new Usuario(nomeInvalido, email, tipoUsuario));
            
            excecao.Message.Should().Contain("Nome é obrigatório");
        }

        [Fact]
        public void AlterarStatus_DeveAtualizarStatusEDataModificacao()
        {
            // Arrange
            var usuario = CriarUsuarioValido();
            var novoStatus = false;

            // Act
            usuario.AlterarStatus(novoStatus);

            // Assert
            usuario.Ativo.Should().Be(novoStatus);
            usuario.DataModificacao.Should().NotBeNull();
            usuario.DataModificacao.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(1));
        }

        private static Usuario CriarUsuarioValido()
        {
            return new Usuario("João Silva", "joao@exemplo.com", TipoUsuario.EndUser);
        }
    }
}
```

#### 2. Teste de Command Handler (CQRS)

```csharp
using BoSolution.Application.Commands.Usuarios;
using BoSolution.Application.Interfaces;
using BoSolution.Domain.Entities;
using BoSolution.Domain.Repositories;
using FluentAssertions;
using Moq;
using Xunit;

namespace BoSolution.Tests.Unit.Application.Commands
{
    public class CriarUsuarioCommandHandlerTests
    {
        private readonly Mock<IUsuarioRepository> _usuarioRepositoryMock;
        private readonly Mock<IUnitOfWork> _unitOfWorkMock;
        private readonly CriarUsuarioCommandHandler _handler;

        public CriarUsuarioCommandHandlerTests()
        {
            _usuarioRepositoryMock = new Mock<IUsuarioRepository>();
            _unitOfWorkMock = new Mock<IUnitOfWork>();
            _handler = new CriarUsuarioCommandHandler(_usuarioRepositoryMock.Object, _unitOfWorkMock.Object);
        }

        [Fact]
        public async Task Handle_ComDadosValidos_DeveCriarUsuarioComSucesso()
        {
            // Arrange
            var command = new CriarUsuarioCommand
            {
                Nome = "João Silva",
                Email = "joao@exemplo.com",
                TipoUsuario = "EndUser"
            };

            _usuarioRepositoryMock
                .Setup(x => x.ExisteEmailAsync(command.Email))
                .ReturnsAsync(false);

            // Act
            var resultado = await _handler.Handle(command, CancellationToken.None);

            // Assert
            resultado.Should().NotBeNull();
            resultado.Sucesso.Should().BeTrue();
            resultado.Dados.Nome.Should().Be(command.Nome);
            resultado.Dados.Email.Should().Be(command.Email);

            _usuarioRepositoryMock.Verify(x => x.AdicionarAsync(It.IsAny<Usuario>()), Times.Once);
            _unitOfWorkMock.Verify(x => x.SaveChangesAsync(), Times.Once);
        }

        [Fact]
        public async Task Handle_ComEmailJaExistente_DeveRetornarErro()
        {
            // Arrange
            var command = new CriarUsuarioCommand
            {
                Nome = "João Silva",
                Email = "joao@exemplo.com",
                TipoUsuario = "EndUser"
            };

            _usuarioRepositoryMock
                .Setup(x => x.ExisteEmailAsync(command.Email))
                .ReturnsAsync(true);

            // Act
            var resultado = await _handler.Handle(command, CancellationToken.None);

            // Assert
            resultado.Should().NotBeNull();
            resultado.Sucesso.Should().BeFalse();
            resultado.Erros.Should().Contain("Email já está em uso");

            _usuarioRepositoryMock.Verify(x => x.AdicionarAsync(It.IsAny<Usuario>()), Times.Never);
            _unitOfWorkMock.Verify(x => x.SaveChangesAsync(), Times.Never);
        }
    }
}
```

#### 3. Teste de Query Handler

```csharp
using BoSolution.Application.Queries.Usuarios;
using BoSolution.Domain.Entities;
using BoSolution.Domain.Repositories;
using FluentAssertions;
using Moq;
using Xunit;

namespace BoSolution.Tests.Unit.Application.Queries
{
    public class ObterUsuariosQueryHandlerTests
    {
        private readonly Mock<IUsuarioRepository> _usuarioRepositoryMock;
        private readonly ObterUsuariosQueryHandler _handler;

        public ObterUsuariosQueryHandlerTests()
        {
            _usuarioRepositoryMock = new Mock<IUsuarioRepository>();
            _handler = new ObterUsuariosQueryHandler(_usuarioRepositoryMock.Object);
        }

        [Fact]
        public async Task Handle_ComFiltroTipoUsuario_DeveRetornarUsuariosFiltrados()
        {
            // Arrange
            var query = new ObterUsuariosQuery
            {
                TipoUsuario = "EndUser",
                Pagina = 1,
                TamanhoPagina = 10
            };

            var usuariosEsperados = CriarListaUsuarios();
            _usuarioRepositoryMock
                .Setup(x => x.ObterPorFiltroAsync(
                    It.IsAny<string>(), 
                    It.IsAny<TipoUsuario?>(), 
                    It.IsAny<bool?>(),
                    It.IsAny<int>(),
                    It.IsAny<int>()))
                .ReturnsAsync((usuariosEsperados, usuariosEsperados.Count));

            // Act
            var resultado = await _handler.Handle(query, CancellationToken.None);

            // Assert
            resultado.Should().NotBeNull();
            resultado.Usuarios.Should().HaveCount(usuariosEsperados.Count);
            resultado.Total.Should().Be(usuariosEsperados.Count);

            _usuarioRepositoryMock.Verify(x => x.ObterPorFiltroAsync(
                It.IsAny<string>(),
                TipoUsuario.EndUser,
                It.IsAny<bool?>(),
                query.Pagina,
                query.TamanhoPagina), Times.Once);
        }

        private static List<Usuario> CriarListaUsuarios()
        {
            return new List<Usuario>
            {
                new Usuario("João Silva", "joao@exemplo.com", TipoUsuario.EndUser),
                new Usuario("Maria Santos", "maria@exemplo.com", TipoUsuario.PartnerUser),
                new Usuario("Pedro Costa", "pedro@exemplo.com", TipoUsuario.Suite)
            };
        }
    }
}
```

### Templates de Testes de Integração

#### 1. Teste de Repository

```csharp
using BoSolution.Domain.Entities;
using BoSolution.Infrastructure.Data;
using BoSolution.Infrastructure.Repositories;
using FluentAssertions;
using Microsoft.EntityFrameworkCore;
using Xunit;

namespace BoSolution.Tests.Integration.Database
{
    public class UsuarioRepositoryTests : IDisposable
    {
        private readonly ApplicationDbContext _context;
        private readonly UsuarioRepository _repository;

        public UsuarioRepositoryTests()
        {
            var options = new DbContextOptionsBuilder<ApplicationDbContext>()
                .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
                .Options;

            _context = new ApplicationDbContext(options);
            _repository = new UsuarioRepository(_context);
        }

        [Fact]
        public async Task AdicionarAsync_DeveAdicionarUsuarioNoBanco()
        {
            // Arrange
            var usuario = new Usuario("João Silva", "joao@exemplo.com", TipoUsuario.EndUser);

            // Act
            await _repository.AdicionarAsync(usuario);
            await _context.SaveChangesAsync();

            // Assert
            var usuarioSalvo = await _context.Usuarios.FirstOrDefaultAsync(u => u.Email == usuario.Email);
            usuarioSalvo.Should().NotBeNull();
            usuarioSalvo.Nome.Should().Be(usuario.Nome);
            usuarioSalvo.TipoUsuario.Should().Be(usuario.TipoUsuario);
        }

        [Fact]
        public async Task ObterPorFiltroAsync_ComFiltroNome_DeveRetornarUsuariosFiltrados()
        {
            // Arrange
            await SeedDadosAsync();
            var filtroNome = "João";

            // Act
            var (usuarios, total) = await _repository.ObterPorFiltroAsync(
                filtroNome, null, null, 1, 10);

            // Assert
            usuarios.Should().HaveCount(1);
            total.Should().Be(1);
            usuarios.First().Nome.Should().Contain(filtroNome);
        }

        private async Task SeedDadosAsync()
        {
            var usuarios = new List<Usuario>
            {
                new Usuario("João Silva", "joao@exemplo.com", TipoUsuario.EndUser),
                new Usuario("Maria Santos", "maria@exemplo.com", TipoUsuario.PartnerUser),
                new Usuario("Pedro Costa", "pedro@exemplo.com", TipoUsuario.Suite)
            };

            await _context.Usuarios.AddRangeAsync(usuarios);
            await _context.SaveChangesAsync();
        }

        public void Dispose()
        {
            _context.Dispose();
        }
    }
}
```

---

## Testes Frontend (React)

### Estrutura de Diretórios

```
BoSolution.CrmWeb/src/
├── test/
│   ├── setup.ts
│   ├── utils/
│   │   ├── test-utils.tsx
│   │   └── mocks.ts
│   └── __mocks__/
└── components/
    ├── Button/
    │   ├── Button.tsx
    │   └── Button.test.tsx
    ├── UserManagement/
    │   ├── UserManagementPage.tsx
    │   └── UserManagementPage.test.tsx
    └── ...
```

### Setup de Testes

#### `src/test/setup.ts`
```typescript
import '@testing-library/jest-dom'
import { cleanup } from '@testing-library/react'
import { afterEach } from 'vitest'

// Limpa o DOM após cada teste
afterEach(() => {
  cleanup()
})

// Mock de APIs globais
global.fetch = vi.fn()

// Mock do localStorage
Object.defineProperty(window, 'localStorage', {
  value: {
    getItem: vi.fn(),
    setItem: vi.fn(),
    removeItem: vi.fn(),
    clear: vi.fn(),
  },
  writable: true,
})
```

#### `src/test/utils/test-utils.tsx`
```typescript
import React, { ReactElement } from 'react'
import { render, RenderOptions } from '@testing-library/react'
import { BrowserRouter } from 'react-router-dom'

const AllTheProviders = ({ children }: { children: React.ReactNode }) => {
  return (
    <BrowserRouter>
      {children}
    </BrowserRouter>
  )
}

const customRender = (
  ui: ReactElement,
  options?: Omit<RenderOptions, 'wrapper'>,
) => render(ui, { wrapper: AllTheProviders, ...options })

export * from '@testing-library/react'
export { customRender as render }
```

### Templates de Testes de Componentes

#### 1. Teste de Componente Button

```typescript
import { describe, it, expect, vi } from 'vitest'
import { render, screen, fireEvent } from '../test/utils/test-utils'
import { Button } from './Button'

describe('Button Component', () => {
  it('deve renderizar com o texto correto', () => {
    // Arrange
    const texto = 'Clique aqui'

    // Act
    render(<Button>{texto}</Button>)

    // Assert
    const botao = screen.getByRole('button', { name: texto })
    expect(botao).toBeInTheDocument()
  })

  it('deve chamar onClick quando clicado', () => {
    // Arrange
    const handleClick = vi.fn()
    const texto = 'Clique aqui'

    // Act
    render(<Button onClick={handleClick}>{texto}</Button>)
    const botao = screen.getByRole('button', { name: texto })
    fireEvent.click(botao)

    // Assert
    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('deve estar desabilitado quando prop disabled for true', () => {
    // Arrange
    const texto = 'Botão desabilitado'

    // Act
    render(<Button disabled>{texto}</Button>)

    // Assert
    const botao = screen.getByRole('button', { name: texto })
    expect(botao).toBeDisabled()
  })

  it('deve aplicar classe CSS correta para variante outlined', () => {
    // Arrange
    const texto = 'Botão outlined'

    // Act
    render(<Button variant="outlined">{texto}</Button>)

    // Assert
    const botao = screen.getByRole('button', { name: texto })
    expect(botao).toHaveClass('button', 'button--outlined')
  })

  it('deve mostrar loading quando prop loading for true', () => {
    // Arrange
    const texto = 'Carregando...'

    // Act
    render(<Button loading>{texto}</Button>)

    // Assert
    const botao = screen.getByRole('button')
    expect(botao).toBeDisabled()
    expect(botao).toHaveClass('button--loading')
  })
})
```

#### 2. Teste de Componente Input

```typescript
import { describe, it, expect, vi } from 'vitest'
import { render, screen, fireEvent } from '../test/utils/test-utils'
import { Input } from './Input'

describe('Input Component', () => {
  it('deve renderizar com label correto', () => {
    // Arrange
    const label = 'Nome completo'

    // Act
    render(<Input label={label} />)

    // Assert
    const labelElement = screen.getByText(label)
    expect(labelElement).toBeInTheDocument()
  })

  it('deve chamar onChange quando valor for alterado', () => {
    // Arrange
    const handleChange = vi.fn()
    const novoValor = 'Novo texto'

    // Act
    render(<Input onChange={handleChange} />)
    const input = screen.getByRole('textbox')
    fireEvent.change(input, { target: { value: novoValor } })

    // Assert
    expect(handleChange).toHaveBeenCalledTimes(1)
    expect(handleChange).toHaveBeenCalledWith(
      expect.objectContaining({
        target: expect.objectContaining({
          value: novoValor
        })
      })
    )
  })

  it('deve mostrar mensagem de erro quando error for fornecido', () => {
    // Arrange
    const mensagemErro = 'Este campo é obrigatório'

    // Act
    render(<Input error={mensagemErro} />)

    // Assert
    const erro = screen.getByText(mensagemErro)
    expect(erro).toBeInTheDocument()
    expect(erro).toHaveClass('input__error')
  })

  it('deve aplicar classe de erro ao input quando error for fornecido', () => {
    // Arrange
    const mensagemErro = 'Erro de validação'

    // Act
    render(<Input error={mensagemErro} />)

    // Assert
    const input = screen.getByRole('textbox')
    expect(input).toHaveClass('input__field--error')
  })
})
```

#### 3. Teste de Página com Dados Mock

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { render, screen, waitFor, fireEvent } from '../test/utils/test-utils'
import { UserManagementPage } from './UserManagementPage'
import * as userService from '../services/userService'

// Mock do serviço
vi.mock('../services/userService')

const mockUsers = [
  {
    id: '1',
    nome: 'João Silva',
    email: 'joao@exemplo.com',
    tipoUsuario: 'EndUser',
    ativo: true,
  },
  {
    id: '2',
    nome: 'Maria Santos',
    email: 'maria@exemplo.com',
    tipoUsuario: 'PartnerUser',
    ativo: true,
  }
]

describe('UserManagementPage', () => {
  beforeEach(() => {
    vi.resetAllMocks()
  })

  it('deve carregar e exibir lista de usuários', async () => {
    // Arrange
    vi.mocked(userService.fetchUsers).mockResolvedValue({
      users: mockUsers,
      total: mockUsers.length
    })

    // Act
    render(<UserManagementPage />)

    // Assert
    await waitFor(() => {
      expect(screen.getByText('João Silva')).toBeInTheDocument()
      expect(screen.getByText('Maria Santos')).toBeInTheDocument()
    })
  })

  it('deve abrir modal ao clicar em "Novo Usuário"', async () => {
    // Arrange
    vi.mocked(userService.fetchUsers).mockResolvedValue({
      users: [],
      total: 0
    })

    // Act
    render(<UserManagementPage />)
    
    await waitFor(() => {
      const botaoNovo = screen.getByText('Novo Usuário')
      fireEvent.click(botaoNovo)
    })

    // Assert
    await waitFor(() => {
      expect(screen.getByText('Criar Usuário')).toBeInTheDocument()
    })
  })

  it('deve filtrar usuários por nome', async () => {
    // Arrange
    vi.mocked(userService.fetchUsers).mockResolvedValue({
      users: mockUsers,
      total: mockUsers.length
    })

    // Act
    render(<UserManagementPage />)
    
    await waitFor(() => {
      const inputFiltro = screen.getByPlaceholderText('Buscar por nome ou email...')
      fireEvent.change(inputFiltro, { target: { value: 'João' } })
    })

    // Assert
    await waitFor(() => {
      expect(userService.fetchUsers).toHaveBeenCalledWith(
        expect.objectContaining({
          filtro: 'João'
        })
      )
    })
  })
})
```

---

## Testes de API

### Template de Teste de Controller

```csharp
using BoSolution.CadastroCentral.Api.Controllers;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using FluentAssertions;
using System.Net;
using System.Text;
using System.Text.Json;
using Xunit;

namespace BoSolution.Tests.Integration.Api
{
    public class ClientesControllerTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly WebApplicationFactory<Program> _factory;
        private readonly HttpClient _client;

        public ClientesControllerTests(WebApplicationFactory<Program> factory)
        {
            _factory = factory;
            _client = _factory.CreateClient();
        }

        [Fact]
        public async Task GET_ObterClientes_DeveRetornarListaDeClientes()
        {
            // Act
            var response = await _client.GetAsync("/api/v1/clientes");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.OK);
            
            var content = await response.Content.ReadAsStringAsync();
            var clientes = JsonSerializer.Deserialize<ClienteResponse[]>(content);
            
            clientes.Should().NotBeNull();
            clientes.Should().BeOfType<ClienteResponse[]>();
        }

        [Fact]
        public async Task POST_CriarCliente_ComDadosValidos_DeveRetornarCreated()
        {
            // Arrange
            var novoCliente = new
            {
                nome = "Empresa Teste LTDA",
                cnpj = "12.345.678/0001-99",
                email = "contato@empresateste.com",
                telefone = "(11) 99999-9999",
                endereco = "Rua Teste, 123 - São Paulo/SP"
            };

            var json = JsonSerializer.Serialize(novoCliente);
            var content = new StringContent(json, Encoding.UTF8, "application/json");

            // Act
            var response = await _client.PostAsync("/api/v1/clientes", content);

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.Created);
            
            var responseContent = await response.Content.ReadAsStringAsync();
            var clienteCriado = JsonSerializer.Deserialize<ClienteResponse>(responseContent);
            
            clienteCriado.Should().NotBeNull();
            clienteCriado.Nome.Should().Be(novoCliente.nome);
            clienteCriado.Email.Should().Be(novoCliente.email);
        }

        [Fact]
        public async Task POST_CriarCliente_ComDadosInvalidos_DeveRetornarBadRequest()
        {
            // Arrange
            var clienteInvalido = new
            {
                nome = "", // Nome vazio - inválido
                cnpj = "123", // CNPJ inválido
                email = "email-invalido"
            };

            var json = JsonSerializer.Serialize(clienteInvalido);
            var content = new StringContent(json, Encoding.UTF8, "application/json");

            // Act
            var response = await _client.PostAsync("/api/v1/clientes", content);

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
        }

        [Fact]
        public async Task GET_ObterClientePorId_ComIdExistente_DeveRetornarCliente()
        {
            // Arrange
            var clienteId = "cliente-1"; // Assumindo que existe no seed

            // Act
            var response = await _client.GetAsync($"/api/v1/clientes/{clienteId}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.OK);
            
            var content = await response.Content.ReadAsStringAsync();
            var cliente = JsonSerializer.Deserialize<ClienteResponse>(content);
            
            cliente.Should().NotBeNull();
            cliente.Id.Should().Be(clienteId);
        }

        [Fact]
        public async Task GET_ObterClientePorId_ComIdInexistente_DeveRetornarNotFound()
        {
            // Arrange
            var clienteIdInexistente = "cliente-inexistente";

            // Act
            var response = await _client.GetAsync($"/api/v1/clientes/{clienteIdInexistente}");

            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.NotFound);
        }
    }

    public class ClienteResponse
    {
        public string Id { get; set; }
        public string Nome { get; set; }
        public string Email { get; set; }
        public string CNPJ { get; set; }
        public string Telefone { get; set; }
        public string Endereco { get; set; }
    }
}
```

### Teste de Performance de API

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using FluentAssertions;
using System.Diagnostics;
using Xunit;

namespace BoSolution.Tests.Integration.Api
{
    public class PerformanceTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly WebApplicationFactory<Program> _factory;
        private readonly HttpClient _client;

        public PerformanceTests(WebApplicationFactory<Program> factory)
        {
            _factory = factory;
            _client = _factory.CreateClient();
        }

        [Fact]
        public async Task GET_ObterClientes_DeveResponderEm500ms()
        {
            // Arrange
            var stopwatch = Stopwatch.StartNew();

            // Act
            var response = await _client.GetAsync("/api/v1/clientes");

            // Assert
            stopwatch.Stop();
            response.IsSuccessStatusCode.Should().BeTrue();
            stopwatch.ElapsedMilliseconds.Should().BeLessOrEqualTo(500);
        }

        [Fact]
        public async Task GET_Health_DeveResponderEm100ms()
        {
            // Arrange
            var stopwatch = Stopwatch.StartNew();

            // Act
            var response = await _client.GetAsync("/health");

            // Assert
            stopwatch.Stop();
            response.IsSuccessStatusCode.Should().BeTrue();
            stopwatch.ElapsedMilliseconds.Should().BeLessOrEqualTo(100);
        }
    }
}
```

---

## Como Executar os Testes

### Backend (.NET)

1. **Executar todos os testes**:
```bash
cd src/Core/BoSolution.Tests
dotnet test
```

2. **Executar testes específicos**:
```bash
# Por categoria
dotnet test --filter Category=Unit
dotnet test --filter Category=Integration

# Por namespace
dotnet test --filter FullyQualifiedName~BoSolution.Tests.Unit.Domain

# Teste específico
dotnet test --filter FullyQualifiedName=BoSolution.Tests.Unit.Domain.Entities.UsuarioTests.CriarUsuario_DeveDefinirPropriedadesCorretamente
```

3. **Executar com relatório de cobertura**:
```bash
dotnet test --collect:"XPlat Code Coverage"
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:"TestResults/*/coverage.cobertura.xml" -targetdir:"coveragereport" -reporttypes:Html
```

4. **Executar com watch mode** (desenvolvimento):
```bash
dotnet watch test
```

### Frontend (React)

1. **Executar todos os testes**:
```bash
cd BoSolution.CrmWeb
npm test
```

2. **Executar testes específicos**:
```bash
# Por arquivo
npm test Button.test.tsx

# Por padrão
npm test -- --reporter=verbose

# Com cobertura
npm test -- --coverage
```

3. **Executar com watch mode**:
```bash
npm test -- --watch
```

4. **Executar em modo CI**:
```bash
npm test -- --run --coverage
```

### Scripts NPM Recomendados

Adicionar ao `package.json`:

```json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "test:watch": "vitest --watch",
    "test:run": "vitest --run"
  }
}
```

### API Tests via HTTP Client

#### Usando curl:

```bash
# Health check
curl -X GET "http://localhost:5260/health"

# Listar clientes
curl -X GET "http://localhost:5260/api/v1/clientes"

# Criar cliente
curl -X POST "http://localhost:5260/api/v1/clientes" \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "Empresa Teste LTDA",
    "cnpj": "12.345.678/0001-99",
    "email": "contato@empresateste.com",
    "telefone": "(11) 99999-9999",
    "endereco": "Rua Teste, 123 - São Paulo/SP"
  }'
```

#### Usando REST Client (VS Code):

Criar arquivo `tests.http`:

```http
### Health Check
GET http://localhost:5260/health

### Listar Clientes
GET http://localhost:5260/api/v1/clientes

### Criar Cliente
POST http://localhost:5260/api/v1/clientes
Content-Type: application/json

{
  "nome": "Empresa Teste LTDA",
  "cnpj": "12.345.678/0001-99",
  "email": "contato@empresateste.com",
  "telefone": "(11) 99999-9999",
  "endereco": "Rua Teste, 123 - São Paulo/SP"
}

### Obter Cliente por ID
GET http://localhost:5260/api/v1/clientes/cliente-1
```

---

## Estrutura para Futuros Testes

### Convenções de Nomenclatura

#### Backend (.NET)
- **Testes Unitários**: `[ClasseTeste]Tests.cs`
- **Métodos de teste**: `[Método]_[Cenário]_[ResultadoEsperado]`
- **Exemplo**: `CriarUsuario_ComDadosValidos_DeveCriarUsuarioComSucesso`

#### Frontend (React)
- **Arquivos de teste**: `[ComponenteOuFuncao].test.tsx`
- **Describes**: `[Nome do Componente/Função] Component/Function`
- **Tests**: `deve [comportamento esperado]`

### Organização por Módulos

Conforme novos módulos forem adicionados, seguir a estrutura:

```
Tests/
├── Unit/
│   ├── Vendas/
│   ├── Relatorios/
│   ├── Notificacoes/
│   └── ...
├── Integration/
│   ├── Vendas/
│   ├── Relatorios/
│   └── ...
└── E2E/
    ├── FluxoVendas/
    ├── FluxoRelatorios/
    └── ...
```

### Template para Novos Módulos

#### 1. Criar Estrutura de Testes

```bash
# Backend
mkdir -p src/Tests/Unit/[NovoModulo]
mkdir -p src/Tests/Integration/[NovoModulo]

# Frontend  
mkdir -p src/components/[NovoModulo]/__tests__
```

#### 2. Exemplo de Teste Base

```csharp
// Backend - Teste base para novo módulo
namespace BoSolution.Tests.Unit.[NovoModulo]
{
    public class [NovaClasse]Tests
    {
        [Fact]
        public void [Metodo]_[Cenario]_[Resultado]()
        {
            // Arrange
            
            // Act
            
            // Assert
        }
    }
}
```

```typescript
// Frontend - Teste base para novo componente
import { describe, it, expect } from 'vitest'
import { render, screen } from '../../../test/utils/test-utils'
import { [NovoComponente] } from './[NovoComponente]'

describe('[NovoComponente] Component', () => {
  it('deve renderizar corretamente', () => {
    // Arrange
    
    // Act
    render(<[NovoComponente] />)
    
    // Assert
    expect(screen.getByText('...')).toBeInTheDocument()
  })
})
```

### Configuração de CI/CD

#### GitHub Actions - `.github/workflows/tests.yml`:

```yaml
name: Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 8.0.x
        
    - name: Restore dependencies
      run: dotnet restore
      
    - name: Build
      run: dotnet build --no-restore
      
    - name: Test
      run: dotnet test --no-build --verbosity normal --collect:"XPlat Code Coverage"
      
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3

  frontend-tests:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: 20
        cache: 'npm'
        cache-dependency-path: 'BoSolution.CrmWeb/package-lock.json'
        
    - name: Install dependencies
      run: cd BoSolution.CrmWeb && npm ci
      
    - name: Run tests
      run: cd BoSolution.CrmWeb && npm run test:coverage
      
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
```

### Métricas de Qualidade

#### Cobertura de Código
- **Meta mínima**: 80% para código novo
- **Meta ideal**: 90% para módulos críticos
- **Exclusões**: Arquivos de configuração, migrations, DTOs simples

#### Configuração de Cobertura (.NET):

```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <CoverletOutputFormat>cobertura</CoverletOutputFormat>
    <CoverletOutput>./TestResults/</CoverletOutput>
    <ExcludeByFile>**/Migrations/**/*;**/Program.cs</ExcludeByFile>
    <ExcludeByAttribute>Obsolete,GeneratedCodeAttribute,CompilerGeneratedAttribute</ExcludeByAttribute>
  </PropertyGroup>
</Project>
```

#### Configuração de Cobertura (Vitest):

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    coverage: {
      provider: 'c8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/test/',
        '**/*.d.ts',
        '**/*.config.*',
        '**/index.ts',
      ],
      thresholds: {
        global: {
          branches: 80,
          functions: 80,
          lines: 80,
          statements: 80
        }
      }
    }
  }
})
```

### Manutenção de Testes

#### Checklist Mensal
- [ ] Revisar testes que estão falhando frequentemente
- [ ] Atualizar dados mock conforme mudanças na API
- [ ] Verificar cobertura de código e identificar lacunas
- [ ] Refatorar testes duplicados ou obsoletos
- [ ] Documentar novos padrões de teste identificados

#### Processo para Novos Recursos
1. **Antes de implementar**: Escrever testes que falhem (TDD)
2. **Durante implementação**: Manter testes passando
3. **Após implementação**: Verificar cobertura e adicionar testes de edge cases
4. **Code Review**: Verificar qualidade e completude dos testes
5. **Documentação**: Atualizar este documento se necessário

Este documento deve ser atualizado sempre que novos padrões de teste forem estabelecidos ou quando novos módulos forem adicionados ao projeto BoSolution.