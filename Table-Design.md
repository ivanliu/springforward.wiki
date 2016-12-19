## Stock Tables
### Exchanges
| ID        | Name           | Code  | Economy  | Head­quarters | Market cap | Monthly trade volume | Time zone | Open (UTC) | Close (UTC) |
|:-------------:|:-------------:|:-----:|:-------------:|:-------------:|:-----:|:-------------:|:-------------:|:-----:|:-----:|
| 1 | New York Stock Exchange | NYSE | United States | New York | 19,223 | 1,520 | EST/EDT | 14:30 | 21:00 | 
| 2 | NASDAQ | NASDAQ | United States | New York | 6,831 | 1,183 | EST/EDT | 14:30 | 21:00 | 

```shell
mysql> USE sfdata;
mysql> CREATE TABLE `exchanges` (
  `id` int(10) NOT NULL,
  `name` varchar(100) NOT NULL,
  `code` varchar(20) NOT NULL,
  `economy` varchar(50) DEFAULT NULL,
  `headquarters` varchar(50) DEFAULT NULL,
  `market_cap` decimal(15,2) DEFAULT NULL,
  `monthly_trade_volumn` decimal(15,2) DEFAULT NULL,
  `timezone` varchar(50) DEFAULT NULL,
  `open` varchar(50) DEFAULT NULL,
  `close` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`id`) USING BTREE,
  KEY `ix_code` (`code`) USING BTREE
) ENGINE=MyISAM DEFAULT CHARSET=utf8;  
```

### Stocks
| ID        | Ticker           | Name  | Exchange  | Country | Category | 
|:-------------:|:-------------:|:-----:|:-------------:|:-------------:|:-----:|
| 1 | APPL | Apple Inc | 2 | United States | Electronic Equipment | 
| 2 | LNKD | LinkedIn Corporation | 1 | United States | Internet Information Providers | 

```shell
mysql> USE sfdata;
mysql> CREATE TABLE `stocks` (
  `id` int(10) NOT NULL AUTO_INCREMENT,
  `ticker` varchar(50) NOT NULL,
  `name` varchar(100) NOT NULL,
  `exchange` int(10) NOT NULL,
  `country` varchar(100) DEFAULT NULL,
  `category` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`id`) USING BTREE,
  KEY `ix_ticker` (`ticker`) USING BTREE
) ENGINE=MyISAM DEFAULT CHARSET=utf8;  
```

### Examples
```shell
mysql> select s.id, s.ticker, s.name, e.code as exchange, e.economy  from stocks AS s JOIN exchanges AS e ON s.exchange = e.id where s.name like '%Alphabet%';
+------+--------+------------------+----------+---------------+
| id   | ticker | name             | exchange | economy       |
+------+--------+------------------+----------+---------------+
| 1284 | GOOG   | Alphabet Class C | NASDAQ   | United States |
| 1285 | GOOGL  | Alphabet Class A | NASDAQ   | United States |
+------+--------+------------------+----------+---------------+
2 rows in set (0.01 sec)

mysql> select s.id, s.ticker, s.name, e.code as exchange, e.economy  from stocks AS s JOIN exchanges AS e ON s.exchange = e.id where s.name like '%yahoo%';
+------+--------+------------+----------+---------------+
| id   | ticker | name       | exchange | economy       |
+------+--------+------------+----------+---------------+
| 3148 | YHOO   | Yahoo! Inc | NASDAQ   | United States |
+------+--------+------------+----------+---------------+
1 row in set (0.01 sec)

mysql> select s.id, s.ticker, s.name, e.code as exchange, e.economy  from stocks AS s JOIN exchanges AS e ON s.exchange = e.id where s.name like '%china mobile%';
+-------+---------+------------------------------------------------------------+----------+---------------+
| id    | ticker  | name                                                       | exchange | economy       |
+-------+---------+------------------------------------------------------------+----------+---------------+
|  3755 | CHL     | China Mobile [Hong Kong] Ltd                               | NYSE     | United States |
| 13508 | 0941.HK | China Mobile Ltd                                           | HKG      | Hong Kong     |
| 13778 | 1308.HK | Deutsche Bank AG - China Mobile European Warrants Mar 2007 | HKG      | Hong Kong     |
| 13801 | 1340.HK | Fortis Bank S.A./N.V. - China Mobile European Wts Sep 2007 | HKG      | Hong Kong     |
+-------+---------+------------------------------------------------------------+----------+---------------+
4 rows in set (0.01 sec)
```

* Ticker symbols: https://en.wikipedia.org/wiki/Ticker_symbol
* Stock Symbol Codes: http://www.fool.com/FoolFAQ/FoolFAQ0036.htm

### How to get all ticker symbols from Google
```
https://www.google.com/finance?output=json&start=0&num=50000&q=${QUERY_STRING}&restype=company&noIL=1
where QUERY_STRING = urllib.quote('[(exchange == "NASDAQ")]')
```