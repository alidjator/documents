# Recon report: sim.co.id (2026-12-03T05:59:59Z)

## Hosts and IPs
```
Host | IPv4 | IPv6 | CNAME
betasigesit.sim.co.id | 101.255.109.180 |  | 
cpcontacts.sim.co.id | 43.252.137.45 |  | 
cs.sim.co.id | 149.129.217.1 |  | 
e-psikotest.sim.co.id | 103.179.86.57 |  | 
email.sim.co.id | 43.252.137.45 |  | 
personalia.sim.co.id | 101.255.109.181 |  | 
sim.co.id | 104.21.60.217;172.67.201.205 | 2606:4700:3032::6815:3cd9;2606:4700:3033::ac43:c9cd | 
siska.sim.co.id | 101.255.109.180 |  | 
smtp.sim.co.id | 202.149.72.22 |  | 
spkp.sim.co.id | 43.252.137.45 |  | 
www.sim.co.id | 104.21.60.217;172.67.201.205 | 2606:4700:3032::6815:3cd9;2606:4700:3033::ac43:c9cd | 
```

## Open ports and services
```
Nmap scan report for 101.255.109.180
Host is up (0.0027s latency).
Nmap scan report for 101.255.109.181
Host is up (0.0024s latency).
Nmap scan report for 57.86.179.103.in-addr.arpa (103.179.86.57)
Host is up (0.0023s latency).
Not shown: 993 closed tcp ports (reset)
80/tcp   open     http           nginx
443/tcp  open     ssl/https?
1723/tcp open     pptp?
2000/tcp open     bandwidth-test MikroTik bandwidth-test server
8291/tcp open     unknown
Nmap scan report for 104.21.60.217
Host is up (0.014s latency).
Not shown: 996 filtered tcp ports (no-response)
80/tcp   open  http           Cloudflare http proxy
443/tcp  open  ssl/https?
8080/tcp open  http           Cloudflare http proxy
8443/tcp open  ssl/https-alt?
Nmap scan report for 149.129.217.1
Host is up (0.0017s latency).
Not shown: 710 filtered tcp ports (no-response), 287 filtered tcp ports (host-prohibited)
80/tcp   open   http     nginx 1.16.1
443/tcp  open   ssl/http nginx
Nmap scan report for 172.67.201.205
Host is up (0.014s latency).
Not shown: 996 filtered tcp ports (no-response)
80/tcp   open  http           Cloudflare http proxy
443/tcp  open  ssl/https?
8080/tcp open  http           Cloudflare http proxy
8443/tcp open  ssl/https-alt?
Nmap scan report for iix2-jkt.qwords.net (202.149.72.22)
Host is up (1.9s latency).
All 1000 scanned ports on iix2-jkt.qwords.net (202.149.72.22) are in ignored states.
Not shown: 706 filtered tcp ports (no-response), 294 filtered tcp ports (host-unreach)
Nmap scan report for empire9.fastcloud.id (43.252.137.45)
Host is up (0.0022s latency).
Not shown: 989 closed tcp ports (reset)
53/tcp   open     domain   PowerDNS Authoritative Server 5.1.5
80/tcp   open     http     Apache httpd
110/tcp  open     pop3     Dovecot pop3d
143/tcp  open     imap     Dovecot imapd
443/tcp  open     ssl/http Apache httpd
465/tcp  open     ssl/smtp Exim smtpd 4.100.2
587/tcp  open     smtp     Exim smtpd 4.100.2
993/tcp  open     ssl/imap Dovecot imapd
995/tcp  open     ssl/pop3 Dovecot pop3d
3306/tcp open     mysql    MariaDB (unauthorized)
```

