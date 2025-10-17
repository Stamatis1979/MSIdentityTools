# MSIdentityTools Copilot Instructions

## Project Overview
MSIdentityTools is a PowerShell module providing advanced Microsoft Identity administration tools that extend beyond MS Graph PowerShell SDK capabilities. It contains 50+ cmdlets for complex Azure AD/Entra ID scenarios including token analysis, consent management, user reporting, and ADFS integration.

## Architecture & Structure

### Core Components
- **`src/`** - Individual PowerShell function files (one function per file)
- **`src/internal/`** - Helper functions (e.g., `Test-MgCommandPrerequisites.ps1`)
- **`build/`** - Build scripts and CI/CD tooling
- **Module Files**: `MSIdentityTools.psd1` (manifest), `MSIdentityTools.psm1` (root module)

### Function Pattern
All public functions follow this pattern:
```powershell
function Get-MsIdSomething {
    [CmdletBinding()]
    [OutputType([type])]
    param (
        [Parameter(Mandatory = $true, ValueFromPipeline = $true)]
        [string[]] $InputParam
    )
    
    begin {
        ## Initialize Critical Dependencies
        $CriticalError = $null
        if (!(Test-MgCommandPrerequisites 'Get-MgCommand' -MinimumVersion 2.8.0 -ErrorVariable CriticalError)) { return }
    }
    
    process {
        if ($CriticalError) { return }
        # Function logic here
    }
}
```

### Key Conventions
- **Prefix**: All functions use `MsId` prefix (e.g., `Get-MsIdApplicationIdByAppId`)
- **Prerequisites Check**: Use `Test-MgCommandPrerequisites` in `begin{}` block to verify MS Graph module dependencies
- **Error Handling**: Set `$CriticalError` and check in `process{}` block
- **Help**: Comprehensive comment-based help with `.SYNOPSIS`, `.EXAMPLE`, `.INPUTS`
- **Pipeline Support**: Most functions accept pipeline input via `ValueFromPipeline = $true`

## Build System

### Key Build Commands
```powershell
# Build module (merges scripts into single module)
.\build\Build-PSModule.ps1

# Run tests
.\build\Test-PSModule.ps1

# Update wiki documentation
.\build\Build-Wiki.ps1
```

### Build Process
1. **Script Merging**: `Merge-PSModuleNestedModuleScripts.ps1` combines individual `.ps1` files into the root module
2. **Testing**: Pester tests in `tests/` (most are `.disable` for CI performance)
3. **Documentation**: Auto-generates wiki pages from comment-based help

## Development Workflow

### Adding New Functions
1. Create single `.ps1` file in `src/` with function name
2. Follow the standard function pattern above
3. Add comprehensive comment-based help
4. Use `Test-MgCommandPrerequisites` for Graph dependency validation
5. Add corresponding `.tests.ps1` file in `tests/` directory

### Testing Strategy
- **Unit Tests**: Individual function tests (usually disabled in CI)
- **Integration Tests**: `Integration.tests.ps1.disable`
- **Module Tests**: `MSIdentityTools.tests.ps1` validates module metadata
- **Pester Config**: Multiple configurations in `build/PesterConfiguration*.psd1`

## Dependencies & Integration

### Microsoft Graph SDK
- **Primary Dependency**: Microsoft Graph PowerShell SDK v2.8.0+
- **Validation**: Every function uses `Test-MgCommandPrerequisites` to check:
  - Module availability and version
  - Required permissions (list vs get)
  - Command existence
- **Authentication**: Functions expect existing `Connect-MgGraph` session

### External Services
- **Token Validation**: JWT/SAML token parsing and signature verification
- **Azure Services**: IP ranges, O365 endpoints, ADFS integration
- **Reporting**: Excel export via `ImportExcel` module (optional dependency)

## Special Patterns

### Report Generation
Functions like `Export-MsIdAppConsentGrantReport` use:
- Parameter sets for different output types (`Excel` vs `PowerShell`)
- Dynamic module loading (`ImportExcel` only when needed)
- Throttling parameters for API rate limiting

### Token Handling
- Custom classes: `class SamlMessage : xml {}`
- JWT/SAML parsing functions return structured PowerShell objects
- Signature verification against Azure AD signing keys

### Error Patterns
```powershell
# Standard error checking
if ($CriticalError) { return }

# Graph prerequisite validation
if (!(Test-MgCommandPrerequisites 'Command' -ErrorVariable CriticalError)) { return }
```

## Documentation
- **Wiki**: Auto-generated from comment-based help via GitHub Actions
- **Command Reference**: Updated via `Update-CommandReference.ps1`
- **Examples**: Each function includes multiple practical examples in help
