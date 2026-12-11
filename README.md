# Лабораторна робота 4. Мережевий рівень

| Поле | Значення |
|---|---|
| ПІБ |Кириленко Оленксандра Вікторівна |
| Група |ІПЗ 2.01  |
| Ідентифікатор |se-201-10 |
| Дата виконання | 11.12.2026|
| Середовище | GitHub Codespaces |

## Параметри варіанта

| Призначення | Значення |
|---|---|
| Сервер `srv` (завдання 2, 4, 6) | `203.0.113.26` |
| Маршрутизатор `vpn` у вашій мережі | `192.168.28.74` |
| Корпоративна мережа за `vpn` (завдання 3) | `172.23.0.0/16` |
| Вузол `intra` у корпоративній мережі (завдання 3, 6) | `172.23.137.238` |
| Адреси для діагностики (завдання 5) | T1 `192.0.2.190`, T2 `203.0.113.75`, T3 `203.0.113.144`, T4 `203.0.113.88`, T5 `203.0.113.104`, T6 `203.0.113.134` |
| Службова адреса стенда у вашій мережі (у роботі не використовується) | `192.168.28.126` |
<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. Власна адреса і таблиця маршрутів

Вивід кроків 1.1, 1.3 і 1.4:

```
root@pc:/lab/work# ip -br -4 addr
ip route
lo               UNKNOWN        127.0.0.1/8 
eth0@if17        UP             192.168.28.99/26 
default via 192.168.28.65 dev eth0 
192.168.28.64/26 dev eth0 proto kernel scope link src 192.168.28.99
root@pc:/lab/work# ip route get $VPN
ip route get $SRV
ip route get $INTRA
ping -c 2 $VPN
ping -c 2 $SRV
192.168.28.74 dev eth0 src 192.168.28.99 uid 0 
    cache 
203.0.113.26 via 192.168.28.65 dev eth0 src 192.168.28.99 uid 0 
    cache 
172.23.137.238 via 192.168.28.65 dev eth0 src 192.168.28.99 uid 0 
    cache 
PING 192.168.28.74 (192.168.28.74) 56(84) bytes of data.
64 bytes from 192.168.28.74: icmp_seq=1 ttl=64 time=0.096 ms
64 bytes from 192.168.28.74: icmp_seq=2 ttl=64 time=0.083 ms

--- 192.168.28.74 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1057ms
rtt min/avg/max/mdev = 0.083/0.089/0.096/0.006 ms
PING 203.0.113.26 (203.0.113.26) 56(84) bytes of data.
64 bytes from 203.0.113.26: icmp_seq=1 ttl=62 time=0.155 ms
64 bytes from 203.0.113.26: icmp_seq=2 ttl=62 time=0.140 ms

--- 203.0.113.26 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1021ms
rtt min/avg/max/mdev = 0.140/0.147/0.155/0.007 ms
root@pc:/lab/work# lg home addr; lg home route
lg isp addr; lg isp route
lo               UNKNOWN        127.0.0.1/8 
lan0@if9         UP             192.168.28.65/26 
wan0@if13        UP             100.85.203.170/29 
default via 100.85.203.169 dev wan0 
100.85.203.168/29 dev wan0 proto kernel scope link src 100.85.203.170 
192.168.28.64/26 dev lan0 proto kernel scope link src 192.168.28.65 
lo               UNKNOWN        127.0.0.1/8 
dc0@if10         UP             203.0.113.1/24 
cust0@if15       UP             100.85.203.169/29 
100.85.203.168/29 dev cust0 proto kernel scope link src 100.85.203.169 
192.0.2.0/24 via 203.0.113.26 dev dc0 
203.0.113.0/24 dev dc0 proto kernel scope link src 203.0.113.1 
```

Розрахунок для власної адреси (крок 1.2), хід розрахунку:

| Показник | Значення |
|---|---|
| Адреса і префікс `pc` | 192.168.28.99/26  |
| Маска | 255.255.255.192|
| Адреса мережі |192.168.28.64/26  |
| Широкомовна адреса |192.168.28.127 |
| Кількість адрес вузлів | 62|
| Чи належить мережі адреса `vpn` |так |
| Чи належить мережі службова адреса |так |
| Шлюз за замовчуванням | 192.168.28.65|

