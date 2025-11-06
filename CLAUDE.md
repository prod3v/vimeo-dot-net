# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VimeoDotNet is a .NET wrapper library for Vimeo API v3.0, providing asynchronous API operations. It supports both .NET 4.5 and .NET Standard 1.3 for broad compatibility.

## Build and Test Commands

### Building
```bash
# Build entire solution
dotnet build VimeoDotNet.sln

# Build in Release mode
dotnet build VimeoDotNet.sln -c Release

# Build specific project
dotnet build src/VimeoDotNet/VimeoDotNet.csproj
dotnet build src/VimeoDotNet.Tests/VimeoDotNet.Tests.csproj
```

### Running Tests
```bash
# Run all tests
dotnet test src/VimeoDotNet.Tests/VimeoDotNet.Tests.csproj

# Run specific test class
dotnet test src/VimeoDotNet.Tests/VimeoDotNet.Tests.csproj --filter ClassName~VideoTests

# Run single test method
dotnet test src/VimeoDotNet.Tests/VimeoDotNet.Tests.csproj --filter FullyQualifiedName~VimeoDotNet.Tests.VideoTests.Should_Get_Video
```

### Test Configuration
Tests require Vimeo API credentials configured via **either**:
1. **Environment variables** (preferred for CI):
   - `AccessToken`, `ClientId`, `ClientSecret`
   - `UserId`, `AlbumId`, `VideoId`, `TextTrackId`, `PublicUserId`
2. **JSON file** `vimeoSettings.json` in the test output directory (created automatically if missing)

See `src/VimeoDotNet.Tests/Settings/SettingsLoader.cs` for configuration logic.

### Package Creation
```bash
# Restore, build, and pack
dotnet pack src/VimeoDotNet/VimeoDotNet.csproj -c Release
```

## Architecture

### Core Design Pattern: Partial Class Organization

The `VimeoClient` class is split across multiple partial class files by API domain:
- `VimeoClient_Async.cs` - Constructor, core async utilities, authorization
- `VimeoClient_Videos.cs` - Video CRUD operations
- `VimeoClient_Albums.cs` - Album management
- `VimeoClient_Tags.cs` - Tag operations
- `VimeoClient_TextTracks.cs` - Subtitle/caption management
- `VimeoClient_Upload.cs` - Chunked video upload with retry
- `VimeoClient_RateLimit.cs` - Rate limit tracking

**When adding new API endpoints**, create a new partial class file following this pattern: `VimeoClient_{Domain}.cs`

### Authentication Modes

The library supports two authentication patterns:

1. **OAuth2 Flow** (multi-user apps):
   ```csharp
   var client = new VimeoClient(clientId, clientSecret);
   var authUrl = client.GetOauthUrl(redirectUrl, scopes);
   // User authorizes...
   var token = await client.GetAccessTokenAsync(code, redirectUrl);
   ```

2. **Direct Access Token** (single-user/personal tokens):
   ```csharp
   var client = new VimeoClient(accessToken);
   ```

Implementation: `Authorization/AuthorizationClient.cs`

### Request/Response Architecture

The API communication follows a factory-based pattern:

```
IApiRequestFactory → IApiRequest → HttpClient → IApiResponse<T>
```

**Key components**:
- `Net/ApiRequest.cs` - HTTP implementation using HttpClient
- `Net/IApiRequestFactory.cs` - Creates configured requests with auth headers
- `Constants/Endpoints.cs` - Centralized endpoint URL patterns (e.g., `/me/videos`, `/videos/{clipId}`)
- `Constants/Request.cs` - Default protocol/host/port settings

**URL substitution**: Endpoint paths use `{userId}`, `{clipId}` placeholders replaced at runtime via `Dictionary<string, string>` parameters.

**Adding new endpoints**:
1. Add constant to `Constants/Endpoints.cs`
2. Create method in appropriate `VimeoClient_{Domain}.cs` partial class
3. Use `_apiRequestFactory.AuthorizedRequest()` with endpoint constant and substitution dictionary

### Models and Parameters

**Models** (`Models/` directory):
- DTOs for API responses with Newtonsoft.Json deserialization
- `Paginated<T>` - Generic wrapper for paginated list responses
- Key models: `Video`, `Album`, `User`, `UploadTicket`, `TextTrack`, `Tag`

