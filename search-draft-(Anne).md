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


Wildcards
1st filter : command AND  
2nd filter: 
3rd filter: