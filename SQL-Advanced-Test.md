## 1. SQL Advanced Test

This [**`sql request`**](https://github.com/regismeyssonnier/SQL/blob/main/sqladvtest.sql) calculates by _**crypto algorithm**_ the volume by quarter of the year 2020.

## 2. How it works 🤙 

This subrequest (like a column) in the main select calculates the **volume** for the first **quarter** of the year 2020. This request is called q1 for column name.

```sql
    select sum(tmp.vol)
    from(select volume as vol, algorithm
    from transactions as t
    inner join coins as c on c.code = t.coin_code
    where month(dt) between 1 and 3 and year(dt) = 2020
    and C.algorithm = c.algorithm 
    group by volume, algorithm
    )tmp where tmp.algorithm = C.algorithm)as q1

```

The _**main select**_ contains some select request **q1, q2, q3, q4** as **column name**. It's a technique difficult to implement. _**A derived table tmp**_ is created for this that is useful in this case to select the **algorithm** in the **WHERE** clause and sum the volume in the **select** clause.