## Web fingerprint
```
Url | Status | Server | XPoweredBy | Title | Cookies
https://betasigesit.sim.co.id | 502 | nginx/1.24.0 (Ubuntu) |  | 502 Bad Gateway | 
http://betasigesit.sim.co.id | 502 | nginx/1.24.0 (Ubuntu) |  | 502 Bad Gateway | 
https://cpcontacts.sim.co.id | 200 | Apache |  |  | 
http://cpcontacts.sim.co.id | 200 | Apache |  |  | 
https://cs.sim.co.id | 200 | nginx |  | SISKA (SIM Solusi Kebutuhan Anda) | _zammad_session_a138cfd0f37
http://cs.sim.co.id | 200 | nginx |  | SISKA (SIM Solusi Kebutuhan Anda) | _zammad_session_a138cfd0f37
https://e-psikotest.sim.co.id | 200 | nginx |  | Login | Psikotes Online | nsd_sess
http://e-psikotest.sim.co.id | 200 | nginx |  | Login | Psikotes Online | nsd_sess
https://email.sim.co.id | 200 | Apache |  |  | 
http://email.sim.co.id | 200 | Apache |  |  | 
https://personalia.sim.co.id | 200 | nginx |  | Personalia SIMGROUP | 
http://personalia.sim.co.id | 200 | nginx |  | Personalia SIMGROUP | 
https://sim.co.id | 200 | cloudflare |  | WhatsApp | 
http://sim.co.id | 200 | cloudflare |  | WhatsApp | 
https://siska.sim.co.id | 200 | nginx/1.24.0 (Ubuntu) |  | PHP 7.4.33 - phpinfo() | 
http://siska.sim.co.id | 200 | nginx/1.24.0 (Ubuntu) |  | PHP 7.4.33 - phpinfo() | 
https://spkp.sim.co.id | 200 | Apache |  |  | 
http://spkp.sim.co.id | 200 | Apache |  |  | 
https://www.sim.co.id | 200 | cloudflare |  | WhatsApp | 
http://www.sim.co.id | 200 | cloudflare |  | WhatsApp | 
```

## httpx technology detection
```
https://spkp.sim.co.id [[32m200[0m] [Apache] [43.252.137.45] [[35mApache HTTP Server[0m]
https://cpcontacts.sim.co.id [[32m200[0m] [Apache] [43.252.137.45] [[35mApache HTTP Server[0m]
https://email.sim.co.id [[32m200[0m] [Apache] [43.252.137.45] [[35mApache HTTP Server[0m]
https://siska.sim.co.id [[32m200[0m] [[36mPHP 7.4.33 - phpinfo()[0m] [nginx/1.24.0 (Ubuntu)] [101.255.109.180] [[35mNginx:1.24.0,Ubuntu[0m]
https://personalia.sim.co.id [[32m200[0m] [[36mPersonalia SIMGROUP[0m] [nginx] [101.255.109.181] [[35mBootstrap,HSTS,HTTP/3,Lightbox,Nginx[0m]
https://e-psikotest.sim.co.id [[33m307[0m] [nginx] [103.179.86.57] [[35mHSTS,Nginx[0m]
https://cs.sim.co.id [[32m200[0m] [[36mSISKA (SIM Solusi Kebutuhan Anda)[0m] [nginx] [149.129.217.1] [[35mNginx,Ruby,Ruby on Rails[0m]
https://sim.co.id [[33m301[0m] [[36m301 Moved Permanently[0m] [cloudflare] [172.67.201.205] [cloudflare] [[35mCloudflare,HTTP/3[0m]
https://www.sim.co.id [[32m200[0m] [[36mSwakarya Insan Mandiri – The Best Solution For Business Support[0m] [cloudflare] [104.21.60.217] [cloudflare] [[35mCloudflare,Elementor:4.0.6,Google Tag Manager,HTTP/3,Joinchat,MySQL,Nginx,PHP,Swiper,WordPress:7.1.5,imagesLoaded:5.0.0,jQuery,jQuery Migrate:3.4.1[0m]
https://betasigesit.sim.co.id [[1;33m502[0m] [[36m502 Bad Gateway[0m] [nginx/1.24.0 (Ubuntu)] [101.255.109.180] [[35mNginx:1.24.0,Ubuntu[0m]
```

