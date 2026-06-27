# Ishga tushirish

## Talab: .NET 9 SDK

https://dotnet.microsoft.com/download/dotnet/9.0

---

## 1. Papkaga kiring

```bash
cd AutoApiPlatform
```

## 2. Paketlarni yuklang

```bash
dotnet restore
```

## 3. Serverni ishga tushiring

```bash
dotnet run --project src/AutoApi.Server
```

## 4. Brauzerda oching

```
http://localhost:5000
```

→ Avtomatik Scalar UI ochiladi (Swagger o'rniga)

---

## Mavjud endpointlar (demo baza bilan)

Demo baza avtomatik yaratiladi: `Customers`, `Products`, `Orders`, `OrderItems`

### Ulanishlar
| Method | URL | Tavsif |
|--------|-----|--------|
| GET    | /api/connections | Barcha ulanishlar |
| POST   | /api/connections | Yangi DB qo'shish |
| POST   | /api/connections/test | Ulanishni test qilish |
| DELETE | /api/connections/{id} | O'chirish |

### Schema
| Method | URL | Tavsif |
|--------|-----|--------|
| GET    | /api/schema/{connectionId} | To'liq schema |
| GET    | /api/schema/{connectionId}/tables | Jadvallar ro'yxati |
| GET    | /api/schema/{connectionId}/tables/{table} | Jadval tafsiloti |

### Dynamic CRUD
| Method | URL | Tavsif |
|--------|-----|--------|
| GET    | /data/{connectionId}/{table}?page=1&pageSize=20 | Barcha qatorlar |
| GET    | /data/{connectionId}/{table}/{id} | Bitta qator |
| POST   | /data/{connectionId}/{table} | Yangi qator |
| PUT    | /data/{connectionId}/{table}/{id} | Yangilash |
| DELETE | /data/{connectionId}/{table}/{id} | O'chirish |

---

## Yangi SQL Server ulanish qo'shish (POST /api/connections)

```json
{
  "name": "Mening SQL Server",
  "databaseType": 0,
  "host": "localhost",
  "port": 1433,
  "databaseName": "MyDatabase",
  "username": "sa",
  "password": "YourPassword123"
}
```

DatabaseType qiymatlari:
- `0` = SqlServer
- `1` = MySql
- `2` = PostgreSql
- `3` = Sqlite
- `4` = Oracle

---

## Testlarni ishga tushirish

```bash
dotnet test
```