| Адреса | Маршрут, обраний ядром | Наступний вузол | TTL у відповіді `ping` |
|---|---|---|---|
| `vpn` | 192.168.28.64/26 dev eth0| -  |64 |
| `srv` | default via 192.168.28.65 dev eth0 | 192.168.28.65| — |
| `intra` | default via 192.168.28.65 dev eth0 | 192.168.28.65| — |

| Маршрутизатор | Інтерфейс | Адреса і префікс | Мережа |
|---|---|---|---|
| home | | | |
| home | | | |
| isp | | | |
| isp | | | |

1. Чому для адреси `vpn` у виводі `ip route get` немає слова `via`, а для `srv` є?

2. Відповідь від `vpn` прийшла з TTL 64, від `srv` — з меншим. Скільки маршрутизаторів на шляху відповіді від `srv`? Покажіть розрахунок.

3. Скільки адрес вашої мережі залишаються вільними для нових вузлів? Які зайняті адреси ви врахували?

## Завдання 2. Шлях пакета

Вивід кроків 2.1 і 2.2:

```
root@pc:/lab/work# for t in 1 2 3; do ping -c 1 -W 2 -t $t $SRV | sed -n 2p; done
From 192.168.28.65 icmp_seq=1 Time to live exceeded
From 100.85.203.169 icmp_seq=1 Time to live exceeded
64 bytes from 203.0.113.26: icmp_seq=1 ttl=62 time=0.129 ms
root@pc:/lab/work# traceroute -n $SRV
traceroute to 203.0.113.26 (203.0.113.26), 30 hops max, 60 byte packets
 1  192.168.28.65  0.138 ms  0.043 ms  0.033 ms
 2  100.85.203.169  0.070 ms  0.030 ms  0.021 ms
 3  203.0.113.26  0.050 ms  0.030 ms  0.030 ms

```

| Крок | Адреса з трасування | Маршрутизатор або вузол | Інтерфейс (`lan0`, `wan0`, …) |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

1. Чому на кроці 2 трасування показано адресу `isp` у каналі з `home`, а не його адресу в мережі сервера?

2. Пакет із TTL 3 отримав відповідь від самого сервера, а не повідомлення Time Exceeded. Чому?

3. Маршрутизатор `vpn` перебуває у вашій мережі. Чому його немає в трасуванні до `srv`?

## Завдання 3. Статичний маршрут і перетин підмереж

Вивід кроків 3.1 і 3.2:

```
root@pc:/lab/work# ping -c 2 -W 2 $INTRA
traceroute -n -m 4 $INTRA
PING 172.23.137.238 (172.23.137.238) 56(84) bytes of data.
From 100.85.203.169 icmp_seq=1 Destination Net Unreachable
From 100.85.203.169 icmp_seq=2 Destination Net Unreachable

--- 172.23.137.238 ping statistics ---
2 packets transmitted, 0 received, +2 errors, 100% packet loss, time 1006ms

traceroute to 172.23.137.238 (172.23.137.238), 4 hops max, 60 byte packets
 1  192.168.28.65  0.066 ms  0.016 ms  0.012 ms
 2  * * *
 3  * * *
 4  * * *
root@pc:/lab/work# ip route add 172.23.0.0/16 via $VPN  
ip route
ip route get $INTRA
ping -c 2 $INTRA
traceroute -n $INTRA
curl -s http://$INTRA/
default via 192.168.28.65 dev eth0 
172.23.0.0/16 via 192.168.28.74 dev eth0 
192.168.28.64/26 dev eth0 proto kernel scope link src 192.168.28.99 
172.23.137.238 via 192.168.28.74 dev eth0 src 192.168.28.99 uid 0 
    cache 
PING 172.23.137.238 (172.23.137.238) 56(84) bytes of data.
64 bytes from 172.23.137.238: icmp_seq=1 ttl=63 time=0.117 ms
64 bytes from 172.23.137.238: icmp_seq=2 ttl=63 time=0.113 ms

--- 172.23.137.238 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1026ms
rtt min/avg/max/mdev = 0.113/0.115/0.117/0.002 ms
traceroute to 172.23.137.238 (172.23.137.238), 30 hops max, 60 byte packets
 1  192.168.28.74  0.062 ms  0.013 ms  0.012 ms
 2  172.23.137.238  0.035 ms  0.023 ms  0.038 ms
intra 172.23.137.238

```

