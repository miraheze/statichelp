---
title: Tech:Miscellaneous Wiki Stats
---

This page contains miscellaneous wiki statistics that can be queried via SQL query. The page was originally created by John and the queries were tuned with the help of Southparkfan.

## Historical 

Data originally collected by [NDKilla](https://meta.miraheze.org/wiki/User:NDKilla) and [Reception123](https://meta.miraheze.org/wiki/User:Reception123). As of approximately 2020, updated information (including new information on approved requests) collected by [Reception123](https://meta.miraheze.org/wiki/User:Reception123).

This data is collected in the capacity of a system administrator and no data being revealed is considered private or sensitive. Therefore reusing anything on this page is fair game with or without credit to myself.

Please note that the number of requests is nowhere near the actual number of wikis due to deletion, denied requests and spam. (Reception123)

Other statistics can be found on [this page](https://meta.miraheze.org/wiki/User:Reception123/temp_stats) temporarily.

## General Statistics 

| +Stats |
| **All wikis** | `{{ {{TOTALNUMBEROFWIKIS}} }}` |
| **Private wikis** | `{{ {{NUMBEROFPRIVATEWIKIS}} }}` |
| **Active wikis** | `{{ {{NUMBEROFACTIVEWIKIS}} }}` |
| **Inactive wikis** | `{{ {{NUMBEROFINACTIVEWIKIS}} }}` |
| **Closed wikis** | `{{ {{NUMBEROFCLOSEDWIKIS}} }}` |
| **Deleted wikis** (*see note*) | [{{NUMBEROFDELETEDWIKIS}}](https://meta.miraheze.org/wiki/Special:DeletedWikis) |
| **Permanently deleted wikis** ((since 2020)) | [30723](https://meta.miraheze.org/wiki/phorge:P613) |
| **Custom domain wikis** | `{{ {{NUMBEROFCUSTOMDOMAINS}} }}` |
| **DP exempt wikis** | `{{ {{NUMBEROFINACTIVITYEXEMPTWIKIS}} }}` |

*NOTE*: Deleted wikis refers to wikis that are marked as deleted and are *waiting to be* permanently deleted. The number does **not** indicate the total number of wikis that have been deleted.

---

## Wiki request status per month 

See also [Data:Monthly wiki requests.chart](https://meta.miraheze.org/wiki/Data:Monthly_wiki_requests.chart).

| + |
| Month | Approved | Declined | Abandoned | Total requests | % approved | AI approved | % AI approved |
| --- | --- | --- | --- | --- | --- | --- | --- |
| November 2026 (*partial)* | 1707 | 331 | 316 | 2425 | 70% | 1337 | 55.13% |
| October 2026 | 1703 | 391 | 410 | 2506 | 68% | 1320 | 52.67% |
| September 2026 | 1715 | 310 | 377 | 2403 | 71% | 1263 | 52.56% |
| August 2026 | 1914 | 347 | 380 | 2698 | 71% | 1291 | 47.85% |
| July 2026 | 1728 | 255 | 348 | 2388 | 72% | 1279 | 53.56% |
| June 2026 | 1570 | 296 | 387 | 2253 | 73% | 947 | 42.03% |
| May 2026 | 1623 | 274 | 311 | 2208 | 74% | 1106 | 50.09% |
| April 2026 | 1522 | 541 | - | 2064 | 74% | 957 | 46.37% |
| March 2026 | 1566 | 585 | - | 2151 | 73% | 1113 | 51.74% |
| February 2026 | 1422 | 447 | - | 1903 | 75% | 979 | 51.45% |
| January 2026 | 1516 | 492 | - | 2009 | 75% | 976 | 48.58% |
| December 2025 | 1330 | 457 | - | 1787 | 74% | 953 | 53.33% |
| November 2025 | 1259 | 438 | - | 1697 | 74% | 894 | 52.68% |
| October 2025 | 1207 | 553 | - | 1760 | 69% | 690 | 39.20% |
| September 2025 | 1132 | 527 | - | 1659 | 68% | 780 | 47.02% |
| August 2025 | 1274 | 482 | - | 1756 | 73% | 973 | 55.41% |
| July 2025 | 1321 | 384 | - | 1705 | 77% | 1121 | 65.75% |
| June 2025 | 1168 | 257 | - | 1446 | 82% | 1079 | 74.62% |
| May 2025 | 1245 | 313 | - | 1622 | 80% | 935 | 57.64% |
| April 2025 | 1129 | 353 | - | 1482 | 76% | 894 | 60.32% |
| March 2025 | 1061 | 452 | - | 1513 | 70% | 835 | 55.19% |
| February 2025 | 965 | 334 | - | 1299 | 73% | 991 | 76.29% |
| January 2025 | 871 | 299 | - | 1170 | 74% | - | |
| December 2024 | 950 | 245 | - | 1195 | 79% | - | |
| November 2024 | 809 | 256 | - | 1065 | 75% | - | |
| October 2024 | 857 | 301 | - | 1158 | 74% | - | |
| September 2024 | 664 | 432 | - | 1096 | 60% | - | |

## Raw wiki creation data 

First, let's see how many wiki requests there were at the time I collected the data.
**Date collected: 2 December 2026** (Reception123)
```
MariaDB [metawiki]> SELECT COUNT(*) FROM cw_requests;
+----------+
| COUNT(*) |
+----------+
|    97289 |
+----------+
```

Now let's associated user_ids with the last person who commented. This in general gives a fair estimate and is the best we have. Therefore the value can be expected to be plus or minus a few.

~~**For all wiki requests**~~
```
MariaDB [metawiki]> SELECT user.user_name, COUNT(*) as COUNT FROM cw_requests JOIN user ON cw_requests.cw_status_comment_user = user.user_id GROUP BY cw_requests.cw_status_comment_user ORDER BY COUNT DESC;
'''Last updated: 24 August 2018''' (''OUTDATED!'')

+-------------------+-------+
| user_name         | COUNT |
+-------------------+-------+
| Reception123      |  1773 |
| Void              |   656 |
| AlvaroMolina      |   533 |
| MacFan4000        |   487 |
| TriX              |   431 |
| John              |   224 |
| Southparkfan      |   120 |
| CnocBride         |   102 |
| Revi              |    93 |
| NDKilla           |    79 |
| Wiki1776          |    70 |
| SleepyMode        |    60 |
| Videojeux4        |    54 |
| Sau226            |    42 |
| Zppix             |    38 |
| ItsPugle          |    35 |
| Lawrence-Prairies |    33 |
| GOTILON           |    29 |
| Samuel            |    17 |
| XOF               |    12 |
| Corey             |    11 |
| Sammy             |     9 |
| Paladox           |     6 |
| There'sNoTime     |     6 |
| Labster           |     2 |
| Guy vandegrift    |     1 |
+-------------------+-------+
```

~~**For approved wiki requests**~~
```
MariaDB [metawiki]> SELECT user.user_name, COUNT(*) as COUNT FROM cw_requests JOIN user ON cw_requests.cw_status_comment_user = user.user_id WHERE cw_requests.cw_status="approved"  GROUP BY cw_requests.cw_status_comment_user ORDER BY COUNT DESC;
'''Last updated: 24 August 2018''' (''OUTDATED!'')

+-------------------+-------+
| user_name         | COUNT |
+-------------------+-------+
| Reception123      |  1548 |
| AlvaroMolina      |   443 |
| Void              |   425 |
| TriX              |   412 |
| MacFan4000        |   409 |
| John              |   177 |
| Southparkfan      |   105 |
| Revi              |    80 |
| CnocBride         |    74 |
| NDKilla           |    70 |
| Wiki1776          |    60 |
| Videojeux4        |    40 |
| Sau226            |    35 |
| Zppix             |    28 |
| SleepyMode        |    26 |
| Lawrence-Prairies |    25 |
| ItsPugle          |    25 |
| GOTILON           |    24 |
| Samuel            |    17 |
| XOF               |    12 |
| Corey             |    11 |
| Sammy             |     9 |
| There'sNoTime     |     6 |
| Paladox           |     3 |
| Labster           |     1 |
+-------------------+-------+
```

#### For wikis created

```
MariaDB [metawiki]> select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'createwiki' group by log_actor order by count desc;
+-----------------------------------------------+-------+
| actor_name                                    | count |
+-----------------------------------------------+-------+
| CreateWiki AI                                 | 22795 |
| MirahezeGDPR 2a5b022c87c3a6a1efb338a29bca2ba2 |  6014 |
| Jph2                                          |  3930 |
| NotAracham                                    |  3929 |
| Reception123                                  |  3864 |
| Arawynn                                       |  3143 |
| DarkMatterMan4500                             |  2577 |
| Agent Isai                                    |  2087 |
| Rodejong                                      |  2076 |
| Doug                                          |  1887 |
| Subwayfares                                   |  1877 |
| Void                                          |  1737 |
| é–‹æ‹“è€…                                     |  1411 |
| Chrs                                          |  1335 |
| Waki285                                       |  1182 |
| Redmin                                        |  1161 |
| MirahezeGDPR ed559456ed959f58dfc14364b317b1b8 |   726 |
| Zppix                                         |   624 |
| Raidarr                                       |   598 |
| BrandonWM                                     |   523 |
| Examknow                                      |   517 |
| AlvaroMolina                                  |   478 |
| Amanda Catherine                              |   447 |
| RhinosF1                                      |   444 |
| MirahezeGDPR a51581232c7cc84ec1a32c40d8489548 |   440 |
| MacFan4000                                    |   424 |
| MrJaroslavik                                  |   392 |
| TriX                                          |   389 |
| Hispano76                                     |   354 |
| SA 13 Bro                                     |   234 |
| John                                          |   230 |
| Paladox                                       |   214 |
| CnocBride                                     |   193 |
| Southparkfan                                  |   158 |
| Msnhinet8                                     |   128 |
| TBCtableEX                                    |   114 |
| GOTILON                                       |   109 |
| Guy vandegrift                                |   104 |
| Revi                                          |   103 |
| Ratekreel                                     |    97 |
| HeartsDo                                      |    94 |
| HispanoBOT                                    |    93 |
| Sakurababochka                                |    87 |
| NDKilla                                       |    84 |
| Bonnedav                                      |    76 |
| Cmg                                           |    75 |
| Sau226                                        |    63 |
| Pisces                                        |    63 |
| Zeus                                          |    62 |
| Centrist16                                    |    52 |
| Megacane                                      |    51 |
| PixDeVl                                       |    46 |
| Bongo Cat                                     |    44 |
| Cy                                            |    44 |
| Universal Omega                               |    43 |
| Amanda Uranium-Explosion                      |    42 |
| 1108-Kiju                                     |    41 |
| Sario528                                      |    34 |
| Aeywoo                                        |    33 |
| Lawrence-Prairies                             |    27 |
| CircleyDoesExtracter                          |    26 |
| LegoMaster                                    |    26 |
| GDPRAccount                                   |    25 |
| SleepyMode                                    |    24 |
| Gustave London                                |    22 |
| OrangeStar                                    |    21 |
| Furricane                                     |    20 |
| Fungster                                      |    17 |
| Samuel                                        |    17 |
| ã‚·ãƒ¥ãƒ´ã‚¡ãƒ«ãƒ„                            |    16 |
| Pkbwcgs                                       |    14 |
| Bunnypranav                                   |    14 |
| Corey                                         |    14 |
| XOF                                           |    12 |
| Wolf                                          |    11 |
| CoolieCoolster                                |    11 |
| Sammy                                         |    11 |
| OlegCinema                                    |    10 |
| PetraMagna (Miraheze)                         |     8 |
| Eduaddad                                      |     7 |
| TheresNoTime                                  |     6 |
| ãã‚‰ãŸã“                                  |     5 |
| Alex (Miraheze)                               |     5 |
| Avengium                                      |     4 |
| CreateWiki Extension                          |     3 |
| Integer                                       |     3 |
| Labster                                       |     1 |
| Jenny (Miraheze)                              |     1 |
| Example4                                      |     1 |
| SomeRandomDeveloper (Miraheze)                |     1 |
+-----------------------------------------------+-------+
90 rows in set (0.619 sec)
```

#### For wikis created between 2024-2026

Proposed alternate script:
```
select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'createwiki' and LEFT(log_timestamp,4) BETWEEN '2024' AND '2026' group by log_actor order by count desc;

+-----------------------------------------------+-------+
| actor_name                                    | count |
+-----------------------------------------------+-------+
| CreateWiki AI                                 | 22795 |
| Arawynn                                       |  3143 |
| NotAracham                                    |  2860 |
| Jph2                                          |  2601 |
| Rodejong                                      |  2076 |
| Subwayfares                                   |  1877 |
| Reception123                                  |  1546 |
| Waki285                                       |  1150 |
| MirahezeGDPR 2a5b022c87c3a6a1efb338a29bca2ba2 |   619 |
| BrandonWM                                     |   523 |
| Chrs                                          |   488 |
| Redmin                                        |   249 |
| Agent Isai                                    |   118 |
| Raidarr                                       |   100 |
| Sakurababochka                                |    87 |
| Pisces                                        |    63 |
| Zeus                                          |    62 |
| PixDeVl                                       |    46 |
| Universal Omega                               |    43 |
| Amanda Uranium-Explosion                      |    42 |
| 1108-Kiju                                     |    41 |
| Aeywoo                                        |    33 |
| OrangeStar                                    |    21 |
| Bunnypranav                                   |    14 |
| Zppix                                         |     9 |
| PetraMagna (Miraheze)                         |     8 |
| Alex (Miraheze)                               |     5 |
| CreateWiki Extension                          |     3 |
| Jenny (Miraheze)                              |     1 |
| SomeRandomDeveloper (Miraheze)                |     1 |
+-----------------------------------------------+-------+
30 rows in set (0.246 sec)
```

#### For wikis declined between 2024-2026

NOTE: **Prior to 2 April 2024, decline was generally used instead of 'needs more details' or 'abandoned**
```
MariaDB [metawiki]> select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'requestdecline' and LEFT(log_timestamp,4) BETWEEN '2024' AND '2026' group by log_actor order by count desc;

+-----------------------------------------------+-------+
| actor_name                                    | count |
+-----------------------------------------------+-------+
| Jph2                                          |  7479 |
| Rodejong                                      |  3561 |
| CreateWiki AI                                 |  2270 |
| NotAracham                                    |  1195 |
| Arawynn                                       |  1170 |
| Waki285                                       |   407 |
| BrandonWM                                     |   339 |
| Redmin                                        |   230 |
| Reception123                                  |   186 |
| MirahezeGDPR 2a5b022c87c3a6a1efb338a29bca2ba2 |   181 |
| Amanda Uranium-Explosion                      |   164 |
| Zeus                                          |   125 |
| Chrs                                          |    95 |
| Subwayfares                                   |    83 |
| Sakurababochka                                |    79 |
| Agent Isai                                    |    55 |
| 1108-Kiju                                     |    38 |
| Pisces                                        |    38 |
| Raidarr                                       |    33 |
| Zppix                                         |    31 |
| Aeywoo                                        |    29 |
| PixDeVl                                       |    23 |
| Bunnypranav                                   |     7 |
| OrangeStar                                    |     6 |
| Skye                                          |     1 |
| Universal Omega                               |     1 |
+-----------------------------------------------+-------+
26 rows in set (0.157 sec)
```

#### For wikis created between 2022-2024

Proposed alternate script:
```
select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'createwiki' and LEFT(log_timestamp,4) BETWEEN '2022' AND '2024' group by log_actor order by count desc;
```
 --[NotAracham](https://meta.miraheze.org/wiki/m:User:NotAracham) ([talk](https://meta.miraheze.org/wiki/m:User_talk:NotAracham) • [contribs](https://meta.miraheze.org/wiki/m:Special:Contributions/NotAracham) • [global](https://meta.miraheze.org/wiki/m:Special:CentralAuth/NotAracham)) 17:08, 16 March 2023 (UTC)

```
select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'createwiki' and (log_timestamp like '2022%') group by log_actor order by count desc;
+-----------------------------------------------+-------+
| actor_name                                    | count |
+-----------------------------------------------+-------+
| Tali64Â³                                      |  6014 |
| Jph2                                          |  2834 |
| NotAracham                                    |  1459 |
| Reception123                                  |  1455 |
| DarkMatterMan4500                             |  1255 |
| Agent Isai                                    |  1251 |
| Rodejong                                      |  1251 |
| Subwayfares                                   |  1222 |
| Waki285                                       |  1041 |
| Chrs                                          |   631 |
| Redmin                                        |   594 |
| Raidarr                                       |   489 |
| BrandonWM                                     |   465 |
| MirahezeGDPR                                  |   450 |
| MirahezeGDPR                                  |   292 |
| Zppix                                         |   262 |
| Void                                          |   135 |
| Doug                                          |    73 |
| Hispano76                                     |    66 |
| Pisces                                        |    63 |
| Zeus                                          |    47 |
| Bongo Cat                                     |    44 |
| Ratekreel                                     |    43 |
| 1108-Kiju                                     |    38 |
| Universal Omega                               |    22 |
| OrangeStar                                    |    21 |
| PixDeVl                                       |    20 |
| Msnhinet8                                     |    20 |
| Sario528                                      |     6 |
| Alex (Miraheze)                               |     5 |
| RhinosF1                                      |     5 |
| CreateWiki Extension                          |     3 |
| Avengium                                      |     2 |
| ã‚·ãƒ¥ãƒ´ã‚¡ãƒ«ãƒ„                            |     2 |
| John                                          |     1 |
+-----------------------------------------------+-------+
35 rows in set (0.122 sec)
```

#### For wikis created between 2019-2021

```
MariaDB [metawiki]> select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'createwiki' and (log_timestamp like '2021%' or log_timestamp like '2020%' or log_timestamp like '2019%' or log_timestamp like '2019%') group by log_actor order by count desc;
+-----------------------------------------+-------+
| actor_name                              | count |
+-----------------------------------------+-------+
| Dmehus                                  |  1814 |
| DarkMatterMan4500                       |  1322 |
| é–‹æ‹“è€…                               |  1144 |
| Agent Isai                              |   795 |
| Void                                    |   772 |
| Redmin                                  |   534 |
| Examknow                                |   517 |
| Reception123                            |   477 |
| Amanda Catherine                        |   447 |
| RhinosF1                                |   439 |
| MrJaroslavik                            |   392 |
| Zppix                                   |   309 |
| Universal Omega                         |   276 |
| Hispano76                               |   258 |
| SA 13 Bro                               |   234 |
| Chrs                                    |   216 |
| Naleksuh                                |   148 |
| TBCtableEX                              |   114 |
| Paladox                                 |    96 |
| Raidarr                                 |    85 |
| Msnhinet8                               |    77 |
| Bonnedav                                |    76 |
| Cmg                                     |    75 |
| Startus                                 |    54 |
| Hypercane                               |    51 |
| John                                    |    35 |
| Waki285                                 |    32 |
| Sario528                                |    28 |
| HeartsDo                                |    26 |
| CircleyDoesExtracter                    |    26 |
| LegoMaster                              |    26 |
| Gustave London                          |    22 |
| Furricane                               |    20 |
| Fungster                                |    17 |
| CnocBride                               |    16 |
| ã‚·ãƒ¥ãƒ´ã‚¡ãƒ«ãƒ„                      |    14 |
| Southparkfan                            |    12 |
| Wolf                                    |    11 |
| Eduaddad                                |     7 |
| Revi                                    |     6 |
| AlvaroMolina                            |     5 |
| ãã‚‰ãŸã“                            |     5 |
| MacFan4000                              |     4 |
| Cy                                      |     3 |
| Integer                                 |     3 |
| Avengium                                |     2 |
| NDKilla                                 |     1 |
| Pkbwcgs                                 |     1 |
+-----------------------------------------+-------+
48 rows in set (0.288 sec)
```

#### For wikis declined between 2022-2024

NOTE: **Prior to 2 April 2024, decline was generally used instead of 'needs more details'**
```
MariaDB [metawiki]> select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'requestdecline' and LEFT(log_timestamp,4) BETWEEN '2022' AND '2024' group by log_actor order by count desc;

+-----------------------------------------------+-------+
| actor_name                                    | count |
+-----------------------------------------------+-------+
| Jph2                                          |  4776 |
| Tali64Â³                                      |  2091 |
| Agent Isai                                    |  1597 |
| Rodejong                                      |  1164 |
| DarkMatterMan4500                             |   866 |
| NotAracham                                    |   790 |
| Redmin                                        |   419 |
| Waki285                                       |   351 |
| BrandonWM                                     |   317 |
| Chrs                                          |   290 |
| Reception123                                  |   221 |
| Zppix                                         |   163 |
| Raidarr                                       |   138 |
| Zeus                                          |   114 |
| Ratekreel                                     |    69 |
| Doug                                          |    62 |
| MirahezeGDPR                                  |    57 |
| MirahezeGDPR                                  |    50 |
| Subwayfares                                   |    44 |
| Pisces                                        |    38 |
| Void                                          |    35 |
| 1108-Kiju                                     |    35 |
| Bongo Cat                                     |    16 |
| PixDeVl                                       |    14 |
| Hispano76                                     |     7 |
| OrangeStar                                    |     6 |
| RhinosF1                                      |     4 |
| Msnhinet8                                     |     2 |
| HeartsDo                                      |     2 |
| Amanda Catherine                              |     1 |
| Avengium                                      |     1 |
+-----------------------------------------------+-------+
31 rows in set (2.430 sec)
```

#### For wikis where more details were requested between 2022-2024

NOTE: **Only applies starting 2 April 2024. Overlaps with later approvals/declines!**
```
MariaDB [metawiki]> select actor_name, count(*) as count from logging join actor on actor_id = log_actor where log_type = 'farmer' and log_action = 'requestmoredetails' and LEFT(log_timestamp,4) BETWEEN '2022' AND '2024' group by log_actor order by count desc;
+--------------+-------+
| actor_name   | count |
+--------------+-------+
| Rodejong     |  2095 |
| Waki285      |  1511 |
| Jph2         |  1155 |
| Reception123 |   324 |
| Redmin       |    80 |
| NotAracham   |    57 |
| BrandonWM    |    34 |
| Zeus         |    11 |
| PixDeVl      |    11 |
| Agent Isai   |     9 |
| 1108-Kiju    |     9 |
| Pisces       |     8 |
| Raidarr      |     5 |
| Zppix        |     3 |
+--------------+-------+
```

#### Wikis by languages

```
MariaDB [mhglobal]> SELECT wiki_language, COUNT(*) as COUNT FROM cw_wikis GROUP BY wiki_language ORDER BY COUNT DESC;
+---------------+-------+
| wiki_language | COUNT |
+---------------+-------+
| en            | 27208 |
| es            |   900 |
| ru            |   843 |
| ja            |   829 |
| fr            |   686 |
| pt-br         |   614 |
| de            |   474 |
| zh-cn         |   377 |
| zh            |   324 |
| zh-hans       |   321 |
| pl            |   284 |
| it            |   278 |
| ko            |   244 |
| es-419        |   219 |
| en-gb         |   164 |
| tr            |   131 |
| id            |   127 |
| vi            |   110 |
| uk            |    85 |
| zh-tw         |    77 |
| cs            |    64 |
| pt            |    62 |
| nl            |    60 |
| he            |    54 |
| ar            |    50 |
| zh-hant       |    49 |
| th            |    45 |
| en-ca         |    37 |
| es-formal     |    35 |
| hu            |    33 |
| fi            |    32 |
| sv            |    29 |
| bn            |    28 |
| ca            |    22 |
| fa            |    21 |
| ro            |    18 |
| de-at         |    17 |
| no            |    17 |
| da            |    16 |
| el            |    15 |
| de-formal     |    13 |
| sk            |    11 |
| de-ch         |    10 |
| zh-hk         |    10 |
| lt            |     9 |
| bg            |     9 |
| nb            |     7 |
| et            |     5 |
| hr            |     5 |
| be            |     4 |
| is            |     4 |
| lv            |     4 |
| hi            |     4 |
| hy            |     4 |
| ms            |     4 |
| sr            |     4 |
| ang           |     3 |
| sr-ec         |     3 |
| ka            |     3 |
| hu-formal     |     3 |
| zh-classical  |     3 |
| ml            |     3 |
| tl            |     3 |
| sr-el         |     3 |
| frc           |     3 |
| eo            |     3 |
| nl-informal   |     3 |
| hak-hans      |     2 |
| rue           |     2 |
| my            |     2 |
| ie            |     2 |
| isv-latn      |     2 |
| az            |     2 |
| acm           |     2 |
| rsk           |     2 |
| gl            |     2 |
| gan-hans      |     2 |
| la            |     2 |
| si            |     2 |
| arz           |     2 |
| sl            |     2 |
| jbo           |     1 |
| grc           |     1 |
| crh-cyrl      |     1 |
| sw            |     1 |
| fur           |     1 |
| zh-my         |     1 |
| simple        |     1 |
| bpy           |     1 |
| lad           |     1 |
| mrh           |     1 |
| zh-yue        |     1 |
| ia            |     1 |
| szl           |     1 |
| wa            |     1 |
| as            |     1 |
| lfn           |     1 |
| bs            |     1 |
| chn           |     1 |
| syl           |     1 |
| tok           |     1 |
| oc            |     1 |
| sq            |     1 |
| sah           |     1 |
| so            |     1 |
| ta            |     1 |
| kk            |     1 |
| frp           |     1 |
| am            |     1 |
| nan-hant      |     1 |
| isv           |     1 |
| ht            |     1 |
| zh-sg         |     1 |
| vmf           |     1 |
| sh-cyrl       |     1 |
| ab            |     1 |
| br            |     1 |
| ti            |     1 |
| zgh           |     1 |
| tg            |     1 |
| zh-mo         |     1 |
| gu            |     1 |
| dtp           |     1 |
| mn            |     1 |
| bar           |     1 |
| bbc           |     1 |
| fy            |     1 |
| prg           |     1 |
| kw            |     1 |
| lzh           |     1 |
| ko-kp         |     1 |
+---------------+-------+
131 rows in set (0.048 sec)
```

#### Wikis by categories

```
MariaDB [mhglobal]> SELECT wiki_category, COUNT(*) as COUNT FROM cw_wikis GROUP BY wiki_category ORDER BY COUNT DESC;
+-----------------+-------+
| wiki_category   | COUNT |
+-----------------+-------+
| gaming          | 10404 |
| fantasy         |  4009 |
| fandom          |  3585 |
| uncategorised   |  2897 |
| entertainment   |  1937 |
| literature      |  1848 |
| community       |  1388 |
| private         |  1315 |
| history         |  1012 |
| education       |   984 |
| music           |   707 |
| software        |   668 |
| politics        |   631 |
| sport           |   457 |
| humour          |   443 |
| science         |   359 |
| langling        |   345 |
| military        |   315 |
| geography       |   314 |
| artarc          |   282 |
| songcontest     |   260 |
| electronics     |   169 |
| media           |   162 |
| religion        |   162 |
| leisure         |   159 |
| businessfinance |   112 |
| medical         |   110 |
| automotive      |   105 |
| podcast         |    71 |
|                 |     7 |
+-----------------+-------+
30 rows in set (0.076 sec)
```

----
**[Go to Source &rarr;](https://meta.miraheze.org/wiki/Tech:Miscellaneous_Wiki_Stats)**