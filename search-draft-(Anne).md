select count(*)  message from msgs_2018_03 where message like "%anesthesia%";
+---------+
| message |
+---------+
|     195 |
+---------+

select count(*)  message from msgs_2018_03 where message like "%an?sthe?%";
+---------+ 
| message |
+---------+
|       0 |
+---------+
1 row in set (2 min 53.70 sec) (troubleshoot..)