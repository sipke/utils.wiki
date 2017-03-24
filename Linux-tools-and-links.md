### Socat
https://windelbouwman.wordpress.com/2014/06/12/linking-two-serial-ports-with-socat/

`socat -d -d  /dev/ttyUSB0,raw,echo=0,crnl,b115200 /dev/ttyUSB1,raw,echo=0,crnl,b115200`

