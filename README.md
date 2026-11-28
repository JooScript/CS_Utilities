# CS_Utils

A .NET utility library that provides reusable helpers for common application tasks such as file operations, formatting, validation, security, JSON handling, database utilities, HTTP client creation, search integrations, and more.

## Overview

`CS_Utils` is organized as a class-library project (`Src/Utils.csproj`) targeting **.NET 10.0** with implicit usings and nullable reference types enabled. The repository also includes an xUnit test project (`Test/Utils.Test.csproj`).

## Project Structure

```text
CS_Utils/
├── Src/
│   ├── Bit/
│   ├── ConsoleDisplay/
│   ├── Db/
│   ├── Extensions/
│   ├── FileActions/
│   ├── Format/
│   ├── General/
│   ├── GitHub/
│   ├── HttpClientProvider/
│   ├── IMAP/
│   ├── Json/
│   ├── Logging/
│   ├── Randomness/
│   ├── SearchProviders/
│   ├── Security/
│   ├── Validate/
│   ├── ValueCoercion/
│   ├── Win/
│   └── Xml/
├── Test/
└── README.md
```

## Features

### General (`Utils.General`)
- **`Helper`**: Common helpers for dates, GUIDs, strings/slugs, QR code generation, MIME type lookup, folder creation/deletion, SQL/C# type mapping, DataTable conversion, exception details, file saving, and basic currency conversion.
- **`RetryPolicy`**: Async retry execution with exponential backoff and jitter.

### Console (`Utils.ConsoleDisplay`)
- **`ConsoleHelper`**: Console input helpers, loaders/spinners/progress display, colored status messages, menu/header formatting, and simple table/list printing.

### File & Logging (`Utils.FileActions`)
- **`FileHelper`**: File logging (text/JSON), error/info/warn logging helpers, file/folder operations, file copy/move/rename/delete, username/password file storage, image saving, file availability checks, and special folder path resolution.

### Formatting & Conversion (`Utils.Format`)
- **`FormatHelper`**: String casing/pluralization/singularization, exception formatting, date formatting, number formatting, and binary/hex/octal/decimal formatting.
- **`NumberSystemConverterHelper`**: Conversions between binary, decimal, hexadecimal, and octal representations.

### Validation (`Utils.Validate`)
- **`ValidationHelper`**: Validation utilities for JSON, enums, URLs, emails, phone numbers, numbers, strong passwords, date ranges, ages/birth dates, destination folders, plural/single word checks, and number-system input validation.

### Security (`Utils.Security`)
- **`SecurityHelper`**: BCrypt password hashing/verification, AES-256-CBC encrypt/decrypt helpers, random key generation, and TLV writing support.

### JSON (`Utils.Json`)
- **`JsonHelper`**: Read/write JSON files, get/set nested values, add/remove sections, connection string/application setting shortcuts, deep clone, and Newtonsoft/System.Text.Json serialization helpers.
- **`JsonConfig`**: Lightweight wrapper for typed, case-insensitive access to JSON configuration values.

### Database (`Utils.Db`)
- **`DatabaseHelper`**: SQL Server utilities including connection initialization, schema inspection, table/column/primary key/foreign key discovery, schema caching, backup/restore helpers, database listing, and stored procedure management.

### HTTP (`Utils.HttpClientProvider`)
- **`HttpClientProvider`** / **`HttpClientOptions`**: Factory for configured `HttpClient` instances with connection pooling, timeout, redirect, decompression, and default headers.

### GitHub (`GitHub` class in `Src/GitHub/GitHub.cs`)
- Git operations via LibGit2Sharp (clone/open/pull/stage/commit/push/sync).
- GitHub API operations via Octokit (current user, repository/issue/PR/release creation, repository listing).

### IMAP (`Utils.IMAP`)
- **`Imap`**: Connects to an IMAP mailbox over SSL, downloads messages from configured mailboxes, and saves them as `.eml` backups while skipping existing files.

### Search Providers (`Utils.SearchProviders`)
- Contracts/models for image search services (`IImageSearchService`, `ISearchService`, `ImageCandidate`).
- Implementations for **Bing**, **DuckDuckGo**, **Google Custom Search**, **Openverse**, and **Wikimedia Commons** image search.

### Other Utilities
- **`Utils.Bit.BitHelper`**: Bit flag combine/check helpers.
- **`Utils.Extensions.ObjectExtensions`**: Safe object-to-string parsing extension.
- **`Utils.Randomness.RandomHelper`**: Random dates, numbers, booleans, strings, colors, enum values, weighted picks, and shuffle helpers.
- **`Utils.ValueCoercion.ValueCoercionHelper`**: Robust parsing/coercion for primitives, dates/times, GUIDs, lists, dictionaries, and JSON-backed values.
- **`Utils.Win.WinHelper`**: Windows registry helpers for current-user values (Windows-only APIs).
- **`Utils.Xml.XmlHelper`**: XML document conversion/loading helpers from path, string, Base64, or `XDocument`.

## Dependencies

Key package dependencies from `Src/Utils.csproj` include:

- BCrypt.Net-Next
- Humanizer.Core
- LibGit2Sharp
- MailKit
- Microsoft.Data.SqlClient
- Microsoft.Extensions.Logging
- Microsoft.SqlServer.SqlManagementObjects
- Newtonsoft.Json
- Octokit
- QRCoder
- System.Diagnostics.EventLog
- System.Security.Cryptography.Pkcs

## Getting Started

### Prerequisites

- [.NET SDK 10.0](https://dotnet.microsoft.com/) (or a compatible SDK that can build `net10.0` projects)

### Clone the Repository

```sh
git clone https://github.com/JooScript/CS_Utilities.git
cd CS_Utilities
```

### Build

```sh
dotnet build Src/Utils.csproj
```

### Run Tests

```sh
dotnet test Test/Utils.Test.csproj
```

## Usage

Add the project/reference to your solution, or include the library project in your build, then import the namespaces you need.

```csharp
using Utils.General;
using Utils.Format;
using Utils.Security;

Helper.CreateFolderIfDoesNotExist(@"C:\Temp\MyFolder");

string slug = Helper.GenerateSlug("Hello World!");
string hashed = SecurityHelper.Hash("my-password");
bool valid = SecurityHelper.VerifyHashed("my-password", hashed);
string binary = FormatHelper.FormatBinary(42);
```

## Notes

- Some helpers are platform-specific (for example, `WinHelper` uses Windows registry APIs).
- `DatabaseHelper` requires initialization with a SQL Server connection string before use.
- `LoggingHelper` exists in `Src/Logging/LoggingHelper.cs`, but its implementation is currently commented out.
- This README describes the code currently present in the repository; APIs may evolve as the library changes.

## Contributing

Contributions are welcome. If you find a bug or want to improve a utility, open an issue or submit a pull request with a clear description and relevant tests where applicable.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
