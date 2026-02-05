# Instructions to create MTProto proxy


login to the VPS with 443 port

1- installing the requirements:

```bash
sudo apt update
sudo apt install git curl build-essential libssl-dev zlib1g-dev
git clone https://github.com/TelegramMessenger/MTProxy
cd MTProxy
make
```

OR Option B: docker image

```bash
docker run -d -p 443:443 --restart=always --name mtproxy telegrammessenger/proxy:latest

```




```bash
curl -s https://core.telegram.org/getProxySecret -o proxy-secret
curl -s https://core.telegram.org/getProxyConfig -o proxy-multi.conf

```

```bash
head -c 16 /dev/urandom | xxd -ps
```


running the proxy

```bash
find . -type f -name "mtproto-proxy"
```

Optional: if getting error from port 443 since it is priviledged port
```bash
sudo apt install -y libcap2-bin
sudo setcap 'cap_net_bind_service=+ep' ./objs/bin/mtproto-proxy
getcap ./objs/bin/mtproto-proxy
```

PID Errors:

generate ee + 30 Hex 
```bash
head -c 15 /dev/urandom | xxd -ps
```
```bash
cat /proc/sys/kernel/pid_max
sudo sysctl -w kernel.pid_max=65535
```

permanent:
```bash
sudo nano /etc/sysctl.conf
kernel.pid_max = 65535
sudo sysctl -p

```

Runngin the proxy

```bash
./objs/bin/mtproto-proxy \
  -p 8888 \
  -H 443 \
  -S eedb4461d498bd412df33f9082c93538 \
  --aes-pwd proxy-secret proxy-multi.conf
```

creating a sharable link

```txt
https://t.me/proxy?server=141.147.19.30&port=443&secret=eedb4461d498bd412df33f9082c93538
```

checking the proxy








```bash

```


```bash

```


```bash

```


```bash

```



For Oracle cloud shell:
```bash
upload downloaded private key
chmod 400 ssh-key-2024-07-25.key
ssh -i ssh-key-2024-07-25.key ubuntu@130.61.240.155
```






