Вивід кроку 3.3:

```
root@pc:/lab/work# ip link add ov0 type veth peer name ov1
ip addr add 203.0.113.50/24 dev ov0
ip link set ov0 up; ip link set ov1 up
ip route
ip route get $SRV
ping -c 3 -W 4 $SRV
ping -c 1 $INTRA | sed -n 2p
curl -sS -m 5 http://$SRV/
default via 192.168.28.65 dev eth0 
172.23.0.0/16 via 192.168.28.74 dev eth0 
192.168.28.64/26 dev eth0 proto kernel scope link src 192.168.28.99 
203.0.113.0/24 dev ov0 proto kernel scope link src 203.0.113.50 
203.0.113.26 dev ov0 src 203.0.113.50 uid 0 
    cache 
PING 203.0.113.26 (203.0.113.26) 56(84) bytes of data.
From 203.0.113.50 icmp_seq=1 Destination Host Unreachable
From 203.0.113.50 icmp_seq=2 Destination Host Unreachable
From 203.0.113.50 icmp_seq=3 Destination Host Unreachable

--- 203.0.113.26 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2077ms
pipe 3
64 bytes from 172.23.137.238: icmp_seq=1 ttl=63 time=0.074 ms
curl: (7) Failed to connect to 203.0.113.26 port 80 after 3061 ms: Couldn't connect to server


```

| Показник | До маршруту (3.1) | Після маршруту (3.2) | З інтерфейсом `ov0` (3.3) |
|---|---|---|---|
| Маршрут до `intra` за `ip route get` | | | — |
| Результат `ping` до `intra` | | | |
| Хто надіслав повідомлення ICMP (якщо було) | | | |
| Маршрут до `srv` за `ip route get` | — | — | |
| Результат `ping` до `srv` | — | — | |

Команда додавання маршруту (як виконано):

Адреса, призначена `ov0`, і чому її обрано:

1. Хто надіслав повідомлення Destination Net Unreachable у кроці 3.1? Поясніть за таблицями маршрутів кроку 1.4, чому саме цей вузол.

2. Чому після додавання маршруту трасування до `intra` має два кроки, а TTL відповіді — 63?

3. У кроці 3.3 повідомлення Destination Host Unreachable надійшло з адреси, що належить вашому вузлу. Чому?

4. Чому `srv` став недоступним, а `intra` і решта адрес — ні?

5. Запропонуйте, як повернути доступ до `srv`, не видаляючи `ov0` і не змінюючи його адресу. Яке правило вибору маршруту ви використали?

## Завдання 4. Трансляція адрес

Вивід кроків 4.1 і 4.2:

```
root@pc:/lab/work# curl -s -w "local %{local_ip}:%{local_port}\n" http://$SRV/whoami
lg home conntrack | grep "dport=80 "
client 100.85.203.170:37900
server 203.0.113.26:80
local 192.168.28.99:37900
tcp      6 119 TIME_WAIT src=192.168.28.99 dst=203.0.113.26 sport=37900 dport=80 src=203.0.113.26 dst=100.85.203.170 sport=80 dport=37900 [ASSURED] mark=0 use=1
root@pc:/lab/work# lg home nat
-P PREROUTING ACCEPT
-P INPUT ACCEPT
-P OUTPUT ACCEPT
-P POSTROUTING ACCEPT
-A PREROUTING -i wan0 -p tcp -m tcp --dport 6432 -j DNAT --to-destination 192.168.28.99:6432
-A POSTROUTING -o wan0 -j MASQUERADE

```

Вивід кроку 4.3:

```
root@pc:/lab/work# P=6432
timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2>/dev/null &
sleep 1
timeout 6 nc -l $P > nc1.txt &
timeout 6 nc -l $((P+1)) > nc2.txt &
sleep 0.5
curl -s "http://$SRV/connect?port=$P"
curl -s "http://$SRV/connect?port=$((P+1))"
wait
echo "nc1: $(cat nc1.txt)"; echo "nc2: $(cat nc2.txt)"
cat t4.txt
[1] 110
[2] 113
[3] 114
connect 100.85.203.170:6432: connected
[2]-  Done                    timeout 6 nc -l $P > nc1.txt
connect 100.85.203.170:6433: refused
[1]-  Exit 124                timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2> /dev/null
[3]+  Exit 124                timeout 6 nc -l $((P+1)) > nc2.txt
nc1: srv 5ee7ca5c
nc2: 
20:40:08.737911 IP 203.0.113.26.45134 > 192.168.28.99.6432: Flags [S], seq 4215714907, win 64240, options [mss 1460,sackOK,TS val 971967808 ecr 0,nop,wscale 7], length 0
20:40:08.737925 IP 192.168.28.99.6432 > 203.0.113.26.45134: Flags [S.], seq 1498578573, ack 4215714908, win 65160, options [mss 1460,sackOK,TS val 1405500317 ecr 971967808,nop,wscale 7], length 0

```

