# Senduit - File Upload & Sharing Platform Plan

## Core Requirements Analysis
- **Large file uploads** to Azure Blob Storage
- **Time-limited download links** with expiration
- **Blazor web application** for modern UI
- **Shareable links** for easy distribution

## System Architecture

### Technology Stack
- **Frontend**: Blazor Server/WebAssembly
- **Backend**: ASP.NET Core Web API
- **Storage**: Azure Blob Storage
- **Database**: Azure SQL Database or Cosmos DB (for metadata)
- **Authentication**: Azure AD B2C (optional for user management)

### Application Structure
```
Senduit/
├── Senduit.Web/          # Blazor frontend
├── Senduit.Api/          # ASP.NET Core API
├── Senduit.Core/         # Business logic & models
├── Senduit.Infrastructure/ # Azure integrations
└── Senduit.Shared/       # Shared DTOs & contracts
```

## Azure Blob Storage Integration

### Upload Strategy
- **Direct browser uploads** using SAS tokens for large files
- **Chunked uploads** for files >100MB
- **Azure.Storage.Blobs** NuGet package
- **Blob containers** organized by date/hash for efficient storage

### Storage Configuration
- **Hot tier** for recent uploads
- **Cool/Archive tiers** for older files
- **Lifecycle policies** for automatic tier transitions
- **Container structure**: `uploads/{year}/{month}/{fileId}`

## File Upload Component

### Features
- **Drag & drop interface** with visual feedback
- **Progress bar** showing upload percentage
- **File validation** (size, type, virus scanning)
- **Resume capability** for interrupted uploads
- **Multiple file selection** support

### Implementation Approach
- **Blazor InputFile component** with custom styling
- **JavaScript interop** for advanced upload features
- **SignalR** for real-time progress updates
- **Background services** for processing large files

## Time-Limited Download Links

### Link Generation Strategy
- **Azure Blob SAS tokens** with expiration times
- **Custom short URLs** (`/d/{shareId}`) for user-friendly sharing
- **Configurable expiration** (1 hour to 7 days)
- **Download tracking** for analytics

### Database Schema
```sql
FileUploads: Id, FileName, BlobPath, UploadDate, ExpiryDate, DownloadCount
ShareLinks: Id, FileId, ShareToken, ExpiryDate, MaxDownloads, IsActive
```

## User Interface Design

### Main Pages
1. **Upload Page** - Drag & drop file upload with progress
2. **File Management** - List uploaded files with share options
3. **Download Page** - Clean download interface for recipients
4. **Settings** - Configure default expiration times

### UX Features
- **Responsive design** for mobile/desktop
- **Real-time notifications** for upload status
- **Copy-to-clipboard** for share links
- **File preview** for images/documents
- **Dark/light theme** support

## Security & Validation

### File Security
- **Virus scanning** integration (Azure Defender for Storage)
- **File type validation** with allowlist/blocklist
- **Size limits** (configurable per file/total storage)
- **Content-Type verification** to prevent malicious uploads

### Access Control
- **Rate limiting** for uploads/downloads
- **IP-based restrictions** (optional)
- **HTTPS-only** communication
- **CORS policies** for cross-origin requests
- **Input validation** and sanitization

## Configuration & Deployment

### Environment Configuration
- **Azure App Service** for hosting
- **Azure SQL Database** for metadata
- **Azure Key Vault** for secrets management
- **Application Insights** for monitoring
- **Azure CDN** for global file distribution

### Development Setup
- **Docker containers** for local development
- **Entity Framework Core** for database migrations
- **Azure Storage Emulator** for local testing
- **CI/CD pipeline** with GitHub Actions/Azure DevOps

### Configuration Files
```
appsettings.json - Base configuration
appsettings.Development.json - Local overrides
appsettings.Production.json - Production settings
```

## Implementation Phases

### Phase 1: Core Upload
1. Basic Blazor project setup
2. Azure Blob Storage integration
3. Simple file upload functionality
4. Basic progress tracking

### Phase 2: Sharing Features
1. Database schema implementation
2. Share link generation
3. Download page creation
4. Expiration handling

### Phase 3: Enhanced UX
1. Drag & drop interface
2. File management dashboard
3. Real-time notifications
4. Mobile responsiveness

### Phase 4: Production Ready
1. Security hardening
2. Performance optimization
3. Monitoring and logging
4. Deployment automation

This plan provides a comprehensive roadmap for building a robust file sharing platform using Blazor and Azure services, with clear phases for incremental development and deployment.