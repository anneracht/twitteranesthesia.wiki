`select message from msgs_2017_08 where message regexp '.*under.* ana?esth.*' limit 50;`

Convert to Lower case then regex match 
`select message from msgs_2017_08 where lower(message) regexp '.*pain.* ana?esth.*' limit 50;`

`select count(*) from pope where country = 'india';`

`Select message from msgs_2016_04,msgs_2016_05,msgs_2016_06 where message regexp ".*an?sthesia.*";`

 select region,country,tweet_location from msgs_2018_03 order by retweeted  