| Показник | Значення |
|---|---|
| Адреса і порт клієнта за `curl` (локально) | |
| Адреса і порт клієнта за `srv` | |
| Що змінено при трансляції | |
| Переадресований порт `P` | |
| Результат `/connect` на порт `P` | |
| Рядок, отриманий `nc` на порту `P` | |
| Результат `/connect` на порт `P + 1` | |

Запис таблиці трансляцій з кроку 4.1:

| Четвірка | Адреса відправника | Порт відправника | Адреса одержувача | Порт одержувача |
|---|---|---|---|---|
| Перша | | | | |
| Друга | | | | |

1. Поясніть, що описує кожна з двох четвірок запису і як `home` використовує другу.

2. Сервер з'єднувався з адресою `home`, а в дампі кроку 4.3 сегмент SYN адресовано вашому вузлу. Де і за яким правилом змінено адресу одержувача?

3. Чому з'єднання на порт `P + 1` відхилено, хоча на `pc` цей порт прослуховувався? Який вузол відповів відмовою?

4. Зовнішня адреса `home` належить діапазону 100.64.0.0/10. Що це означає для абонента з такою адресою в реальній мережі?

## Завдання 5. Діагностика за повідомленнями ICMP

Вивід кроку 5.1 (дозволено скоротити повтори однакових рядків `ping`, позначивши пропуск `…`):

```
root@pc:/lab/work# for t in $T1 $T2 $T3 $T4 $T5 $T6; do
  echo "=== $t"
  ping -c 3 -W 4 $t | grep -vE '^$|^PING|^rtt'
  curl -sS -o /dev/null --connect-timeout 5 -m 6 -w 'code=%{http_code} total=%{time_total}\n' http://$t/ 2>&1
  traceroute -n -q 1 -w 1 -m 6 $t | tail -n +2
done
=== 192.0.2.190
From 100.85.203.169 icmp_seq=1 Time to live exceeded
From 100.85.203.169 icmp_seq=2 Time to live exceeded
From 100.85.203.169 icmp_seq=3 Time to live exceeded
--- 192.0.2.190 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2054ms
curl: (7) Failed to connect to 192.0.2.190 port 80 after 0 ms: Couldn't connect to server
code=000 total=0.000320
 1  192.168.28.65  0.057 ms
 2  100.85.203.169  0.036 ms
 3  203.0.113.26  0.034 ms
 4  100.85.203.169  0.025 ms
 5  203.0.113.26  0.026 ms
 6  100.85.203.169  0.027 ms
=== 203.0.113.75
64 bytes from 203.0.113.75: icmp_seq=1 ttl=62 time=0.121 ms
64 bytes from 203.0.113.75: icmp_seq=2 ttl=62 time=0.137 ms
64 bytes from 203.0.113.75: icmp_seq=3 ttl=62 time=0.146 ms
--- 203.0.113.75 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2032ms
code=200 total=0.001333
 1  192.168.28.65  0.071 ms
 2  100.85.203.169  0.034 ms
 3  203.0.113.75  0.034 ms
=== 203.0.113.144
From 100.85.203.169 icmp_seq=1 Packet filtered
From 100.85.203.169 icmp_seq=2 Packet filtered
From 100.85.203.169 icmp_seq=3 Packet filtered
--- 203.0.113.144 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2032ms
curl: (7) Failed to connect to 203.0.113.144 port 80 after 0 ms: Couldn't connect to server
code=000 total=0.000194
 1  192.168.28.65  0.055 ms
 2  100.85.203.169  0.034 ms
 3  100.85.203.169  0.023 ms !X
=== 203.0.113.88
--- 203.0.113.88 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2032ms
curl: (28) Failed to connect to 203.0.113.88 port 80 after 5002 ms: Timeout was reached
code=000 total=5.002598
 1  192.168.28.65  0.081 ms
 2  100.85.203.169  0.055 ms
 3  *
 4  *
 5  *
 6  *
=== 203.0.113.104
--- 203.0.113.104 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2077ms
code=200 total=0.001261
 1  192.168.28.65  0.044 ms
 2  100.85.203.169  0.027 ms
 3  203.0.113.104  0.031 ms
=== 203.0.113.134
From 100.85.203.169 icmp_seq=1 Destination Host Unreachable
From 100.85.203.169 icmp_seq=2 Destination Host Unreachable
From 100.85.203.169 icmp_seq=3 Destination Host Unreachable
--- 203.0.113.134 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2062ms
pipe 3
curl: (7) Failed to connect to 203.0.113.134 port 80 after 3060 ms: Couldn't connect to server
code=000 total=3.059239
 1  192.168.28.65  0.073 ms
 2  100.85.203.169  0.043 ms
 3  *
 4  *
 5  *
 6  *
root@pc:/lab/work# 

```

