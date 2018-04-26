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


select count(*) from msgs_2018_03 where message regexp "anesthesia" and  message regexp "vomiting";
+----------+
| count(*) |
+----------+
|        0 |
+----------+
1 row in set (2 min 33.27 sec)


select message from msgs_2018_03 where message regexp "anesthesia" and message regexp "high";
+--------------------------------------------------------------------------------------------------------------------------------------------------+
| message                                                                                                                                          |
+--------------------------------------------------------------------------------------------------------------------------------------------------+
| Also, my cat is still high on anesthesia from the vet and she is a wonderful faded princess.                                                     |
| @swillss_ @TheMedicalVids I was high as hell lmao. And I couldn’t feel anything until after that anesthesia wore of… https://t.co/ezBHXmZc3Z     |
+--------------------------------------------------------------------------------------------------------------------------------------------------+
2 rows in set (1 min 12.63 sec)



*memo to self, commands are capital letter sensitive*
*select, from, where*


25 April 
select message from msgs_2018_03 where message regexp ('an?sth?' OR 'surg?' OR 'under*' OR  'sleep' or 'doc?' OR 'sick*' OR 'puke*' OR 'pain?') and message regexp ('tomy?' OR '*ectomy?' OR 'opera*' OR 'ia*' OR 'air+') and message regex ('kid' OR 'child' OR 'school' OR 'baby' Or 'my*' OR 'little*' OR 'young*' or '[0-15] year old);

Trial and error

mysql> select message from msgs_2018_03 where message regexp 
    -> ('tomy?' OR '*ectomy?') and 
    -> ('pain')
    -> ;
Empty set, 3 warnings (0.00 sec)


select message from msgs_2018_02 where message regexp ('*tomy*' OR '*ectomy*' OR '*opera*') and ('*anesth*' or '*surg*' OR 'sleep' OR 'doc');
Empty set, 7 warnings (0.00 sec)


select message from msgs_2017_12 where message regexp ('tomy+' OR 'ectomy+' OR 'opera+') and ('anesth*' or 'surg*' OR 'sleep' OR 'doc');
Empty set, 7 warnings (0.00 sec)

mysql> select count(*) from msgs_2018_02 where message regexp  '.*ectomy.*';
+----------+
| count(*) |
+----------+
|      519 |
+----------+
1 row in set (1 min 9.66 sec)

mysql> select count(*) from msgs_2018_02 where message regexp  '\.*ectomy.*';
+----------+
| count(*) |
+----------+
|      519 |
+----------+
1 row in set (1 min 23.78 sec)


mysql> select count(*) from msgs_2018_02 where message regexp  '\.*ectomy.*' and message regexp 'strength';
+----------+
| count(*) |
+----------+
|        1 |
+----------+
1 row in set (1 min 10.26 sec)

mysql> select count(*) from msgs_2018_02 where message regexp  '\.*ectomy.*' and message regexp 'strength';
+----------+
| count(*) |
+----------+
|        1 |
+----------+
1 row in set (1 min 10.26 sec)

mysql> select count(*) from msgs_2018_02 where message regexp  ('\.*ectomy.*' or 'surgery') and message regexp 'strength';
+----------+
| count(*) |
+----------+
|     6418 |
+----------+
1 row in set, 2 warnings (1 min 30.83 sec)


26 April 

mysql> select count(*) from msgs_2018_02 where message regexp  ('\.*ectomy.*' or 'surgery') and message regexp 'strength';
+----------+
| count(*) |
+----------+
|     6418 |
+----------+
1 row in set, 2 warnings (1 min 30.83 sec)


mysql> select count(*) from msgs_2018_02 where message regexp  ('\.*ectomy.*' or 'surgery' or '.*operat.*' or 'repair' or 'hernia' or '.*otomy*.') and message regexp ('kid' or 'child' or 'baby');
+----------+
| count(*) |
+----------+
| 18528451 |
+----------+
1 row in set, 9 warnings (1 min 48.72 sec)

mysql> select count(*) from msgs_2018_02 where message regexp  ('\.*ectomy.*' or 'surgery' or '.*operat.*' or 'repair' or 'hernia' or '.*otomy*.') and message regexp ('kid' or 'child' or 'baby') and message regexp ('.*anesth.*');
+----------+
| count(*) |
+----------+
|       74 |
+----------+
1 row in set, 9 warnings (1 min 53.14 sec)


select message from msgs_2018_02 where message regexp  ('\.*ectomy.*' or '\surgery' or '\.*operat.*' or '\repair' or '\hernia' or '\.*otomy*.') and message regexp ('kid' or 'child' or 'baby' or ) and message regexp ('\.*anesth.*');


12.15 pm
select count(*) from msgs_2018_03 where message regexp ('\.*anesth.*' OR '.*surg.*' OR 'under' OR  'sleep' or '\.*doc.*' or '\.*drug.*' or 'hernia') and message regexp ('\.*tomy.*' OR 'operat.*' OR 'repair' OR 'hernia') and message regexp ('kid' OR 'child' OR 'baby' OR 'my baby' OR 'little' OR 'young');



Important highlights 

RegExp 

( 1 ) AND ( 2 ) AND ( 3 ) 
1: procedure 
2: condition 
3: population