## WAF detection
```
betasigesit.sim.co.id: [-] No WAF detected by the generic detection
cpcontacts.sim.co.id: [*] The site https://cpcontacts.sim.co.id seems to be behind a WAF or some sort of security solution
cs.sim.co.id: [-] No WAF detected by the generic detection
e-psikotest.sim.co.id: [-] No WAF detected by the generic detection
email.sim.co.id: [*] The site https://email.sim.co.id seems to be behind a WAF or some sort of security solution
personalia.sim.co.id: [-] No WAF detected by the generic detection
sim.co.id: [+] The site [1;94mhttps://sim.co.id[0m is behind [1;96mCloudflare (Cloudflare Inc.)[0m WAF.
sim.co.id: [-] No WAF detected by the generic detection
siska.sim.co.id: [-] No WAF detected by the generic detection
spkp.sim.co.id: [*] The site https://spkp.sim.co.id seems to be behind a WAF or some sort of security solution
www.sim.co.id: [+] The site [1;94mhttps://www.sim.co.id[0m is behind [1;96mCloudflare (Cloudflare Inc.)[0m WAF.
www.sim.co.id: [-] No WAF detected by the generic detection
```

## TLS certificates
```
Host     : betasigesit.sim.co.id
Subject  : CN=betasigesit.sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YE1
NotAfter : Mar  1 00:03:30 2027 GMT
Protocol : TLSv1.3
SAN      : betasigesit.sim.co.id

Host     : cpcontacts.sim.co.id
Subject  : CN=empire9.fastcloud.id
Issuer   : C=US, O=Let's Encrypt, CN=YR2
NotAfter : Feb  7 19:55:38 2027 GMT
Protocol : TLSv1.3
SAN      : empire9.fastcloud.id,mail.empire9.fastcloud.id

Host     : cs.sim.co.id
Subject  : CN=cs.sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YR2
NotAfter : Jan 23 19:03:33 2027 GMT
Protocol : TLSv1.2
SAN      : cs.sim.co.id

Host     : e-psikotest.sim.co.id
Subject  : CN=e-psikotest.sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YR2
NotAfter : Feb 28 03:09:22 2027 GMT
Protocol : TLSv1.2
SAN      : e-psikotest.sim.co.id

Host     : email.sim.co.id
Subject  : CN=empire9.fastcloud.id
Issuer   : C=US, O=Let's Encrypt, CN=YR2
NotAfter : Feb  7 19:55:38 2027 GMT
Protocol : TLSv1.3
SAN      : empire9.fastcloud.id,mail.empire9.fastcloud.id

Host     : personalia.sim.co.id
Subject  : CN=personalia.sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YR2
NotAfter : Jan 27 21:17:44 2027 GMT
Protocol : TLSv1.3
SAN      : personalia.sim.co.id

Host     : sim.co.id
Subject  : CN=sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YE1
NotAfter : Jan 29 00:25:35 2027 GMT
Protocol : TLSv1.3
SAN      : *.sim.co.id,sim.co.id

Host     : siska.sim.co.id
Subject  : CN=siska.sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YE2
NotAfter : Mar  1 00:05:41 2027 GMT
Protocol : TLSv1.3
SAN      : siska.sim.co.id

Host     : spkp.sim.co.id
Subject  : CN=empire9.fastcloud.id
Issuer   : C=US, O=Let's Encrypt, CN=YR2
NotAfter : Feb  7 19:55:38 2027 GMT
Protocol : TLSv1.3
SAN      : empire9.fastcloud.id,mail.empire9.fastcloud.id

Host     : www.sim.co.id
Subject  : CN=sim.co.id
Issuer   : C=US, O=Let's Encrypt, CN=YE1
NotAfter : Jan 29 00:25:35 2027 GMT
Protocol : TLSv1.3
SAN      : *.sim.co.id,sim.co.id

```
