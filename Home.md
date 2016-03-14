## Server list

* kokoro (host; not a vm)
    * Gentoo Linux + systemd
    * nginx 80, 443
* [kokoro/raatoo](http://github.com/akechi/raatoo) (kvm on kokoro)
    * GOING TO BE REMOVED
    * Gentoo Linux + systemd
    * public ssh 9222
    * http 9280 -> 80
    * UDP 60000,60001 for mosh
    * TCP,UDP 24241
* kokoro/ksmz (kvm on kokoro)
    * ~~Debian GNU/Linux (stable) + openrc~~
    * Ubuntu server 14.04 LTS
    * Ports
        * private ssh 9322 (only for supermomonga)
        * http 80 -> ksmz 9380, 9381 -> jenkins subdomain
        * 9382 for alternative web server
        * UDP 60100,60101 for mosh
        * 6668 for lingr-irc gateway
        * TCP and UDP / 20 and 21 for FTP
        * 25567, 25568 (probably for crafuccino)
        * VNC: 5901 -> 5091
        * tutum: 6783/tcp, 6783/udp, 2375/tcp
* kokoro/game (kvm on kokoro)
    * GOING TO BE REMOVED
    * Funtoo Linux + openrc
    * ssh 9422
    * minecraft 25565, 25566, 8123~8127
* kokoro/kokore (kvm on kokoro)
    * CoreOS
    * ssh 2222 (user: core)
* kokoro/kokore/akechi.rukkit (docker)
    * no ssh
* kokoro/ubmono2
    * Ubuntu desktop 15.10
    * ssh 9522 -> 22
    * x11vnc 5900 -> 5900
* kokoro/ubmono
    * Ubuntu server 14.04 (LTS)
    * ssh 9522 -> 22

## Server physical info

以下6点、newegg.caで 04/25/2013 に購入した

* Case
    * [11-119-261	CASE CM | RC-120A-KKN1 RT](http://www.newegg.ca/Product/Product.aspx?Item=N82E16811119261&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-) 2013-04-25
    * $49.99 + shipping + tax

* Motherboard
    * [13-128-526	MB GIGABYTE|GA-H61N-USB3 H61 1155 R](http://www.newegg.ca/Product/Product.aspx?Item=N82E16813128526&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-) 2013-04-25
    * $79.99 + shipping + tax

* Power
    * [17-139-026	PSU CORSAIR|430W CX430 R](http://www.newegg.ca/Product/Product.aspx?Item=N82E16817139026&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-) 2013-04-25
    * $44.99 + shipping + tax

* CPU
    * [19-116-781	CPU INTEL|CORE I5 3330 3.0G 6M R](http://www.newegg.ca/Product/Product.aspx?Item=N82E16819116781&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-) 2013-04-25
    * $189.99 + shipping + tax

* HDD 1TB
    * [22-148-840	HDD 1T|ST ST1000DM003 7K 64M %](http://www.newegg.ca/Product/Product.aspx?Item=N82E16822148840&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-) 2013-04-25
    * $69.99 + shipping + tax

* RAM 8GB
    * [20-148-544	MEM 4Gx2|CRUCIAL BLS2KIT4G3D1609DS1](http://www.newegg.ca/Product/Product.aspx?Item=N82E16820148544&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-) 2013-04-25
    * $48.49 + shipping + tax

以下1点、newegg.caで Dec 06, 2014 に追加購入した

* RAM 16GB
    * [Team Elite Plus 16GB (2 x 8GB) 240-Pin DDR3 SDRAM](http://www.newegg.ca/Product/Product.aspx?Item=N82E16820313427) 2014-12-06
    * $149.99 (tax + shippingでtotal $173.58)