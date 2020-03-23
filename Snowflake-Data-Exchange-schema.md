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

### Table schema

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


## US healthcare provider capacity by state, 2018 (`KFF_HCP_CAPACITY`)

| Table name       | Update frequency | Source             |
|------------------|------------------|--------------------|
| `KFF_HCP_CAPACITY`   | Single upload           | [The Kaiser Family Foundation](https://www.kff.org/health-costs/issue-brief/state-data-and-policy-actions-to-address-coronavirus/) |

This table collects state-level data on hospital and community health center (CHC) capacity from the Kaiser Family Foundation's website by state. The data on hospital beds has been assembled from the KFF's special data request to the American Hospital Association and the data on CHCs originates from the [2018 survey of key health center data by the National Association of Community Health Centers](http://www.nachc.org/wp-content/uploads/2019/07/Key-Facts-By-State-2018-UDS-1.pdf). Beds per 1,000 population data includes data from community hospitals. CHCs include Federally-Qualified Health Centers (FQHCs) as long as they meet federal health center requirements _and_ receive federal grants under Section 330 of the PHS Act. The approximately 100 health centers that meet federal health center requirements but do not receive Section 330 grants are not included.

### Table schema

| Column       | Type      | Comment |
|--------------|-----------|---------|
| `COUNTRY_REGION` | `VARCHAR` | Country (United States) |
| `PROVINCE_STATE` | `VARCHAR` | US state, territory or district (`NULL` = total US) |
| `TOTAL_HOSPITAL_BEDS` | `NUMBER` | Total staffed hospital beds, 2018 |
| `HOSPITAL_BEDS_PER_1000_PERSONS` | `NUMBER` | Staffed hospital beds per 1,000 persons, 2018 |
| `TOTAL_CHCS` | Total community health centers (see note above), 2018 |
| `CHC_SERVICE_DELIVERY_SITES` | Number of community health center delivery sites, 2018 |


## US public health policy actions, at time of update (`KFF_US_POLICY_ACTIONS`)

| Table name       | Update frequency | Source             |
|------------------|------------------|--------------------|
| `KFF_US_POLICY_ACTIONS`   | Irregular           | [The Kaiser Family Foundation](https://www.kff.org/health-costs/issue-brief/state-data-and-policy-actions-to-address-coronavirus/) |

This table collects state-level data on public policy actions taken in the US from the Kaiser Family Foundation's website by state. Data is current at the time of last update (`LAST_UPDATED`).

State data on insurers refers to mandated action. Where states have issued non-binding guidance or recommendations to insurers, they are not deemed to qualify. 

### Table schema

| Column       | Type      | Comment |
|--------------|-----------|---------|
| `PROVINCE_STATE` | `VARCHAR` | US state or district |
| `EMERGENCY_DECLARATION` | `VARCHAR` | `Yes` if the state has declared a public health emergency by 17 March 2020 |
| `WAIVE_COST_SHARING_FOR_COVID19_TESTING` | `VARCHAR` | Whether the state has taken action to waive cost sharing for COVID-19 testing, by requirement (`State Requires`), agreement (`State-Insurer Agreement`) or voluntary waiver by major insurers (`Major Insurers Will Waive`). `NULL` indicates no action. |
| `WAIVE_COST_SHARING_FOR_COVID19_TREATMENT` | `VARCHAR` | Whether the state has taken action to waive cost sharing for COVID-19 treatment, by requirement (`State Requires`), agreement (`State-Insurer Agreement`) or voluntary waiver by major insurers (`Major Insurers Will Waive`). `NULL` indicates no action. |
| `FREE_COST_VACCINE_WHEN_AVAILABLE` | `VARCHAR` | Whether the state has taken action to waive costs for a vaccine if/when available for COVID-19 testing, by requirement (`State Requires`), agreement (`State-Insurer Agreement`) or voluntary waiver by major insurers (`Major Insurers Will Waive`). `NULL` indicates no action. |
| `STATE_REQUIRES_WAIVER_OF_PRIOR_AUTHORIZATION_REQUIREMENTS` | `VARCHAR` | Whether the state has taken action to waive prior authorization requirements for COVID-19 testing only (`For COVID-19 Testing`) or COVID-19 testing and treatment (`For COVID-19 Testing and Treatment`). `NULL` indicates no action. |
| `EARLY_PRESCRIPTION_REFILLS` | `VARCHAR` | Whether the state has issued binding guidance to insurers to permit policyholders to provide for early refills, subject to limitations on controlled substances (`State Requires`). `NULL` indicates no action. |
| `MARKETPLACE_SPECIAL_ENROLLMENT_PERIOD` | `VARCHAR` | Whether the state is deeming a special enrollment period under ACA in view of the COVID-19 outbreak (`Yes`). `NULL` indicates no action. |
| `SECTION_1135_WAIVER` | `VARCHAR` | Whether the state has applied for a waiver under Section 1135 of the Social Security Act, allowing it to modify or suspend certain Medicare, Medicaid or CHIP requirements. Requests that have been submitted are logged as `Submitted` and approved requests are logged as `Approved`. `NULL` indicates no action. |
| `PAID_SICK_LEAVE` | `VARCHAR` | Whether paid sick leave provisions have been proposed (`Proposed`) or enacted (`Enacted`). `NULL` indicates no action. |
| `NOTES` | `VARCHAR` | Notes from the data originator. |
| `LAST_UPDATED` | `VARCHAR` | Date and time of last upload. |