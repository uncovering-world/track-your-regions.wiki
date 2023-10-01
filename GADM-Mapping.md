# GADM File Mapping to Domain Model

This page provides an overview of the GADM (Global Administrative Areas) file and outlines how we can map its data to our domain model for the Region and Experience Tracking Service.

## Overview of GADM

GADM is a spatial database of the world's administrative areas, such as countries, regions, and sub-regions. It contains boundary coordinates and other metadata for these areas.

### Data Structure

GADM files usually contain the following fields:

- `GID`: Global unique identifier
- `NAME`: Name of the region
- `TYPE`: Type of region (e.g., Country, State, City)
- `PARENT`: Parent region
- ...and more.

## Why PostGIS?

We've chosen to import the GADM data into a PostGIS-enabled PostgreSQL database. PostGIS adds geospatial capabilities to PostgreSQL, allowing for efficient querying and manipulation of geographic data.

## Importing GADM to PostGIS

1. **Install PostGIS**: Make sure your PostgreSQL installation has PostGIS enabled.
2. **Import Command**: Use `ogr2ogr` to import the GADM file into your PostGIS database.

```bash
ogr2ogr -f "PostgreSQL" PG:"dbname=your_db user=your_user" your_file.gpkg
```

## Mapping to Domain Model

### Region Entity

- `ID`: Mapped from `GID`
- `Name`: Mapped from `NAME`
- `ParentRegionID`: Mapped from `PARENT`
- `HasSubregions`: Computed based on child entries

### Experience Entity

Need to manually link experiences to regions, as GADM does not provide experience data.

### RegionReport and ExperienceReport

These entities will be created based on user interactions and are not directly mapped from GADM data.

### Querying Data

With PostGIS, you can run spatial SQL queries to fetch or manipulate the geospatial data. For example, to get all sub-regions of a specific region:

```sql
SELECT * FROM gadm_table WHERE PARENT = 'some_parent_id';
```
## Limitations and Considerations
- **Data Size**: GADM data can be quite large; make sure your database is optimized for performance.
- **Data Updates**: GADM data is static in our case; however, keep in mind how often you might need to update it.