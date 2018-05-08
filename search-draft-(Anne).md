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
select count(*) from msgs_2018_03 where message regexp ('\.*anesth.*' or '.*surg.*' or '\.*doc.*' or '\.*drug.*') and message regexp ('\.*tomy.*' or 'operat.*' or 'repair' or 'hernia') and message regexp ('kid' or 'child' or 'baby' or 'little' or 'young');


1220 pm 
select count(*) from msgs_2018_03 where message regexp ('\.*anesth.*' or '.*surg.*' or '\.*doc.*' or '\.*drug.*') and message regexp ('\.*tomy.*' or 'operat.*' or 'repair' or 'hernia') and message regexp ('kid' or 'child' or 'baby' or 'little' or 'young');
+----------+
| count(*) |
+----------+
| 18901849 |
+----------+

1500 
select count(*) from msgs_2018_03 where message regexp ('.*anesth.*' or '.*surg.*' or '.*doc.*' or '.*drug.*') and message regexp ('.*tomy.*' or 'operat.*' or 'repair' or 'hernia') and message regexp ('kid' or 'child' or 'baby' or 'little' or 'young');

select count(*) from msgs_2018_03 where message regexp ('.*anesth.*' or '.*surg.*' or '.*doc.*' or '.*drug.*') and message regexp ('.*tomy.*' or 'operat.*' or 'repair' or 'hernia') and message regexp ('kid' or 'child' or 'baby' or 'little' or 'young');
+----------+
| count(*) |
+----------+
| 18901849 |
+----------+

select count(*) from msgs_2018_03 where message regexp ('.*anesth.*' or '.*surg.*' or '.*doc.*' or '.*drug.*') and message regexp ('.*tomy.*' or 'operat.*' or 'repair' or 'hernia') and message regexp ('kid' or 'child' or 'baby' or 'little' or 'young') and message regexp ('.*hurt.*' or 'pain' or 'vomit.*' or 'puke');

+----------+
| count(*) |
+----------+
| 18901849 |
+----------+

select count(*) from msgs_2018_02 where message regexp  ('\.*ectomy.*' or 'surgery' or '.*operat.*' or 'repair' or 'hernia' or '.*otomy*.') and message regexp ('kid' or 'child' or 'baby') and message regexp ('.*anesth.*' or 'put under');

+----------+
| count(*) |
+----------+
| 18528451 |
+----------+

1600
select count(*) from msgs_2018_02 where message regexp  ('surgery' or '.*operat.*' or '.*otomy*.') and message regexp ('.*anesth.*' or 'put under') and message regexp ('.*hurt.*' or 'pain' or 'vomit.*' or 'puke') limit 100;
+----------+
| count(*) |
+----------+
| 18528451 |
+----------+

select count(*) from msgs_2018_02 where message regexp  ('surgery' or '.*operat.*' or '.*tomy*.') and  message regexp ('hurt.*' or 'pain' or 'vomit.*' or 'puke') and message regexp ('anes.*');
+----------+
| count(*) |
+----------+
|    23762 |
+----------+

select count(*) from msgs_2018_02 where message regexp  ('surgery' or '.*operat.*' or '.*tomy*.') and  message regexp ('hurt.*' or 'pain' or 'vomit.*' or 'puke') and message regexp ('anes.*') and message regexp ('sick');
+----------+
| count(*) |
+----------+
|        4 |
+----------+

1615
select message from msgs_2018_02 where message regexp  ('surgery' or '.*operat.*' or '.*tomy*.') and  message regexp ('hurt.*' or 'pain' or 'vomit.*' or 'puke') and message regexp ('anes.*') and message regexp ('sick');

+------------------------------------------------------------------------------------------------------------------------------------------------+
| message                                                                                                                                        |
+------------------------------------------------------------------------------------------------------------------------------------------------+
| RT @_xovanessaa: if he isn’t really making another disc w Aventura, ima be sick AF https://t.co/jqZPi0dgqm                                     |
| @chrislhayes Any person in Janesville,WI, who still votes for this sick bastard, should be banished from their fami… https://t.co/oEv8bu0Akz   |
| RT @KanesPicks: @AmirN93 @Brian477321 pretty sick of hearing about the premium - if I buy at $5 and it goes to $10 - who gives af about the…   |
| RT @NmktHurricanes: Jeez @mgoeree10 with an absolutely sick goal in the 3rd! Fraser Kirk picks up a shutout & we win 4-0.

With the W we ha…   |
+------------------------------------------------------------------------------------------------------------------------------------------------+
4 rows in set, 7 warnings (1 min 55.91 sec)