| Адреса | Результат `ping` | Помилка `curl` і `total` | Останній крок `traceroute` | Хто надіслав ICMP | Спосіб поведінки |
|---|---|---|---|---|---|
| T1 | | | | | |
| T2 | | | | | |
| T3 | | | | | |
| T4 | | | | | |
| T5 | | | | | |
| T6 | | | | | |

Маршрут, що спричиняє петлю (рядок з `lg … route`):

1. Дві адреси не відповідають на `ping` без жодного повідомлення. Як ви розрізнили, яка з них працює, а пакети до якої відкидаються?

2. Чому `curl` отримує відмову від адреси, якої немає в мережі, приблизно через 3 с, а від адреси з фільтрацією — одразу? Що відбувається протягом цих 3 с і на якому вузлі?

3. Для петлі маршрутизації всі повідомлення Time Exceeded у `ping` надходять від одного вузла. Поясніть чому, порахувавши значення TTL на кожному кроці.

4. Для однієї з адрес `traceroute` досягає одержувача, хоча `ping` відповідей не отримує. Чому це можливо? Підказка: чим `traceroute` у Linux перевіряє досягнення одержувача?

## Завдання 6. MTU шляху

Вивід кроків 6.1 і 6.2:

```
root@pc:/lab/work# ping -c 1 -M do -s 1472 $SRV
ip route get $SRV
PING 203.0.113.26 (203.0.113.26) 1472(1500) bytes of data.
From 192.168.28.65 icmp_seq=1 Frag needed and DF set (mtu = 1452)

--- 203.0.113.26 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

203.0.113.26 via 192.168.28.65 dev eth0 src 192.168.28.99 uid 0 
    cache expires 599sec mtu 1452 
root@pc:/lab/work# ping -c 1 -M do -s 1424 $SRV | sed -n 2p
ping -c 1 -M do -s 1425 $SRV
tracepath -n $SRV
1432 bytes from 203.0.113.26: icmp_seq=1 ttl=62 time=0.135 ms
PING 203.0.113.26 (203.0.113.26) 1425(1453) bytes of data.
ping: local error: message too long, mtu=1452

--- 203.0.113.26 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.28.65                                         0.087ms 
 1:  192.168.28.65                                         0.019ms 
 2:  192.168.28.65                                         0.020ms pmtu 1452
 2:  100.85.203.169                                        0.054ms 
 3:  203.0.113.26                                          0.062ms reached
     Resume: pmtu 1452 hops 3 back 3 
root@pc:/lab/work# ping -c 2 -W 1 -M do -s 1472 $INTRA
printf '%s: ' 1400; ping -c 1 -W 1 -M do -s 1400 $INTRA | grep -c 'bytes from'
PING 172.23.137.238 (172.23.137.238) 1472(1500) bytes of data.

--- 172.23.137.238 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1051ms

1400: 0
root@pc:/lab/work# printf '%s: ' 1300; ping -c 1 -W 1 -M do -s 1300 $INTRA | grep -c 'bytes from'
1300: 0
root@pc:/lab/work# printf '%s: ' 1200; ping -c 1 -W 1 -M do -s 1200 $INTRA | grep -c 'bytes from'
1200: 1
root@pc:/lab/work# printf '%s: ' 1250; ping -c 1 -W 1 -M do -s 1250 $INTRA | grep -c 'bytes from'
1250: 1
root@pc:/lab/work# printf '%s: ' 1275; ping -c 1 -W 1 -M do -s 1275 $INTRA | grep -c 'bytes from'
1275: 0
root@pc:/lab/work# printf '%s: ' 1262; ping -c 1 -W 1 -M do -s 1262 $INTRA | grep -c 'bytes from'
1262: 1
root@pc:/lab/work# printf '%s: ' 1268; ping -c 1 -W 1 -M do -s 1268 $INTRA | grep -c 'bytes from'
1268: 1
root@pc:/lab/work# printf '%s: ' 1271; ping -c 1 -W 1 -M do -s 1271 $INTRA | grep -c 'bytes from'
1271: 1
root@pc:/lab/work# printf '%s: ' 1273; ping -c 1 -W 1 -M do -s 1273 $INTRA | grep -c 'bytes from'
1273: 0
root@pc:/lab/work# printf '%s: ' 1272; ping -c 1 -W 1 -M do -s 1272 $INTRA | grep -c 'bytes from'
1272: 1
root@pc:/lab/work# ip route get $INTRA
tracepath -n -m 4 $INTRA
lg vpn link
lg vpn filter
172.23.137.238 via 192.168.28.74 dev eth0 src 192.168.28.99 uid 0 
    cache 
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.28.74                                         0.090ms 
 1:  192.168.28.74                                         0.017ms 
 2:  no reply
 3:  no reply
 4:  no reply
     Too many hops: pmtu 1500
     Resume: pmtu 1500 
lo       mtu 65536  UNKNOWN
corp0    mtu 1300   UP
lan0     mtu 1500   UP
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
-A OUTPUT -p icmp -m icmp --icmp-type 3/4 -j DROP

```

