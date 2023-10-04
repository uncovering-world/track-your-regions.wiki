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

### Automation

The import process is now automated with the Makefile in the `deployment` directory. You can run the following command
to import the GADM data into PosyGIS database:

```bash
make init-db
```

It will deploy a PostGIS-enabled PostgreSQL database within a Docker container and import the GADM data into it.

## Coexisting Databases: `tyr` and `gadm` Schemas

In our project, we have two main datasets that need to be managed: the GADM data and our custom `tyr` data. The GADM
data is an external resource, curated by another organization and imported into our system from a GeoPackage (GPKG)
file. On the other hand, the `tyr` dataset is generated and maintained by us. Given their distinct sources and purposes
but related nature, we've opted to keep both datasets in the same DBMS but in different schemas.

### Why Keep Them in the Same DBMS?

#### Performance Benefits

Since both datasets are closely related in the context of our application, having them in the same DBMS can offer
performance benefits. For example, join operations between tables in the two schemas will be faster than if they were in
separate DBMS instances.

#### Simplified Management

Having a single DBMS instance simplifies management overhead. Backup operations, monitoring, and scaling can all be
managed in one place.

#### Resource Utilization

Using the same DBMS instance allows for better resource utilization, as both schemas will share the same memory, CPU,
and disk resources. This can be more cost-effective.

### Why Use Different Schemas?

#### Data Isolation

Each schema can have its own set of permissions, providing an additional layer of security. This is particularly
important given that the `gadm` data is an external resource not maintained by us, while the `tyr` data is.

#### Clear Organization

It's easier to understand the role and source of each table when they are organized into schemas. This is crucial for
long-term maintainability and for onboarding new developers or handing off the project.

#### Flexibility in Backup and Restore

Different schemas can be backed up and restored independently, offering more flexibility in data management strategies.
For example, since the `gadm` data is less likely to change frequently (being an external, curated set), it might
require different backup schedules compared to the frequently updated `tyr` data.

#### Ownership and Maintenance

The `gadm` schema is created from a GeoPackage file maintained by an external organization. Its structure and data might
adhere to guidelines and standards that we don't control. The `tyr` schema, on the other hand, is fully under our
control. Keeping them in separate schemas allows for independent evolution, which is important for future changes and
migrations.

### Summary

In summary, keeping both `gadm` and `tyr` datasets in the same DBMS but in different schemas offers a balance between
performance and maintainability. This approach allows us to reap the benefits of related data locality and simplified
management while still maintaining clear boundaries and flexibility between the two distinct datasets.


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