27 April 
select message from msgs_2018_02 where message regexp 'anesthesia' limit 100; > 1
select message from msgs_2018_03 where message regexp 'anesthesia' and message regexp 'pain' limit 100; = > 1
select count(*) from msgs_2018_03 where message regexp 'anesthesia' and message regexp 'pain' limit 100;
+----------+
| count(*) |
+----------+
|        5 |
+----------+
+-----------------------------------------------------------------------------------------------------------------------------------------------+
| message                                                                                                                                       |
+-----------------------------------------------------------------------------------------------------------------------------------------------+
| The anesthesia is wearing off my neck. Starting to get more pain. Time to say #goodnight! #boise… https://t.co/UQfexpApo3                     |
| BEST QUOTE I'VE HEARD IN A WHILE:
Ego is the anesthesia that deadens the pain of stupidity - Dr. Rick Rigsby                                  |
| Take note:
"Ego is the anesthesia the deadens the pain of stupidity. Pride is the burden of a foolish person." -Dr. Rick Rigsby               |
| Ego is the anesthesia that dead end the pain of stupidity.                                                                                    |
| Our patient care mission is to provide safe, effective, comprehensive general anesthesia and acute pain management… https://t.co/qLfN06rRLZ   |
+-----------------------------------------------------------------------------------------------------------------------------------------------+

select message from msgs_2018_02 where message regexp 'anesthesia' and message regexp 'pain';


+------------------------------------------------------------------------------------------------------------------------------------------------+
| message                                                                                                                                        |
+------------------------------------------------------------------------------------------------------------------------------------------------+
| RT @PJ_Palits: Being a means to control & manage pain & providing a way to break through emotional numbness. We have self-anesthesia that a…   |
| RT @Dental_Boards: Dentistry iQ: "How dental hygienists can make anesthesia less of a pain." Read more... https://t.co/CDrqqRXK8u              |
| RT @daspainbrain: Effects of propofol anesthesia on the processing of noxious stimuli in the spinal cord and the brain https://t.co/BiuFG6K…   |
| When u get Staples in yo head w/ no anesthesia you can't be real & felt no pain ?                                                              |
| Effects of pregabalin on postoperative pain after hysterectomy under spinal anesthesia with intrathecal morphine: A… https://t.co/Pjb5XCoZQT   |
| Ego is the anesthesia that deadens the pain of stupidity.                                                                                      |
| RT @phpress: If you visit America, a slip, a fall, a broken arm, a visit to the ER, painkillers, anesthesia, setting the bone, the cast and…   |
| "Ego is the anesthesia that deadens the pain of stupidity."                                                                                    |
| RT @danrivermama: Ego is the anesthesia that deadens the pain of stupidity.
#ImpeachTrump #TrumpRussia #TrumpResign #Collusion #resist #GOP…   |
| Oooh boy... the anesthesia is wearing off... I’m starting feel some pain now...                                                                |
+------------------------------------------------------------------------------------------------------------------------------------------------+
10 rows in set (1 min 9.55 sec)

select message from msgs_2018_01 where message regexp 'anesthesia' and message regexp 'pain';

select message from msgs_2018_01 where message regexp 'myringotomy';
Empty set (1 min 9.31 sec)


mysql> select message from msgs_2018_03 where message regexp 'my kid' and message regexp 'surgery';
+------------------------------------------------------------------------------------------------------------------------------------------------+
| message                                                                                                                                        |
+------------------------------------------------------------------------------------------------------------------------------------------------+
| "They had to take her into emergency surgery and get a vein from her leg and build a new artery to keep my kidney i… https://t.co/6qVMIeGJgp   |
| RT @pushforward40: Thank you Twitter family for all your prayers for my kidney donation to my dad. The surgery went well yesterday and now…    |
| my kid had a surgery at middlemore about 8 years ago... I am optimistic that the place hadn't gone completely to hell by then                  |
+------------------------------------------------------------------------------------------------------------------------------------------------+
3 rows in set (1 min 10.14 sec)


Count (surgery and pain) 
select count(*) from msgs_2017_10 where message regexp 'surgery' and message regexp 'pain';
March 2018- 107
February 2018 - 216
Jan 2018 - 142
2017
Jan Feb March April May June July Aug Sept Oct Nov - 121 Dec - 125
2016


8th May 

select message from msgs_2018_03 where message regexp "(baby|anesthesia)";





Important highlights 

RegExp 

( 1 ) AND ( 2 ) AND ( 3 ) 
1: procedure 
2: condition 
3: population