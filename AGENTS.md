# GeoTools MySQL / HighGo Compatibility Notes

## Problem Fixed

GeoServer SQL View used the MySQL plugin to connect to HighGo database in MySQL-compatible mode.

The SQL View column below was detected as `String`, but it should be a geometry column:

```sql
st_geomfromtext(st_astext(l.location), 4326) AS geo_location
```

After the column type was fixed, layer preview still failed during WMS rendering with:

```text
org.locationtech.jts.io.ParseException: Unknown WKB type 592
```

The failure happened because the MySQL dialect read geometry values and envelopes through `ST_asWKB(...)`. HighGo MySQL-compatible mode returns WKB bytes that JTS cannot parse in this path.

## Solution

Keep the change small and scoped to JDBC virtual table metadata plus the MySQL dialect.

1. Add a generic SQL dialect hook so dialects can refine virtual table column metadata after JDBC result-set metadata is read.
2. In the MySQL dialect, detect SQL View expressions that create geometry from WKT, such as `ST_GeomFromText(..., 4326) AS geo_location`.
3. When JDBC reports that expression as `String`, change the metadata binding to `Geometry.class` and copy the SRID from the expression when available.
4. For MySQL geometry reads and envelope reads, use WKT instead of WKB:
   - encode geometry columns with `ST_AsText(...)` / `AsText(...)`
   - decode values with `WKTReader`
   - encode envelopes with `ST_AsText(ST_Envelope(...))` / `AsText(Envelope(...))`

This avoids the incompatible WKB path while keeping the rest of the MySQL plugin behavior unchanged.

## Code Locations

- `modules/library/jdbc/src/main/java/org/geotools/jdbc/SQLDialect.java`
  - Added `handleVirtualTableColumnMetadata(VirtualTable, ColumnMetadata, Connection)`.

- `modules/library/jdbc/src/main/java/org/geotools/jdbc/JDBCFeatureSource.java`
  - Calls the dialect hook while building SQL View column metadata.

- `modules/plugin/jdbc/jdbc-mysql/src/main/java/org/geotools/data/mysql/MySQLDialect.java`
  - Detects geometry-from-text SQL View expressions.
  - Converts matching virtual table columns from `String` to `Geometry`.
  - Reads SRID from expressions like `ST_GeomFromText(..., 4326)`.
  - Switches geometry value and envelope read SQL from WKB to WKT.

- `modules/plugin/jdbc/jdbc-mysql/src/main/java/org/geotools/data/mysql/MySQLDialectBasic.java`
  - Forwards virtual table metadata handling to `MySQLDialect`.
  - Decodes selected geometry values with `WKTReader`.

- `modules/plugin/jdbc/jdbc-mysql/src/main/java/org/geotools/data/mysql/MySQLDialectPrepared.java`
  - Forwards virtual table metadata handling to `MySQLDialect`.

## Verification Used

Build:

```powershell
mvn -version
mvn -pl modules/plugin/jdbc/jdbc-mysql -DskipTests spotless:apply
mvn -pl modules/plugin/jdbc/jdbc-mysql -am -DskipTests install
```

Use Maven 3.8 or newer. If `mvn -version` reports an older Maven version, ask the user to provide the path to a Maven 3.8+ `mvn` executable and use that path for the build commands.

GeoServer was started with the MySQL profile and the SQL View layer preview request returned:

```text
HTTP/1.1 200 OK
Content-Type: image/png
```

GeoServer SQL logging showed geometry selection using:

```sql
SELECT ST_AsText(`geo_location`) AS `geo_location`
```

No new `Unknown WKB type 592` error appeared in `geoserver.log`.
