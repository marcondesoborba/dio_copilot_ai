# BoSolution - Multi-Level Hierarchy Migration Examples

## SQL Migration Scripts

### 1. Update User Types

```sql
-- Update existing user types to new hierarchy
UPDATE Users 
SET UserType = 'Suite' 
WHERE UserType = 'UserSystem';

UPDATE Users 
SET UserType = 'PartnerUser' 
WHERE UserType = 'UserOperator';

UPDATE Users 
SET UserType = 'EndUser' 
WHERE UserType = 'UserClient';

-- Update column names for EndUsers
ALTER TABLE Users 
ADD COLUMN PartnerUserId VARCHAR(50),
ADD COLUMN EndCompanyId VARCHAR(50);

-- Migrate data from old columns
UPDATE Users 
SET PartnerUserId = OperatorId,
    EndCompanyId = CompanyId
WHERE UserType = 'EndUser';

-- Update column names for PartnerUsers  
ALTER TABLE Users 
ADD COLUMN PartnerCompanyId VARCHAR(50);

UPDATE Users 
SET PartnerCompanyId = CompanyId
WHERE UserType = 'PartnerUser';

-- Drop old columns (after data verification)
-- ALTER TABLE Users DROP COLUMN OperatorId;
-- ALTER TABLE Users DROP COLUMN CompanyId; -- Only for EndUsers, keep for backward compatibility initially
```

### 2. Update Company Types

```sql
-- Update company types
UPDATE Companies 
SET CompanyType = 'partner' 
WHERE CompanyType = 'operator';

UPDATE Companies 
SET CompanyType = 'end' 
WHERE CompanyType = 'client';

-- Update column names
ALTER TABLE Companies 
ADD COLUMN PartnerUserIds TEXT, -- JSON array or comma-separated
ADD COLUMN ParentPartnerCompanyId VARCHAR(50);

-- Migrate data
UPDATE Companies 
SET PartnerUserIds = OperatorIds,
    ParentPartnerCompanyId = ParentCompanyId;

-- Drop old columns (after verification)
-- ALTER TABLE Companies DROP COLUMN OperatorIds;
-- ALTER TABLE Companies DROP COLUMN ParentCompanyId;
```

### 3. Update Permission Tables

```sql
-- Update permission types
UPDATE UserPermissions 
SET PermissionType = 'SuitePermission' 
WHERE PermissionType = 'SystemPermission';

UPDATE UserPermissions 
SET PermissionType = 'PartnerPermission' 
WHERE PermissionType = 'OperatorPermission';

-- Update specific permission names
UPDATE UserPermissions 
SET PermissionName = 'manage_partner_companies' 
WHERE PermissionName = 'manage_companies' AND PermissionType = 'SuitePermission';

UPDATE UserPermissions 
SET PermissionName = 'manage_end_companies' 
WHERE PermissionName = 'manage_companies' AND PermissionType = 'SuitePermission';

UPDATE UserPermissions 
SET PermissionName = 'manage_end_users' 
WHERE PermissionName = 'manage_clients' AND PermissionType = 'PartnerPermission';
```

## API Controller Examples

