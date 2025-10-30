# BoSolution - Naming Conventions and Access Levels

## Overview

The BoSolution system implements a multi-level hierarchy with clearly defined roles, responsibilities, and access restrictions.

## Hierarchy Structure

```
Suite (CoreSystem)
├── PartnerCompany (Direct clients of Suite)
│   ├── PartnerUser (Users of PartnerCompany)
│   └── EndCompany (Sub-clients of PartnerCompany)
│       └── EndUser (Users of EndCompany)
```

## User Types and Roles

### 1. Suite (formerly UserSystem)
**Description**: Central platform administrators who manage the entire BoSolution ecosystem.

**Responsibilities**:
- Manage all PartnerCompanies and EndCompanies
- Create and manage PartnerUsers and EndUsers
- System-wide configuration and settings
- Global reporting and analytics
- Platform security and compliance

**Access Level**: Full system access
- View/manage all companies (Partner and End)
- View/manage all users (Suite, Partner, End)
- Access all reports and analytics
- Modify system settings
- Manage permissions and roles

### 2. PartnerUser (formerly UserOperator)
**Description**: Users who work for PartnerCompanies and manage EndCompanies and EndUsers.

**Responsibilities**:
- Manage EndCompanies assigned to their PartnerCompany
- Create and manage EndUsers within their scope
- Provide services to EndCompanies
- Generate reports for their business area
- Maintain equipment and handle maintenance

**Access Level**: Restricted to their PartnerCompany scope
- View/manage only EndCompanies linked to their PartnerCompany
- View/manage only EndUsers within their assigned EndCompanies
- Access reports related to their PartnerCompany and EndCompanies
- Manage interactions and sales within their scope
- Cannot access other PartnerCompanies' data

### 3. EndUser (formerly UserClient)
**Description**: End customers who work for EndCompanies and consume services provided by PartnerUsers.

**Responsibilities**:
- Access services provided by their assigned PartnerCompany
- Submit service requests and maintenance tickets
- View their company's interaction history
- Monitor equipment status and maintenance schedules
- Access reports related to their company

**Access Level**: Most restricted - own company only
- View only their own EndCompany data
- Access services and resources provided by their PartnerUser
- View their interaction history and service requests
- Cannot manage other users or companies
- Read-only access to most system features

## Company Types

### PartnerCompany
**Description**: Direct clients of the Suite platform. These companies provide services to EndCompanies.

**Characteristics**:
- Have PartnerUsers as employees/operators
- Manage multiple EndCompanies as sub-clients
- Provide maintenance, equipment, and other services
- Have direct relationship with Suite administrators

### EndCompany  
**Description**: Sub-clients of PartnerCompanies. These are the final customers who consume services.

**Characteristics**:
- Have EndUsers as employees
- Are managed by a specific PartnerCompany
- Consume services provided by PartnerUsers
- Are the final beneficiaries in the service chain

## Permission Matrix

| Action | Suite | PartnerUser | EndUser |
|--------|--------|-------------|----------|
| Manage Suite Users | ✅ | ❌ | ❌ |
| Manage PartnerCompanies | ✅ | ❌ | ❌ |
| Manage PartnerUsers | ✅ | ❌ | ❌ |
| Manage own PartnerCompany | ✅ | ✅ (limited) | ❌ |
| Manage EndCompanies | ✅ (all) | ✅ (assigned) | ❌ |
| Manage EndUsers | ✅ (all) | ✅ (assigned) | ❌ |
| View all reports | ✅ | ❌ | ❌ |
| View PartnerCompany reports | ✅ | ✅ (own) | ❌ |
| View EndCompany reports | ✅ | ✅ (assigned) | ✅ (own) |
| Manage equipment | ✅ | ✅ | ❌ |
| Request maintenance | ✅ | ✅ | ✅ |
| System configuration | ✅ | ❌ | ❌ |

## Naming Conventions

### Database Tables
- `Users` - Main user table with discriminator
- `SuiteUsers` - Specific Suite user data
- `PartnerUsers` - Specific PartnerUser data  
- `EndUsers` - Specific EndUser data
- `Companies` - Main company table with discriminator
- `PartnerCompanies` - Specific PartnerCompany data
- `EndCompanies` - Specific EndCompany data

