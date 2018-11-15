1. ssh tunnel 

```
ssh -D localport remote_host
```

2. polipo

```
# on unbuntu
sudo apt-get install polipo
```

3. edit polipo config and restart

the config file path is ```/etc/polipo/config```

```
# This file only needs to list configuration variables that deviate
# from the default values.  See /usr/share/doc/polipo/examples/config.sample
# and "polipo -v" for variables you can tweak and further information.

logSyslog = true
logFile = /var/log/polipo/polipo.log

proxyAddress = "0.0.0.0"

socksParentProxy = "127.0.0.1:{localport}" # <- change to ssh tunnel local port
socksProxyType = socks5

chunkHighMark = 50331648
objectHighMark = 16384

serverMaxSlots = 64
serverSlots = 16
serverSlots1 = 32
```
then restart polipo
```
sudo service polipo restart
```

4. http_proxy and https_proxy

```
# polipo port is 8123
export http_proxy="http://127.0.0.1:8123"
export https_proxy="http://127.0.0.1:8123"
```