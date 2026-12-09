# TurkeyProvinces-2026

All provinces and districts in Turkey (2026) within sql and json format

- 81 provinces, 973 districts (current administrative structure after Law No. 6360 and 6447)
- `Province.id` is the license plate code
- Districts are grouped by province and sorted alphabetically (Turkish collation) within each province
- Central districts of non-metropolitan provinces are named `Merkez`

## Files

| File | Content |
| --- | --- |
| `province.json` | Provinces |
| `district.json` | Districts |
| `script.sql` | SQL Server script (UTF-16) creating both tables with data |

# Design

```sql
CREATE TABLE [Province] (
	[id] [int] IDENTITY(1,1) NOT NULL,
	[Title] [nvarchar](50) NULL
)
  
CREATE TABLE [District] (
	[id] [int] IDENTITY(1,1) NOT NULL,
	[ProvinceID] [int] NULL,
	[Title] [nvarchar](50) NULL
)
```
