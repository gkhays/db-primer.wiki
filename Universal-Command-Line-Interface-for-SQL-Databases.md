In addition to pgAdmin, we are using [usql](https://github.com/xo/usql) to illustrate a command line based approach.

## Installation

See the [installation instructions](https://github.com/xo/usql#installing) in the project repository.

## Usage

```bash
usql postgres://postgres@localhost:5432/devices?sslmode=disable
```

### Results

```sql
pg:postgres@localhost:5432/devices=> select * from accesspoint;
 id | essid    | bssid             | vendor                        | channel
----+----------+-------------------+-------------------------------+---------
  1 | HoneyPot | c4:6e:1f:0c:82:03 | TP-LINK TECHNOLOGIES CO. LTD. |       4
  2 | Demo     | 80:2a:a8:5a:fb:2a | Ubiquiti Networks Inc.        |      11
  3 | BELL456  | 44:e9:dd:4f:c2:7a | Sagemcom Broadband SAS        |       6
(3 rows)
```