**Parameters** (`Parameters/` directory):
- Implement `IParameterProvider` interface
- Return `Dictionary<string, string>` for query strings and request bodies
- Examples: `EditAlbumParameters`, `GetAlbumsParameters`, `EditUserParameters`

### Video Upload Architecture

Chunked upload flow (`VimeoClient_Upload.cs`):

1. **Get upload ticket**: `GetUploadTicketAsync()` returns `UploadTicket` with secure URI
2. **Upload in chunks**: `UploadEntireFileAsync()` loops:
   - `ContinueUploadFileAsync()` - Upload chunk
   - `VerifyUploadFileAsync()` - Check progress (HTTP 308 Resume Incomplete)
   - Parse `Range` header to track bytes written
3. **Complete**: `CompleteFileUploadAsync()` finalizes

**Binary content abstraction**:
- `IBinaryContent` interface accepts file path, stream, or byte array
- `BinaryContent` implementation includes MIME type detection

### Rate Limiting

Rate limit info is extracted from response headers after every API call:
- `X-RateLimit-Limit` → `VimeoClient.RateLimit`
- `X-RateLimit-Remaining` → `VimeoClient.RateLimitRemaining`
- `X-RateLimit-Reset` → `VimeoClient.RateLimitReset`

Implementation: `VimeoClient_RateLimit.cs`, `UpdateRateLimit()` method

### Error Handling

- `VimeoApiException` - Base exception for all API errors (includes status code)
- `VimeoUploadException` - Extends base, includes `IUploadRequest` context
- Status codes 200-299 are success; others throw exceptions unless explicitly allowed

## Project Structure

```
VimeoDotNet.sln
├── src/VimeoDotNet/              # Main library
│   ├── VimeoClient*.cs           # Partial class files by domain
│   ├── IVimeoClient.cs           # Public API interface
│   ├── Authorization/            # OAuth2 and auth clients
│   ├── Net/                      # HTTP request/response layer
│   ├── Models/                   # API response DTOs
│   ├── Parameters/               # Request parameter providers
│   ├── Constants/                # Endpoints, defaults
│   ├── Helpers/                  # Utilities (MIME detection, etc.)
│   └── Exceptions/               # Custom exceptions
└── src/VimeoDotNet.Tests/        # xUnit test suite
    ├── *Tests.cs                 # Test classes by domain
    ├── BaseTest.cs               # Test base with setup
    ├── Settings/                 # Test configuration loader
    └── Resources/                # Embedded test files (MP4, VTT, PNG)
```

## Multi-Targeting

**Library** (`VimeoDotNet.csproj`):
- `netstandard1.3` - Cross-platform .NET Standard
- `net45` - Legacy .NET Framework 4.5

**Tests** (`VimeoDotNet.Tests.csproj`):
- `netcoreapp2.0` - .NET Core test execution
- `net452` - .NET Framework 4.5.2 test execution

Use conditional compilation if behavior differs between targets:
```csharp
#if NET45
    // .NET Framework specific
#elif NETSTANDARD1_3
    // .NET Standard specific
#endif
```

## Dependencies

**Main library**:
- `Newtonsoft.Json 10.0.3` - JSON serialization
- `JetBrains.Annotations 11.0.0` - Code annotations

**Tests**:
- `xunit 2.2.0` - Test framework
- `Shouldly 2.8.3` - Assertion library
- `Microsoft.NET.Test.Sdk 15.3.0` - Test SDK

## Code Patterns

**Async-first**: All API operations return `Task<T>` and use async/await throughout.

**Factory pattern**: Use `IApiRequestFactory`, `IVimeoClientFactory`, `IAuthorizationClientFactory` for dependency injection and testability.

**Interface-based design**: All major components have interfaces (`IVimeoClient`, `IApiRequest`, etc.) for mocking in tests.

**Type-safe parameters**: Prefer `IParameterProvider` implementations over raw dictionaries for request parameters.

**Embedded resources in tests**: Test files (video, VTT, PNG) are embedded resources accessed via `GetFileFromEmbeddedResources()`.