Спроби пошуку межі для `intra`:

| № | Обсяг даних `-s` | Відповідь отримано (1 / 0) |
|---|---|---|
| 1 | 1400 | |
| | | |

| Показник | `srv` | `intra` |
|---|---|---|
| Найбільший обсяг даних, що проходить | | |
| MTU шляху | | |
| Вузол, на якому шлях звужується | | |
| Чи надійшло повідомлення Fragmentation Needed | | |
| Значення `mtu` у `ip route get` після перевірки | | |

Вивід кроків 6.3 і 6.4:

```
root@pc:/lab/work# head -c 1000000 /dev/zero > up.bin
for u in http://$SRV/ http://$INTRA/; do
  curl -sS -m 10 --data-binary @up.bin -w "code=%{http_code} sent=%{size_upload} time=%{time_total}\n" $u
done
srv: received 1000000 bytes
code=200 sent=1000000 time=0.005133
curl: (28) Operation timed out after 10002 milliseconds with 0 bytes received
code=000 sent=65536 time=10.002571
root@pc:/lab/work# ip route change 172.23.0.0/16 via $VPN mtu 1300
ip route
curl -sS -m 10 --data-binary @up.bin -w "code=%{http_code} sent=%{size_upload} time=%{time_total}\n" http://$INTRA/
default via 192.168.28.65 dev eth0 
172.23.0.0/16 via 192.168.28.74 dev eth0 mtu 1300 
192.168.28.64/26 dev eth0 proto kernel scope link src 192.168.28.99 
intra: received 1000000 bytes
code=200 sent=1000000 time=0.002822
root@pc:/lab/work# 



```

1. Яке значення MTU має інтерфейс `home`, через який проходить пакет до `srv`? Підтвердіть виводом `lg`.

2. Чому команда з обсягом `M − 27` не надіслала жодного пакета в мережу, а одразу повідомила про помилку?

3. Чому до `intra` повідомлення Fragmentation Needed не надійшло? Наведіть рядок `lg`, що це пояснює.

4. Канал між `home` і `isp` теж вужчий за 1500 байтів, але надсилання 1 МБ на `srv` у кроці 6.3 вдалося. Чому?

5. Чому обмеження MTU маршруту на `pc` у кроці 6.4 усунуло проблему? Які два способи усунення на маршрутизаторі `vpn` були б кращими і чому?

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <!-- так / ні -->

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | | | |
