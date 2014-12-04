## Server list

* kokoro (host)
    * Gentoo Linux + systemd
    * nginx 80
    * openvpn server?
    * 25567, 25568 (probably for crafuccino)
* [kokoro/raatoo](http://github.com/akechi/raatoo) (vm on kokoro)
    * Gentoo Linux + systemd
    * public ssh 9222
    * http 9280 -> 80
    * UDP 60000,60001 for mosh
    * TCP,UDP 24241
* kokoro/ksmz (vm on kokoro)
    * Debian GNU/Linux (stable) + openrc
    * Ports
        * private ssh 9322 (only for supermomonga)
        * http 80 -> ksmz, 9381 -> jenkins subdomain
        * UDP 60100,60101 for mosh
        * 6668 for lingr-irc gateway
        * TCP and UDP / 20 and 21 for FTP
* kokoro/game (vm on kokoro)
    * Funtoo Linux + openrc
    * protected ssh 9422
    * minecraft 25565, 25566, 8123 to 8126
    * nrepl 7888
    * openclonk 9411,9412 (?)
* kokoro/gemp (gentoo temporary server; vm on kokoro)
    * copied from raatoo on Jun 8, 2013
    * private ssh 9522
    * unused http 9580

## Server physical info

newegg.caで 04/25/2013 に購入した

* Case
    * Motherboard 11-119-261	CASE CM | RC-120A-KKN1 RT	
    * $49.99

* Motherboard http://www.newegg.ca/Product/Product.aspx?Item=N82E16813128526&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-
    * 13-128-526	MB GIGABYTE|GA-H61N-USB3 H61 1155 R	
    * $79.99

17-139-026	PSU CORSAIR|430W CX430 R	
$44.99

19-116-781	CPU INTEL|CORE I5 3330 3.0G 6M R	
$189.99

* RAM http://www.newegg.ca/Product/Product.aspx?Item=N82E16820148544&nm_mc=TEMC-RMA-Approvel&cm_mmc=TEMC-RMA-Approvel-_-Content-_-text-_-
    * 20-148-544	MEM 4Gx2|CRUCIAL BLS2KIT4G3D1609DS1	
    * $48.49

* HDD
    * 22-148-840	HDD 1T|ST ST1000DM003 7K 64M %	
    * $69.99