### API Endpoints
```
# User Management
GET /api/users/suite
GET /api/users/partner
GET /api/users/end
POST /api/users/{type}

# Company Management  
GET /api/companies/partner
GET /api/companies/end
GET /api/companies/{id}/partner-users
GET /api/companies/{id}/end-users

# Hierarchy Navigation
GET /api/partner-companies/{id}/end-companies
GET /api/partner-users/{id}/end-users
```

### UI Components
- `SuiteUserManagement`
- `PartnerUserManagement` 
- `EndUserManagement`
- `PartnerCompanyManagement`
- `EndCompanyManagement`

### CSS Classes
- `.suite-user`
- `.partner-user`
- `.end-user`
- `.partner-company`
- `.end-company`

## Access Control Implementation

### Authorization Policies

```csharp
services.AddAuthorization(options =>
{
    options.AddPolicy("SuiteOnly", policy => 
        policy.RequireClaim("UserType", "Suite"));
    
    options.AddPolicy("SuiteOrPartner", policy => 
        policy.RequireClaim("UserType", "Suite", "PartnerUser"));
    
    options.AddPolicy("ManagePartnerCompanies", policy => 
        policy.RequireClaim("Permission", "manage_partner_companies"));
    
    options.AddPolicy("ManageEndCompanies", policy => 
        policy.RequireClaim("Permission", "manage_end_companies", "manage_partner_companies"));
});
```

### Data Filtering Examples

```csharp
// Suite users see everything
if (currentUser.UserType == UserType.Suite)
{
    return await _context.EndCompanies.ToListAsync();
}

// PartnerUsers see only their assigned EndCompanies
if (currentUser.UserType == UserType.PartnerUser)
{
    var partnerCompanyId = ((PartnerUser)currentUser).PartnerCompanyId;
    return await _context.EndCompanies
        .Where(ec => ec.ParentPartnerCompanyId == partnerCompanyId)
        .ToListAsync();
}

// EndUsers see only their own company
if (currentUser.UserType == UserType.EndUser)
{
    var endCompanyId = ((EndUser)currentUser).EndCompanyId;
    return await _context.EndCompanies
        .Where(ec => ec.Id == endCompanyId)
        .ToListAsync();
}
```

## Migration Strategy

### Phase 1: Database Schema
1. Update user type enums
2. Add new columns for relationships
3. Migrate existing data
4. Update foreign key constraints

### Phase 2: Backend APIs
1. Update controller methods
2. Implement new permission policies
3. Update service layer logic
4. Add data filtering

### Phase 3: Frontend Components
1. Update UI components to use new terminology
2. Modify navigation and routing
3. Update permission checks
4. Test user workflows

### Phase 4: Testing and Validation
1. Test all user type scenarios
2. Validate permission restrictions
3. Verify data isolation
4. Performance testing

## Security Considerations

### Data Isolation
- PartnerUsers cannot access other PartnerCompanies' data
- EndUsers can only access their own company data
- All queries must include proper filtering

### Permission Validation
- Server-side permission checks on all endpoints
- Client-side permission checks for UI elements
- Audit logging for sensitive operations

### Authentication Flow
1. User logs in with credentials
2. System identifies user type and company associations
3. JWT token includes user type and company IDs
4. All API calls validate permissions against token claims

## Usage Examples

### Creating an EndUser
```typescript
// Suite user creating EndUser
const endUser = {
  name: "John Doe",
  email: "john@endcompany.com",
  userType: "EndUser",
  endCompanyId: "end-company-123",
  partnerUserId: "partner-user-456" // Optional: assign specific PartnerUser
};

// PartnerUser creating EndUser (automatically assigned to their company)
const endUser = {
  name: "Jane Smith", 
  email: "jane@endcompany.com",
  userType: "EndUser",
  endCompanyId: "end-company-789"
  // partnerUserId automatically set to current user
};
```

### Querying Data by User Type
```typescript
// Get companies based on current user type
const getAvailableCompanies = async (currentUser: User) => {
  if (currentUser.userType === 'Suite') {
    return await api.get('/companies'); // All companies
  } else if (currentUser.userType === 'PartnerUser') {
    return await api.get(`/companies/partner/${currentUser.partnerCompanyId}/end-companies`);
  } else {
    return []; // EndUsers don't manage companies
  }
};
```

This documentation serves as the foundation for implementing and maintaining the multi-level hierarchy in the BoSolution platform.