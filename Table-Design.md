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
  `time_zone` varchar(50) DEFAULT NULL,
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