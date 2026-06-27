# AutoApi Platform — 1-bosqich: Connector Engine & Schema Scanner

## Loyiha strukturasi

```
AutoApiPlatform/
├── src/
│   ├── AutoApi.Core             # Interfeys va modellar (hech qanday dependency yo'q)
│   │   ├── Abstractions/        # IDatabaseConnector, ISchemaScanner, IConnectionFactory
│   │   ├── Models/              # TableInfo, ColumnInfo, ForeignKeyInfo, DatabaseSchema
│   │   ├── Enums/               # DatabaseType
│   │   └── Exceptions/          # ConnectorException, ConnectionFailedException
│   │
│   ├── AutoApi.Connectors       # Connector Engine
│   │   ├── Base/                # BaseDatabaseConnector (umumiy mantiq)
│   │   ├── SqlServer/           # SqlServerConnector
│   │   ├── MySql/               # MySqlDbConnector
│   │   ├── PostgreSql/          # PostgreSqlConnector
│   │   ├── Sqlite/              # SqliteConnector
│   │   ├── ConnectionFactory.cs # To'g'ri konnekterni yaratadi
│   │   ├── ConnectionTester.cs  # Ulanishni test qiladi
│   │   └── ServiceCollectionExtensions.cs
│   │
│   └── AutoApi.Schema           # Schema Scanner
│       └── Scanners/
│           ├── SqlServerSchemaScanner.cs
│           ├── MySqlSchemaScanner.cs
│           ├── PostgreSqlSchemaScanner.cs
│           ├── SqliteSchemaScanner.cs
│           └── SchemaScannerFactory.cs
│
└── tests/
    ├── AutoApi.Connectors.Tests/
    │   ├── ConnectionFactoryTests.cs
    │   └── ConnectionInfoTests.cs
    └── AutoApi.Schema.Tests/
        └── SqliteSchemaScannerTests.cs   # In-memory SQLite bilan ishlaydi
```

## O'rnatish

```bash
dotnet restore
dotnet build
dotnet test
```

## Foydalanish

### 1. DI ro'yxatdan o'tkazish (Program.cs)

```csharp
builder.Services.AddAutoApiConnectors();
```

### 2. Ulanishni test qilish

```csharp
var tester = serviceProvider.GetRequiredService<IConnectionTester>();
var result = await tester.TestAsync(new ConnectionInfo
{
    DatabaseType = DatabaseType.SqlServer,
    Host = "localhost",
    DatabaseName = "ERP",
    Username = "sa",
    Password = "YourPassword"
});

Console.WriteLine(result.IsSuccess ? $"OK: {result.ServerVersion}" : result.ErrorMessage);
```

### 3. Schema skanerlash

```csharp
var factory = serviceProvider.GetRequiredService<IConnectionFactory>();
var scannerFactory = serviceProvider.GetRequiredService<SchemaScannerFactory>();

await using var connector = factory.Create(new ConnectionInfo
{
    DatabaseType = DatabaseType.PostgreSql,
    Host = "localhost",
    DatabaseName = "shop",
    Username = "postgres",
    Password = "pass"
});

await connector.ConnectAsync();

var scanner = scannerFactory.GetScanner(connector);
var schema = await scanner.ScanAsync(connector);

// JSON chiqarish
var json = JsonSerializer.Serialize(schema, new JsonSerializerOptions { WriteIndented = true });
Console.WriteLine(json);
```

### 4. Chiqish formati (DatabaseSchema)

```json
{
  "database": "ERP",
  "databaseType": "SqlServer",
  "serverVersion": "Microsoft SQL Server 2022...",
  "scannedAt": "2025-01-01T10:00:00Z",
  "tables": [
    {
      "schema": "dbo",
      "name": "Customers",
      "primaryKey": "Id",
      "columns": [
        { "name": "Id",   "type": "int",          "nullable": false, "isPrimaryKey": true, "isIdentity": true },
        { "name": "Name", "type": "nvarchar(200)", "nullable": false },
        { "name": "Email","type": "nvarchar(200)", "nullable": true,  "isUnique": true }
      ],
      "foreignKeys": []
    }
  ]
}
```

## Kengaytirish — yangi DB qo'shish

1. `BaseDatabaseConnector` dan meros oling
2. `CreateConnection()` va `ServerVersionQuery` ni implement qiling
3. `ISchemaScanner` implement qiling
4. `ConnectionFactory` va `SchemaScannerFactory` ga qo'shing

**Xolos!** Hech qanday boshqa o'zgartirish kerak emas.

---

## Keyingi bosqich: AutoApi.Generator

Schema Scanner natijasidan foydalanib, har bir jadval uchun avtomatik:
- `GET /api/{table}`
- `GET /api/{table}/{id}`
- `POST /api/{table}`
- `PUT /api/{table}/{id}`
- `DELETE /api/{table}/{id}`

endpointlarini va Swagger hujjatini yaratadi.
