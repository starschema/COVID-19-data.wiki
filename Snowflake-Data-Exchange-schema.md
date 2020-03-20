This document outlines the schema of the data set shared in the [Snowflake Data Exchange](https://www.snowflake.com/datasets/starschema/).

## COVID-19 incidence data (`JHU_COVID_19`)

| Table name       | Update frequency | Source             |
|------------------|------------------|--------------------|
| `JHU_COVID_19`   | Hourly           | [JHU CSSE](https://github.com/CSSEGISandData/COVID-19)       |

This table logs COVID-19 cases by country (ISO-3306-1 divisions), subnational division (ISO-3306-2) in some countries, date and case type (`Confirmed`, `Death`, `Recovered` and `Active`). `Active` cases are defined as 

```
Active = Confirmed - Death - Recovered
```

### Table schema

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

## COVID-19 testing data, US (`CT_US_COVID_TESTS`)

| Table name       | Update frequency | Source             |
|------------------|------------------|--------------------|
| `CT_US_COVID_TESTS`   | Hourly           | [The COVID Tracking Project API](https://covidtracking.com) (data from state health departments) |

This table collates data from [the COVID Tracking Project API](https://covidtracking.com), who aggregate U.S. state, territorial and D.C. health departments' data on COVID-19 testing.

Reporting **differs significantly from state to state**. Reporting is in four categories – `Positive`, `Negative`, `Pending` and `Deaths`, as well as a sum total. State sources and their reporting practices are described [here](https://docs.google.com/spreadsheets/u/2/d/e/2PACX-1vRwAqp96T9sYYq2-i7Tj0pvTf6XVHjDSMIKBdZHXiCGGdNC0ypEU9NbngS8mxea55JuCFuua1MUeOj5/pubhtml#). The table is 

## Table schema

| Column       | Type      | Comment |
|--------------|-----------|---------|
| `COUNTRY_REGION` | `VARCHAR` | Country code |
| `PROVINCE_STATE` | `VARCHAR` | US state, territory or district |
| `DATE` | `DATE` | Date of reporting row |
| `POSITIVE` | `NUMBER` | Number of positive reported test results |
| `POSITIVE_SINCE_PREVIOUS_DAY` | `NUMBER` | Difference of positive cases since the previous day |
| `NEGATIVE` | `NUMBER` | Number of negative reported test results |
| `NEGATIVE_SINCE_PREVIOUS_DAY` | `NUMBER` | Difference of negative cases since the previous day |
| `PENDING` | `NUMBER` | Number of pending tests |
| `PENDING_SINCE_PREVIOUS_DAY` | `NUMBER` | Difference of pending tests since the previous day |
| `DEATH` | `NUMBER` | Number of reported deaths |
| `DEATH_SINCE_PREVIOUS_DAY` | `NUMBER` | Difference of reported deaths since the previous day |
| `TOTAL` | `NUMBER` | Total of deaths, positive and negative cases |
| `TOTAL_SINCE_PREVIOUS_DAY` | `NUMBER` | Difference of total of deaths, positive and negative cases since the previous day |
| `LAST_UPDATED_DATE` | `TIMESTAMP_NTZ` | Date and time of last upload |