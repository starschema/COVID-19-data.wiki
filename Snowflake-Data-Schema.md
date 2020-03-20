This document outlines the schema of the data set shared in the [Snowflake Data Exchange](https://www.snowflake.com/datasets/starschema/).

# COVID-19 incidence data (`JHU_COVID_19`)

| Table name       | Update frequency | Source             |
|------------------|------------------|--------------------|
| `JHU_COVID_19`   | Hourly           | [JHU CSSE](https://github.com/CSSEGISandData/COVID-19)       |

This table logs COVID-19 cases by country (ISO-3306-1 divisions), subnational division (ISO-3306-2) in some countries, date and case type (`Confirmed`, `Death`, `Recovered` and `Active`). `Active` cases are defined as 

```
Active = Confirmed - Death - Recovered
```

## Table schema

| Column       | Type      | Comment |
|--------------|-----------|---------|
| `COUNTRY_REGION` | `VARCHAR` | Country or region |
| `PROVINCE_STATE` | `VARCHAR` | Subnational subdivision, e.g. state or county. May be `NULL` where no such division exists in reporting cases. |
| `DATE` | `DATE` | Date of reporting row |
| `CASE_TYPE` | `VARCHAR` | Case type – one of `Active`, `Confirmed`, `Death` or `Recovered` |
| `CASES` | `NUMBER` | Number of case count |
| `LONG` | `FLOAT` | Longitude for the reporting area's centroid |
| `LAT` | `FLOAT` | Latitude for the reporting area's centroid |
| `ISO3166_1` | `VARCHAR` | ISO-3166-1 code of the `COUNTRY_REGION` |
| `ISO3166_2` | `VARCHAR` | ISO-3166-2 code of the `PROVINCE_STATE`, currently available only for limited countries |
| `DIFFERENCE` | `NUMBER` | Difference against the same case type in the same locality (combination of `COUNTRY_REGION` and, where available, `PROVINCE_STATE`) on the previous day |
| `LAST_UPDATED_DATE` | `TIMESTAMP_NTZ` | Date and time of last upload |