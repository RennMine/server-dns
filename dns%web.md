# DNS example.test ke web server

DNS `example.test` di lab ini dijawab oleh BIND. Server DNS di `192.168.10.10`, web server di `192.168.10.20`, gateway keduanya `192.168.10.1`. Laptop di `192.168.40.253` memakai DNS MikroTik `192.168.40.1`. MikroTik meneruskan pertanyaan ke BIND, tanpa menyimpan nama `example.test` sendiri.

## 1. Buat 2 CT Ubuntu

Buat dua CT di Proxmox, satu jaringan dengan gateway `192.168.10.1`.

| CT | IP | Isi |
|---|---|---|
| DNS | `192.168.10.10/24` | BIND |
| Web | `192.168.10.20/24` | Apache |

Gateway kedua CT: `192.168.10.1`. Cek dari masing-masing CT:

```bash
ping -c 2 192.168.10.1
```

## 2. Konfigurasi BIND di CT DNS 192.168.10.10  
  ## Install bind9  
    sudo apt update  
    sudo apt install bind9 bind9utils bind9-doc -y  
  ## Edit file di /etc/bind/named.conf.options pakai nano  
    nano /etc/bind/named.conf.options  
hapus semuanya lalu isi:
```bind
acl lab {
    127.0.0.0/8;
    192.168.10.0/24;
};

options {
    directory "/var/cache/bind";
    recursion yes;
    allow-query { lab; };
    allow-recursion { lab; };
    listen-on port 53 { any; };
    listen-on-v6 { none; };
    forwarders {
        1.1.1.1;
        8.8.8.8;
    };
    forward only;
    dnssec-validation no;
};
```
  ## Edit file di /etc/bind/named.conf.local 
    nano /etc/bind/named.conf.local
isi:
```bind
zone "example.test" {
    type master;
    file "/etc/bind/db.example.test";
};

zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.10";
};
```

Zona reverse untuk jaringan `192.168.10.0/24` namanya `10.168.192.in-addr.arpa`.

  ## Edit file di /etc/bind/db.example.test
    nano/etc/bind/db.example.test
isi:
```bind
$TTL 300
@   IN SOA ns1.example.test. admin.example.test. (
        2026111801
        3600
        600
        604800
        300 )
;
@   IN NS  ns1.example.test.
ns1 IN A   192.168.10.10
@   IN A   192.168.10.20
www IN A   192.168.10.20
```

  ## Edit file di /etc/bind/db.192.168.10
    nano /etc/bind/db.192.168.10
isi:
```bind
$TTL 300
@  IN SOA ns1.example.test. admin.example.test. (
       2026111801
       3600
       600
       604800
       300 )
;
@   IN NS  ns1.example.test.
10  IN PTR ns1.example.test.
20  IN PTR www.example.test.
```
## Ketik ajalah satu" puyeng gua jelasinnya
    sudo chown root:bind /etc/bind/db.example.test /etc/bind/db.192.168.10  
    sudo chmod 644 /etc/bind/db.example.test /etc/bind/db.192.168.10  
    sudo named-checkconf  
    sudo named-checkzone example.test /etc/bind/db.example.test  
    sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/db.192.168.10  
    sudo systemctl enable --now named  
    sudo systemctl restart bind9  

`named-checkconf` yang bersih tidak mencetak apa-apa.
`named-checkzone` harus menulis `OK`.

```bash
    dig @127.0.0.1 www.example.test
    dig @127.0.0.1 -x 192.168.10.20
```

Jawaban pertama `192.168.10.20`. Jawaban kedua `www.example.test`.

## 3. Konfigurasi Apache2 di 192.168.10.20
## Install apache2
    sudo apt update  
    sudo apt install apache2 -y  
    echo "Semangat buat kamu yang sedang mengalami hari yang sulit :3" | sudo tee /var/www/html/index.html  

## Edit file di /etc/apache2/sites-available/example.test.conf
    nano /etc/apache2/sites-available/example.test.conf
isi:
```apache
<VirtualHost *:80>
    ServerName www.example.test
    ServerAlias example.test
    DocumentRoot /var/www/html
</VirtualHost>
```
Jalankan
```bash
sudo systemctl reload apache2
sudo a2ensite example.test.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
```

Apache hanya mendengar di port 80.

## 4. MikroTik meneruskan ke BIND

Laptop memakai DNS `192.168.40.1`. MikroTik tidak menyimpan `example.test`. Setiap pertanyaan diteruskan ke `192.168.10.10`, lalu BIND yang menjawab.

**Dynamic Servers** yang terisi `8.8.8.8`, `1.1.1.1`, atau DNS ISP datang dari DHCP WAN. Daftar itu tidak mengenal `example.test`. Kalau ikut terpakai, jawaban "domain tidak ada" dari sana bisa menang.

## Masuk ke MikroTik
Ketik di terminal:
```routeros
/ip dns static remove [find name="example.test"]
/ip dns static remove [find name="www.example.test"]
/ip dns set servers=192.168.10.10 allow-remote-requests=yes
/ip dhcp-client set [find interface=ether1] use-peer-dns=no
/ip dhcp-client renew [find interface=ether1]
/ip dns cache flush
```

Dua baris `remove` untuk catatan static yang sudah terlanjur dibuat. `servers` hanya `192.168.10.10`. `use-peer-dns=no` menghentikan DNS ISP masuk ke Dynamic Servers. `allow-remote-requests` harus `yes` supaya laptop boleh bertanya ke router.

Cek:

```routeros
/ip dns print
/ip dns static print
```

`servers` berisi `192.168.10.10`. `dynamic-servers` kosong. Tidak ada baris `example.test`.

Di adapter laptop, DNS cukup `192.168.40.1`. Kalau `8.8.8.8` atau DNS ISP ikut terpasang di adapter yang sama, Windows bisa menerima "domain tidak ada" dari server itu.

## 5. Tes dari laptop
## CMD
    nslookup www.example.test 192.168.10.10  
    nslookup www.example.test 192.168.40.1  
    ping example.test  
Keduanya membalas `192.168.10.20`. Pertanyaan ke `192.168.40.1` tercatat non-authoritative, karena MikroTik hanya meneruskan.

## Buka di Browser 
`http://example.test` atau `http://www.example.test`. Halaman menampilkan `Semangat buat kamu yang sedang mengalami hari yang sulit :3`. `https://` tidak dipakai, karena port 443 tidak dibuka.

Source code <a> by https://github.com/zhfrn-zzz/dns-server <a/>

%#&&$?&#_@?$


 
