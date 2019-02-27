`tcpdump -I wlan0 -s0 -w - | nc -l -p 12345`

`adb forward tcp: 12345`

`nc localhost 12345 | wireshark -k -S -I -`