### UserController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;

    public UsersController(IUserService userService)
    {
        _userService = userService;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<UserDto>>> GetUsers(
        [FromQuery] UserType? userType = null,
        [FromQuery] bool? isActive = null,
        [FromQuery] string? searchTerm = null)
    {
        var users = await _userService.GetUsersAsync(userType, isActive, searchTerm);
        return Ok(users);
    }

    [HttpGet("suite")]
    [Authorize(Policy = "SuiteOnly")]
    public async Task<ActionResult<IEnumerable<SuiteUserDto>>> GetSuiteUsers()
    {
        var users = await _userService.GetSuiteUsersAsync();
        return Ok(users);
    }

    [HttpGet("partner")]
    [Authorize(Policy = "SuiteOrPartner")]
    public async Task<ActionResult<IEnumerable<PartnerUserDto>>> GetPartnerUsers(
        [FromQuery] string? partnerCompanyId = null)
    {
        var users = await _userService.GetPartnerUsersAsync(partnerCompanyId);
        return Ok(users);
    }

    [HttpGet("end")]
    [Authorize(Policy = "SuiteOrPartner")]
    public async Task<ActionResult<IEnumerable<EndUserDto>>> GetEndUsers(
        [FromQuery] string? endCompanyId = null,
        [FromQuery] string? partnerUserId = null)
    {
        var users = await _userService.GetEndUsersAsync(endCompanyId, partnerUserId);
        return Ok(users);
    }

    [HttpPost]
    [Authorize(Policy = "ManageUsers")]
    public async Task<ActionResult<UserDto>> CreateUser([FromBody] CreateUserRequest request)
    {
        var user = await _userService.CreateUserAsync(request);
        return CreatedAtAction(nameof(GetUser), new { id = user.Id }, user);
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<UserDto>> GetUser(string id)
    {
        var user = await _userService.GetUserByIdAsync(id);
        if (user == null)
            return NotFound();
        
        return Ok(user);
    }
}
```

### CompanyController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
public class CompaniesController : ControllerBase
{
    private readonly ICompanyService _companyService;

    public CompaniesController(ICompanyService companyService)
    {
        _companyService = companyService;
    }

    [HttpGet("partner")]
    [Authorize(Policy = "SuiteOnly")]
    public async Task<ActionResult<IEnumerable<PartnerCompanyDto>>> GetPartnerCompanies()
    {
        var companies = await _companyService.GetPartnerCompaniesAsync();
        return Ok(companies);
    }

    [HttpGet("end")]
    [Authorize(Policy = "SuiteOrPartner")]
    public async Task<ActionResult<IEnumerable<EndCompanyDto>>> GetEndCompanies(
        [FromQuery] string? partnerCompanyId = null)
    {
        var companies = await _companyService.GetEndCompaniesAsync(partnerCompanyId);
        return Ok(companies);
    }

    [HttpGet("{id}/partner-users")]
    public async Task<ActionResult<IEnumerable<PartnerUserDto>>> GetCompanyPartnerUsers(string id)
    {
        var users = await _companyService.GetPartnerUsersAsync(id);
        return Ok(users);
    }

    [HttpPost]
    [Authorize(Policy = "ManageCompanies")]
    public async Task<ActionResult<CompanyDto>> CreateCompany([FromBody] CreateCompanyRequest request)
    {
        var company = await _companyService.CreateCompanyAsync(request);
        return CreatedAtAction(nameof(GetCompany), new { id = company.Id }, company);
    }
}
```

## Entity Framework Models

### User.cs

```csharp
public enum UserType
{
    Suite,
    PartnerUser, 
    EndUser
}

public abstract class User
{
    public string Id { get; set; } = Guid.NewGuid().ToString();
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public UserType UserType { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}

public class SuiteUser : User
{
    public SuiteUser() { UserType = UserType.Suite; }
    public List<SuitePermission> Permissions { get; set; } = new();
    public DateTime? LastLogin { get; set; }
}

public class PartnerUser : User
{
    public PartnerUser() { UserType = UserType.PartnerUser; }
    public string? PartnerCompanyId { get; set; }
    public PartnerCompany? PartnerCompany { get; set; }
    public string? Department { get; set; }
    public List<PartnerPermission> Permissions { get; set; } = new();
    public DateTime? LastLogin { get; set; }
    
    // Navigation properties
    public List<EndUser> ManagedEndUsers { get; set; } = new();
}

public class EndUser : User
{
    public EndUser() { UserType = UserType.EndUser; }
    public string? PartnerUserId { get; set; }
    public PartnerUser? PartnerUser { get; set; }
    public string? ClientCode { get; set; }
    public string? EndCompanyId { get; set; }
    public EndCompany? EndCompany { get; set; }
    public DateTime? LastAccess { get; set; }
}
```

### Company.cs

```csharp
public enum CompanyType
{
    Partner,
    End
}

public class Company
{
    public string Id { get; set; } = Guid.NewGuid().ToString();
    public string Name { get; set; } = string.Empty;
    public string CNPJ { get; set; } = string.Empty;
    public string? Email { get; set; }
    public string? Phone { get; set; }
    public string? Address { get; set; }
    public string? City { get; set; }
    public string? State { get; set; }
    public string? ZipCode { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
    public CompanyType CompanyType { get; set; }
}

public class PartnerCompany : Company
{
    public PartnerCompany() { CompanyType = CompanyType.Partner; }
    
    // Navigation properties
    public List<PartnerUser> PartnerUsers { get; set; } = new();
    public List<EndCompany> EndCompanies { get; set; } = new();
}

public class EndCompany : Company
{
    public EndCompany() { CompanyType = CompanyType.End; }
    public string? ParentPartnerCompanyId { get; set; }
    public PartnerCompany? ParentPartnerCompany { get; set; }
    
    // Navigation properties
    public List<EndUser> EndUsers { get; set; } = new();
}
```

## Permission Enums

```csharp
public enum SuitePermission
{
    ManageUsers,
    ManageSystem, 
    ViewReports,
    ManageSettings,
    ManagePartnerCompanies,
    ManageEndCompanies
}

public enum PartnerPermission
{
    ManageEndUsers,
    ManageEndCompanies,
    CreateSales,
    ViewReports,
    ManageInteractions,
    ManageMaintenance
}
```

## DbContext Configuration

```csharp
public class BoSolutionDbContext : DbContext
{
    public DbSet<SuiteUser> SuiteUsers { get; set; }
    public DbSet<PartnerUser> PartnerUsers { get; set; }
    public DbSet<EndUser> EndUsers { get; set; }
    public DbSet<PartnerCompany> PartnerCompanies { get; set; }
    public DbSet<EndCompany> EndCompanies { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // User hierarchy configuration
        modelBuilder.Entity<User>()
            .HasDiscriminator<UserType>("UserType")
            .HasValue<SuiteUser>(UserType.Suite)
            .HasValue<PartnerUser>(UserType.PartnerUser)
            .HasValue<EndUser>(UserType.EndUser);

        // Company hierarchy configuration  
        modelBuilder.Entity<Company>()
            .HasDiscriminator<CompanyType>("CompanyType")
            .HasValue<PartnerCompany>(CompanyType.Partner)
            .HasValue<EndCompany>(CompanyType.End);

        // Relationships
        modelBuilder.Entity<PartnerUser>()
            .HasOne(pu => pu.PartnerCompany)
            .WithMany(pc => pc.PartnerUsers)
            .HasForeignKey(pu => pu.PartnerCompanyId);

        modelBuilder.Entity<EndUser>()
            .HasOne(eu => eu.PartnerUser)
            .WithMany(pu => pu.ManagedEndUsers)
            .HasForeignKey(eu => eu.PartnerUserId);

        modelBuilder.Entity<EndUser>()
            .HasOne(eu => eu.EndCompany)
            .WithMany(ec => ec.EndUsers)
            .HasForeignKey(eu => eu.EndCompanyId);

        modelBuilder.Entity<EndCompany>()
            .HasOne(ec => ec.ParentPartnerCompany)
            .WithMany(pc => pc.EndCompanies)
            .HasForeignKey(ec => ec.ParentPartnerCompanyId);
    }
}
```