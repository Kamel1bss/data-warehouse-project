# Sales data warehouse

The project I have in mind takes sales records through staging into a star schema, using Pentaho for the loads. The design calls for surrogate keys and incremental updates.

This repository currently holds the project outline. The SQL scripts and Pentaho jobs live in a **related set of ITI exercises**.

- [Read the sales schema](https://github.com/Kamel1bss/ITI-PD-Journey/blob/main/BI/Datawarehouse/Day01/star_schema.sql) to see how one sale can be counted by order date or by ship date.
- [Browse the Pentaho exercises](https://github.com/Kamel1bss/ITI-PD-Journey/tree/main/BI/Datawarehouse/ETL-With%20pentaho) for the staging and core jobs and the last-load transformations.

There is no pipeline to run from this checkout yet.
