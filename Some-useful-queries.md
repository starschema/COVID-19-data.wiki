# Roser normalisation

Cases per million over days since first case:

```sql
-- Roser normalisation
-- (Querying cases per million and appending cases since first confirmed case in geography)
-- cvcb.27APR2020: created 

SELECT a.*
FROM (SELECT cbd.ISO3166_1,
             cbd.DATE,
             cbd.TOTAL_POP,
             cbd.CASES,
             cbd.CASES_PER_MILLION,
             cbd.DATE - mdb.FIRST_INSTANCE AS DAYS_SINCE_FIRST_CASE
      FROM (SELECT case_count.ISO3166_1,
                   case_count.DATE,
                   demographics.TOTAL_POP,
                   case_count.CASES,
                   (1000000 * case_count.CASES) / demographics.TOTAL_POP AS CASES_PER_MILLION
            FROM (SELECT ISO3166_1, DATE, SUM(CASES) AS CASES
                  FROM "COVID19"."PUBLIC"."JHU_COVID_19"
                  WHERE CASE_TYPE = 'Confirmed'
                  GROUP BY ISO3166_1, DATE) case_count
                     LEFT OUTER JOIN
                 (SELECT ISO3166_1, SUM(TOTAL_POPULATION) AS TOTAL_POP
                  FROM "COVID19"."PUBLIC"."DATABANK_DEMOGRAPHICS"
                  GROUP BY ISO3166_1) demographics
                 ON demographics.ISO3166_1 = case_count.ISO3166_1) cbd
               LEFT JOIN
           (SELECT ISO3166_1, MIN(DATE) AS FIRST_INSTANCE
            FROM "COVID19"."PUBLIC"."JHU_COVID_19"
            WHERE CASE_TYPE = 'Confirmed'
              AND CASES > 0
            GROUP BY ISO3166_1) mdb
           ON cbd.ISO3166_1 = mdb.ISO3166_1) a
WHERE a.CASES > 0;
```