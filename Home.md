Server list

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
    * minecraft 25565, 25566, 8123, 8124, 8126
    * nrepl 7888
    * openclonk 9411,9412 (?)
* kokoro/gemp (gentoo temporary server; vm on kokoro)
    * copied from raatoo on Jun 8, 2013
    * private ssh 9522
    * unused http 9580