**一般TCP通讯**

建立连接：`SYN → SYN+ACK → ACK`

正常断开：`FIN+ACK → ACK → FIN+ACK → ACK`

**Wireshark使用**

捕获指定IP和端口：`host 10.150.4.24 and tcp port 23`