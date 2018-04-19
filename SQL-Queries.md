
**use `LIMIT 50` especially when working on venti, otherwise we will massively load the server and jeopardize our access**

Some queries will be intensive even if we use `LIMIT`: if it takes more than a few minutes, we should consider restructuring: typically this would involve limiting the search by adding a `WHERE` clause such as `AND created_at_utc < '2008-01-05'`
e.g.

```
select * from msgs_2018_01 WHERE created_at_utc < '2018-01-05' limit 50;
```


`select message from msgs_2017_08 where message regexp '.*under.* ana?esth.*' limit 50;`

Convert to Lower case then regex match 
`select message from msgs_2017_08 where lower(message) regexp '.*pain.* ana?esth.*' limit 50;`

`select count(*) from pope where country = 'india' limit 50;`

`Select message from msgs_2016_04,msgs_2016_05,msgs_2016_06 where message regexp ".*an?sthesia.*" limit 50;`

 select region,country,tweet_location from msgs_2018_03 order by retweeted limit 50
