
### Ignition COunter
```
13500 = 1=Enable 0=Disable
13501 = set value from 0 to integer max value

52104 = Event Only 1:Enable 0:Disable
52100 = Priority  
	0 - Disabled
	1 - Low
	2 - High
	3 - Panic
52101 = Operan
	0 - On Exit
	1 - On Entrance
	2 - On Both
	3 - Monitoring
	4 - On Hysteresis
	5 - On Change
	6 - On Delta Change

setparam 13500:1;13501:0;52100:2;52101:3;52104:0
```

FItur mematikan/hidupkan mesin

```
Matikan fitur immobilizer

setparam 11700:0

matikan mesin dengan perintah
setdigout 1
hidupkan mesin dengan perintah
setdigout 0
```

### Kalibrasi Analog Input

50180:1 Priority = low
50181:3 operand =monitoring
50185:300 Average

setparam 50180:1;50181:3,50185:300

### Interval update
```
10005:60
10055:60
10105:60
10155:60

setparam 10005:60;10055:60;10105:60;10155:60
```

### Setting domain/IP Master
```
setparam 102:0 #disable sleep
setparam 2004:namadomain
setparam 2005:9000
setparam 2006:0     # 0=TCP,1=UDP
###Perintah Gabungan
setparam 2004:namadomain;2005:9000;2006:0;102:0
//komplte
setparam 2004:twingps.com;2005:8012;2006:0;102:0;11700:0;10005:10;10055:10;10105:10;10155:10
``


### Setting domain/IP Backup
```
setparam 2007:namadomain
setparam 2008:9000
setparam 2009:0     # 0=TCP,1=UDP

Kode 2010: Options
1 - Backup
2 - Duplicate
3 - EGTS
contoh setparam 2010:2

<!--EndFragment-->
</body>
</html>
###Perintah Gabungan
setparam 2007:backup.twingps.com;2008:8012;2009:0
``



