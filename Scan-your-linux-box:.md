/usr/bin/passwd

Scan suspicious ports on target:

nmap -P0 123.123.123.123

Scan who is listening port:

netstat -anp | grep LISTEN | grep 620

UDP:

netstat –anp | grep udp

Scan your SSH keys:

dir /root/.ssh

Make sure only root has uid=0: 

cat /etc/passwd | more

Scan rootkits:

http://rkhunter.sourceforge.net/

./installer.sh --install --layout /usr/local

/usr/local/bin/rkhunter –-update

/usr/local/bin/rkhunter –-check

Logs: /var/log/rkhunter.log


Полностью с вами согласен. Всегда когда появляется подозрение на взлом сервера — оповещаю пользователей о тех перерыве в удобный для всех момент, гашу его, гружусь с надежного live-cd и уже оттуда проверяю систему, меняю пароли и т.д. Выглядит как паранойя, но сам был свидетелем подмены /bin/login и sshd (собирали пароли). Если есть подозрение — верить нельзя никому и ничему. Ни netstat, ни passwd, ни какому-либо сервису.