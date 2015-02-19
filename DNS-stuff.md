/etc/resolv.conf

* nslookup -type=ns/mx/soa/any site.ru

* dig site.ru ns
* dig @dns1.netbreeze.net site.ru -t MX (axfr)

* host: nslookup + dig
* host -t ns site.ru
* host site.ru ns.site.ru
* host -l site.ru ns.site.ru
* host with brute

* http://searchdns.netcraft.com/?host=netcraft.com&x=10&y=13

* dmitry 

* dnsenum