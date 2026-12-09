# TurkiyeProvinces-2026

All 81 provinces and 973 districts of Türkiye, ready to use as JSON or as a SQL Server script.

The data reflects the administrative structure in force in 2026, including the districts created by Law No. 6360 and Law No. 6447 for the 30 metropolitan municipalities.

## Files

| File | Content | Records |
| --- | --- | --- |
| [`province.json`](province.json) | Provinces | 81 |
| [`district.json`](district.json) | Districts | 973 |
| [`script.sql`](script.sql) | SQL Server script that creates both tables and inserts the data (UTF-16 encoded) | 81 + 973 |

## Data model

```sql
CREATE TABLE [Province] (
	[id] [int] IDENTITY(1,1) NOT NULL,   -- license plate code (1-81)
	[Title] [nvarchar](50) NULL
)

CREATE TABLE [District] (
	[id] [int] IDENTITY(1,1) NOT NULL,
	[ProvinceID] [int] NULL,             -- references Province.id
	[Title] [nvarchar](50) NULL
)
```

### Conventions

- `Province.id` is the official license plate code, e.g. `6` is Ankara and `34` is İstanbul.
- Districts are ordered by province plate code, then alphabetically by Turkish collation (`Ç` after `C`, `I` before `İ`, and so on).
- The central district of each non-metropolitan province is named `Merkez`, as in official records.
- In `district.json`, `id` and `ProvinceID` are strings. In `province.json`, `id` is a number.

### JSON sample

```json
// province.json
{ "id": 6, "Title": "Ankara" }

// district.json
{ "id": "64", "ProvinceID": "6", "Title": "Çankaya" }
```

## Usage

Run `script.sql` in SQL Server Management Studio or with `sqlcmd`:

```sh
sqlcmd -S <server> -d <database> -i script.sql
```

Districts of a province:

```sql
SELECT d.Title
FROM District d
JOIN Province p ON p.id = d.ProvinceID
WHERE p.Title = N'İzmir'
ORDER BY d.id
```

## Changes since the 2022 release

- Province names updated: `Afyon` is now `Afyonkarahisar`, `İçel` is now `Mersin`.
- Former central districts of the 30 metropolitan municipalities were replaced by the districts that superseded them (e.g. Muratpaşa, Antakya, İzmit, Efeler).
- Missing districts added (e.g. Pursaklar, Bayraklı, Derecik, Kilimli, Sultanhanı). Abolished districts removed (Eminönü, Akköy).
- Spelling fixed (e.g. Nilüfer, Çiğli, Kiğı) and renames applied (Ilıca is now Aziziye, Eyüp is now Eyüpsultan).
- District ids were renumbered (1-973). If you stored ids from the 2022 data, map them again by province and title.
